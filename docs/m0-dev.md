# M0 开发文档

## 1. 开发目标
- 在保持仓库整洁可扩展的前提下，完成 `pattern-rs` 项目的基础骨架。
- 交付一个可运行的 CLI 雏形，支持展示版本信息和命令结构，为后续功能接入铺路。
- 建立统一的错误系统（枚举 + 诊断结构 + 转换 trait），确保 CLI 与库层均能一致输出错误。

## 2. 范围与交付物
| 模块 | 交付内容 | 验收要点 |
| --- | --- | --- |
| 仓库结构 | `src/dsl`, `engine`, `geometry`, `pattern`, `render`, `utils`, `error` 模块入口，lib 暴露接口 | `cargo check` 通过；模块编译无警告 |
| CLI | `bin/pattern.rs` 或 `main.rs`，基于 `clap` 定义子命令骨架（compile/render/validate/inspect） | `pattern-rs --help` 列出所有命令和参数；命令返回 0 |
| 错误系统 | `error::PatternError`、`Diagnostic`、`Result<T>` type alias、`thiserror` 或手写 Display | CLI 命令遇到 `unimplemented!()` 时打印 JSON+人类可读信息 |
| 基础配置 | `Config` 结构体（暂存 CLI 参数），`utils::units` 的占位实现 | CLI 解析参数后能创建 `Config`，并打印调试输出 |
| 文档/脚本 | `README` 更新（指向 PRD & M0 文档），`Makefile` 或 `justfile` 可选 | `cargo fmt`, `cargo clippy` 指南写入 README |

## 3. 技术方案

### 3.1 项目结构
```
pattern-rs/
├── Cargo.toml
├── src/
│   ├── main.rs              # CLI 入口
│   ├── lib.rs               # 对外暴露核心模块
│   ├── dsl/mod.rs           # DSL Parser/Evaluator 占位
│   ├── engine/mod.rs        # Builder/Resolver/Validator 占位
│   ├── geometry/mod.rs      # 点/线/曲线/偏移模块占位
│   ├── pattern/mod.rs       # Piece/Layout/Registry 占位
│   ├── render/mod.rs        # svg/pdf 渲染入口占位
│   ├── utils/mod.rs         # math/units 工具
│   └── error/mod.rs         # PatternError + Diagnostic
├── prd.md                   # 产品需求文档
└── docs/m0-dev.md           # 当前文档
```

- `lib.rs` 中仅需暴露空模块，保证后续实现时无需再次改动公共接口。
- `main.rs` 调用 `pattern_rs::cli::run()`（可在 `src/cli/mod.rs` 实现），避免 CLI 逻辑与库层耦合。

### 3.2 CLI 框架
- 引入 `clap = { version = "4", features = ["derive"] }`。
- 子命令与参数：
  - `compile --dsl <PATH> --measure-set <PATH> [--output <PATH>]`。
  - `render --input <PATH> --format <svg|pdf> [--dpi <u32>] [--size <A0|A1|custom>]`。
  - `validate --dsl <PATH> --measure-set <PATH> [--rules <strict|relaxed>]`。
  - `inspect --dsl <PATH> --symbol <String>`。
- 每个子命令当前只需打印解析后的配置与 `todo!()` 占位，同时返回 `Ok(())`。
- `--log-level`、`--profile` 等通用参数先以 global 参数形式实现，存入 `Config`。

### 3.3 错误系统
- 在 `src/error/mod.rs` 中定义：
  ```rust
  #[derive(Debug, thiserror::Error)]
  pub enum PatternError {
      #[error("IO 错误: {0}")]
      Io(#[from] std::io::Error),
      #[error("CLI 参数错误: {0}")]
      Cli(String),
      #[error("未实现功能: {feature}")]
      Unimplemented { feature: String },
  }
  
  #[derive(Debug, Serialize)]
  pub struct Diagnostic {
      pub code: &'static str,
      pub message: String,
      pub severity: Severity,
  }
  ```
- 在 CLI 中捕获 `PatternError`，将其转换为 `Diagnostic` 并序列化为 JSON，同时输出友好文本。
- 扩展计划：后续 `PatternError` 新增 DSL/Geometry/Render 相关 variant。

### 3.4 依赖建议
- `clap`：CLI 解析。
- `serde` + `serde_json`：诊断输出。
- `thiserror`：错误派生。
- `tracing` + `tracing-subscriber`（可选）：日志系统打底，M0 先输出到 stdout。

## 4. 任务拆解
| 编号 | 任务 | 产出 | 负责人 | 预计用时 |
| --- | --- | --- | --- | --- |
| T1 | 初始化 cargo bin + lib 结构，拆分 `main.rs` 与 `lib.rs` | `src/main.rs`, `src/lib.rs` 骨架 | | 0.5d |
| T2 | 创建模块目录与 `mod.rs` 占位文件 | `src/*/mod.rs` | | 0.5d |
| T3 | 引入依赖、实现 CLI 结构与参数解析 | `Cargo.toml`、`src/cli/mod.rs`、help 输出 | | 1.5d |
| T4 | 设计 `Config`、`CommandContext` 等数据结构 | `src/cli/config.rs` | | 0.5d |
| T5 | 搭建错误模块、实现 `Result<T>` alias、CLI 错误处理 | `src/error/*` | | 1d |
| T6 | 更新 README，描述构建/运行方式与文档链接 | `README.md` | | 0.5d |
| T7 | `cargo fmt`、`cargo clippy`、`cargo test` 流程验证 | 通过日志 | | 0.5d |

> 负责人可在 Sprint 规划时填写，当前留空。

## 5. 里程碑与验收
- **M0 完成标准**：
  1. `cargo fmt && cargo clippy && cargo test` 均通过。
  2. `pattern-rs --help` 可运行并列出所有子命令；随便调用任意命令时会输出 `TODO` 提示和 JSON 诊断。
  3. PR 中附带 `README` 更新和此文档链接，注明下一阶段计划。
- **验收流程**：
  - 代码评审：关注模块划分与错误处理一致性。
  - 手动验证：运行每个 CLI 命令，确认退出码与日志符合 PRD。

## 6. 风险与对策
- **依赖选择不当**：若 clap/serde 版本不兼容 Rust 2024，则锁定版本并开启 `minimal-versions` CI。
- **错误系统重复**：提前定义 `Diagnostic` 转换 trait，避免后续模块重复实现。
- **CLI 结构耦合**：保持 CLI 与核心逻辑隔离，通过 `pattern_rs::cli::run()` 对接，后续可在库层提供 API 供 UI/服务端复用。

## 7. 下一步（M1 准备）
- 根据 PRD 第 12 章，整理 DSL BNF 与样例，形成 `docs/dsl-spec.md`。
- 评估 `serde_yaml`、`toml` 等解析库，以支撑 measurement 加载。
- 规划 `dsl::parser` 的 AST 结构草图，为 M1 设计评审做准备。

> 本文档在 M0 实施过程中若有范围变更，应同步更新，并在提交记录中注明变更点。
