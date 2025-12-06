# 无 UI 版 Seamly2D 项目 PRD

## 1. 项目概述
- **背景**：Seamly2D 是一款广泛用于服装纸样设计的开源软件，但其桌面版依赖图形界面，难以整合到自动化流水线。本项目 `pattern-rs` 旨在以 Rust 实现一个无 UI 的 Seamly2D 核心，通过命令行和可编排接口支撑批量打版、持续集成、云端服务场景。
- **产品愿景**：提供一个可脚本化、可扩展、性能可靠的纸样引擎，能够解析 DSL、管理尺寸数据、生成稳定的曲线/片段、并输出标准 SVG/PDF；未来可作为 UI 客户端或 SaaS 服务的后端基础。
- **成功指标**：
  1. 使用 CLI 完成“从尺寸集 + DSL 到 SVG/PDF 成品”的端到端流程，平均单款纸样编译耗时 < 2s。
  2. 通过内置校验保证 95% 以上的常见约束/测量错误可读可定位。
  3. DSL 语法兼容核心 Seamly2D 功能（点/线/曲线/变换）并支持扩展。

## 2. 用户与使用场景
| 用户 | 诉求 | 典型场景 |
| --- | --- | --- |
| 独立打版师/技术总监 | 本地脚本批量生成纸样，减少手动操作 | 通过 git 维护 DSL，借助 CLI 生成不同尺寸的 PDF |
| 自动化流水线/生产商 | 将纸样生成嵌入 CI/CD，保证版本一致 | 构建流程中根据尺寸表批量导出 SVG 供切割机读取 |
| 开源贡献者/插件开发者 | 在 Rust 中扩展几何算法或 DSL | 添加新的偏移算法、导出格式、定制 DSL 关键字 |

## 3. 范围界定
- **MVP 必须具备**：
  1. DSL 解析器（语法/语义校验）和求值器。
  2. 几何计算（点/线/贝塞尔曲线/偏移/变换）与误差控制。
  3. 尺寸集/样板仓库管理与解析。
  4. 布局与片段组合、约束验证。
  5. SVG、PDF 渲染导出。
  6. CLI 命令（`compile`、`render`、`validate`、`inspect`）。
- **暂不支持（可列入 Backlog）**：
  - 交互式 UI、可视化编辑器。
  - 自定义脚本语言（除 DSL 以外的插件运行时）。
  - 云端协作、账号体系、权限管理。
  - 自动排料/排版优化算法（除简单布局规则）。

## 4. 用户旅程与核心流程
1. 用户准备：定义尺寸 JSON/YAML、DSL 模块、渲染配置。
2. CLI 执行 `pattern-rs compile --input pattern.dsl --measure size.yaml`。
3. DSL Parser -> AST -> Validator 校验拓扑/依赖。
4. Engine Resolver 根据尺寸替换变量，调用 Geometry 生成基础图元。
5. Pattern 模块将图元编排为 Piece/Layout。
6. Render 模块依据规格导出 SVG/PDF，返回路径和日志。
7. 如需进一步处理，可调用 `layout optimize`, `render pdf` 等命令。

```
[DSL/测量文件] -> dsl::parser -> dsl::evaluator
                    |                 |
                  engine::validator <-|
                    |
               geometry::* 运算
                    |
            pattern::{piece,layout}
                    |
            render::{svg,pdf} 输出
```

## 5. 功能需求
### 5.1 CLI
- 支持子命令：
  - `compile`: 从 DSL + measurement 生成中间 pattern JSON。
  - `render`: 从 pattern JSON/Snapshot 输出 SVG 或 PDF，可指定 dpi/刀口宽度。
  - `validate`: 仅执行语义和几何校验，返回问题列表和等级。
  - `inspect`: 打印 DSL 中定义的点/线/Piece 元数据，便于调试。
- 通用参数：`--measure-set`、`--output-dir`、`--format svg|pdf`、`--unit mm|inch`、`--log-level`、`--profile`。
- 输出：机器可解析的 JSON 日志 + 人类可读摘要。

### 5.2 DSL
- 语法特性：
  - 基本类型：数值、角度、点（`point A = base(0,0)`）、线、曲线、曲线段集合。
  - 控制语句：别名、模块、导入、条件定义（针对不同尺码）。
  - 参数绑定：允许 DSL 声明所需的测量值、默认值、单位。
- 语义要求：
  - 依赖拓扑排序、循环依赖检测。
  - 命名空间与作用域隔离。
  - 错误提示需包含文件、行号、表达式。

### 5.3 尺寸管理
- 支持多套 measurement（JSON/YAML/Seamly2D 原格式）。
- 提供单位转换（`utils::units`），并在解析时锁定目标单位。
- 尺寸缺失时可选择：阻断流程或使用默认值并记录警告。

### 5.4 几何与约束
- `geometry::point/line/curve/transform/offset` 提供：
  - 点运算、极坐标、投影、对称。
  - 直线/射线/线段求交。
  - 贝塞尔/样条处理、切线/法线计算。
  - 偏移、缩放、旋转、镜像矩阵。
- 支持几何容差（默认 1e-6）配置。

### 5.5 Pattern 组合
- `pattern::piece`: Piece 元信息（名称、层、缝份、打孔等）。
- `pattern::layout`: 控制 Piece 排列、分组、镜像。
- `pattern::registry`: 索引所有 Piece，供 CLI/渲染查找。

### 5.6 渲染
- `render::svg`: 输出纯矢量，支持图层、线型、样式标记。
- `render::pdf`: 依赖 Rust PDF crate（后续确定），支持尺寸自适应、出血、标尺。
- Rendering Pipeline：接收规范化 Piece 集 -> 生成路径 -> 应用标注（文字、尺码标签、粒口、缝份线）。

