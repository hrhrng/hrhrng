# Yang Xiao (`hrhrng`)

Formal verification kernels, isolated agent sandboxes, and executable AI benchmarks.

- Website: [hrhrng.com](https://hrhrng.com)
- Research & Reproducers: [hrhrng.github.io/false-oracles](https://hrhrng.github.io/false-oracles/)
- Organization: [openma-ai](https://github.com/openma-ai)
- Email: `hrhrng@foxmail.com`

## Selected Work

### Formal Verification & AI Evaluation

| Project | Description | Stack |
| :-- | :-- | :-- |
| **[ilvm](https://github.com/hrhrng/ilvm)** | Pure, zero-I/O formal state-machine verification kernel and intent compiler (bounded BFS, AST/CFG+CEGAR, zero-sorry Lean 4 proofs, zero-dependency Python/TypeScript/Rust codegen) | Rust |
| **[false-oracles](https://github.com/hrhrng/false-oracles)** | Deterministic formal auditing of 14 frontier executable AI benchmarks, 21,091 published trajectories, and synthetic RLVR generators ([Web Paper & PDF](https://hrhrng.github.io/false-oracles/)) | Python |
| **[fvdd-skill](https://github.com/hrhrng/fvdd-skill)** | Language-agnostic agent skill for Formal-Verification-Driven Design (Sans-I/O architecture and orthogonal CI verification gates) | Shell / Spec |

### Agent Infrastructure (`openma-ai`)

| Project | Description | Stack |
| :-- | :-- | :-- |
| **[OpenMA](https://github.com/openma-ai/open-managed-agents)** | Open-source, self-hostable managed-agent runtime handling sessions, execution, and recovery across harnesses and clouds | TypeScript |
| **[Mabox](https://github.com/openma-ai/mabox)** | Cloud-first, strongly isolated sandbox primitives for rollouts and durable agent services | Rust |
| **[Martty](https://github.com/openma-ai/Martty)** | Native ACP terminal client and plugin-driven TUI | Rust |
| **[DeepSeek Harness ACP](https://github.com/openma-ai/deepseek-harness-acp)** | Agent Client Protocol (ACP) server implementation for DeepSeek Harness | TypeScript |
| **[Backchat](https://github.com/openma-ai/backchat)** | Local-first desktop workspace for ACP agents | TypeScript |

## Selected Upstream Contributions

- **AI Benchmarks & Verifiers**: Submitted 23 public issues and 11 test-backed fix PRs across frontier executable benchmarks and synthetic RLVR generators (`OSWorld-V2`, `PostTrainBench`, `SWE-SWEEP`, `ProgramBench`, `YC-Bench`, `FrontierSWE`, `AutomationBench`, `Stirrup`, `tau2-bench`, `SWE-smith`, `EnvScaler`).
- **[LangChain4j](https://github.com/langchain4j/langchain4j)**: 7 merged PRs covering structured output, Milvus fields, tool execution metadata, Pinecone filters, and provider fixes.