### 5.7 错误与日志
- `error` 模块定义 `PatternError`（语法、语义、几何、渲染）。
- CLI 需返回非零 exit code 并导出 JSON 诊断（含 severity、代码、上下文）。

### 5.8 可扩展性
- 通过 feature flag 控制高级算法（排料、3D 预估）。
- DSL 插件：预留 `engine::builder` 钩子，可注入自定义命令。

## 6. 系统架构与模块职责
| 模块 | 目录 | 职责 | 关键输出 |
| --- | --- | --- | --- |
| DSL Parser/Evaluator | `src/dsl` | 将文本 DSL 解析为 AST，执行表达式，生成符号表 | `Ast`, `EvaluationContext` |
| Engine Builder/Resolver/Validator | `src/engine` | 根据 AST + measurement 构建图元，解决依赖并校验 | `PatternGraph`, `ValidationReport` |
| Geometry | `src/geometry` | 提供点/线/曲线/偏移/变换算法 | `Point`, `Line`, `Curve`, `Transform` |
| Pattern | `src/pattern` | 管理 Piece/Layout、封装导出前的数据结构 | `Piece`, `LayoutPlan`, `Registry` |
| Render | `src/render` | 将 Pattern 转换为 SVG/PDF 文件 | `RenderResult`, `SvgDocument`, `PdfDocument` |
| Utils | `src/utils` | 通用数学、单位转换、配置解析 | `Unit`, `MathExt` |
| Error | `src/error` | 统一错误类型、上下文、显示格式 | `PatternError`, `Diagnostic` |

## 7. 数据与文件
- **测量文件**：
  ```yaml
  name: size_38
  unit: mm
  measurements:
    bust: 900
    waist: 720
    hip: 960
    back_length: 420
  ```
- **DSL 片段**：
  ```
  measurement bust;
  point A = base(0, 0);
  point B = polar(A, bust / 6, 0°);
  line AB = line(A, B);
  ```
- **Pattern Snapshot（CLI 输出 JSON）**：
  ```json
  {
    "meta": {"pattern": "bodice", "size": "38", "unit": "mm"},
    "pieces": [
      {
        "name": "front",
        "paths": [
          {"kind": "line", "points": [[0,0],[120,0]]},
          {"kind": "curve", "control": [[45,80],[60,140],[30,160]]}
        ],
        "notches": ["..."],
        "seam_allowance": 10
      }
    ]
  }
  ```
- **渲染配置**：`render.config.toml` 指定字体、刀口宽度、出血、图层开关。

## 8. CLI & API 约定
| 命令 | 关键参数 | 说明 |
| --- | --- | --- |
| `pattern-rs compile` | `--dsl`, `--measure-set`, `--output pattern.json`, `--format json|yaml` | 生成中间态 Pattern 数据 |
| `pattern-rs render` | `--input pattern.json`, `--format svg|pdf`, `--dpi 300`, `--size A0` | 渲染文件并返回路径 |
| `pattern-rs validate` | `--dsl`, `--measure-set`, `--rules strict|relaxed` | 输出诊断报告 |
| `pattern-rs inspect` | `--dsl`, `--symbol point:B` | 打印指定符号坐标/依赖 |
- 退出码：0 = 成功；1 = 语法/语义错误；2 = 几何/渲染失败；3 = I/O/配置错误。

## 9. 非功能需求
- **性能**：单个 pattern 解析 + 渲染 < 2s（Base Mac M3），内存 < 512MB。
- **稳定性**：遇到 fatal 错误应回滚临时文件并输出诊断。
- **可测试性**：
  - 单元测试覆盖 DSL/geometry 核心函数。
  - 集成测试：固定 DSL/尺寸输入 -> 对比生成 SVG 的路径 hash。
- **可移植性**：
  - 纯 Rust，无需系统级依赖；
  - 支持 macOS/Linux；Windows 需 CLI 兼容。
- **安全**：DSL 禁止任意文件访问/命令执行；输入校验防止路径穿越。

## 10. 项目计划与里程碑
| 版本 | 内容 | 里程碑 |
| --- | --- | --- |
| M0 | 完成仓库结构、基础 CLI 框架、错误系统 | 第 2 周 |
| M1 | DSL Parser + Evaluator + Measurement 管理 | 第 6 周 |
| M2 | Geometry 算法、Pattern 结构、Validator | 第 10 周 |
| M3 | SVG 渲染、集成测试、CLI UX 完成 | 第 14 周 |
| M4 | PDF 渲染、性能调优、文档发布 | 第 18 周 |

## 11. 风险与对策
- **DSL 兼容性不足**：早期完成语法定义，并提供单元测试对照 Seamly2D 示例。
- **几何算法复杂度高**：优先实现核心 2D 功能，复杂曲线委托第三方 crate（如 `kurbo`），同时编写基准测试。
- **渲染差异**：输出 SVG/PDF 需与主流绘图软件兼容；为 PDF 引擎提供可插拔适配层。
- **团队认知对齐**：通过此 PRD + 任务列表，结合周会 Review，确保模块职责一致。

## 12. 后续工作
- 确认 DSL 语法 BNF、测试输入输出样本。
- 选型 PDF crate（`printpdf`/`pdf-writer` 等），评估许可证兼容性。
- 建立样例仓库（patterns + measurements）作为测试基准。

> 本 PRD 将作为后续迭代的基准，如范围/目标发生变化需在版本记录中注明，并同步更新对应模块的实现计划。
