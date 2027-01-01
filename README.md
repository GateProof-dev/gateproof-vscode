# Gateproof for VS Code (`gateproof-vscode`)

Automated hardware boundary discovery, testability pain-point detection, and bidirectional requirement traceability for embedded firmware repositories (`C`, `C++`, `Rust`, and `Python`).

Built by [Gateproof](https://gateproof.ca) to turn raw embedded codebases into prioritized test backlogs, isolated transport abstractions, and live `traceability.md` coverage maps directly inside your editor.

---

## Key Features

### 1. Zero-Config Hardware Boundary Discovery
Automatically scans embedded workspaces to map every point where firmware interacts with physical hardware or external buses:
* **Supported Protocols:** `UART`, `SPI`, `I2C`, `CAN`, and custom memory-mapped registers.
* **Instant Onboarding:** Powered by an embedded `web-tree-sitter` WebAssembly AST engine that analyzes raw source files out of the box—no `compile_commands.json`, cross-compiler toolchain, or Hardware-in-the-Loop (HIL) bench required.

### 2. Automated Validation Pain-Point Detection
Surfaces structural blockers and concurrency risks inline via VS Code diagnostics and the Gateproof Activity Bar view:
* **Tight HAL Coupling:** Flags direct vendor SDK calls (`HAL_SPI_Transmit`, `canTransmit`, etc.) embedded inside core business logic without a transport abstraction layer.
* **Raw MMIO Access:** Detects direct pointer dereferences (`*(volatile uint32_t *)0x...`) that prevent off-target host simulation and unit testing.
* **ISR & Concurrency Risks:** Identifies unguarded `volatile` globals and shared state accessed across interrupt service routines and RTOS tasks.

### 3. Semantic Call-Hierarchy Enrichment (`clangd` / LSP)
When a `compile_commands.json` file or active C/C++ language server is present, Gateproof automatically enriches syntax findings with full semantic resolution—tracing data flow across `#define` macros, `typedef` structs, function pointers, and multi-file call hierarchies.

### 4. Bidirectional Requirement Traceability (`traceability.md`)
Parses `REQ-*` specification tags across firmware source files and test suites to emit a live, deterministic traceability matrix and risk map:
* Highlights uncovered safety and functional requirements (`UNMAPPED` boundaries).
* Exports CI-ready `traceability.md` reports formatted to **MC/DC** and **ISO 26262 / DO-178C** engineering standards.

---

## Commands

Open the Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`) to run:

| Command | Description |
| :--- | :--- |
| **`Gateproof: Sense Hardware Boundaries & Pain Points`** | Scans the workspace for peripheral interfaces, MMIO accesses, and concurrency pain points, populating the Gateproof sidebar and inline warnings. |
| **`Gateproof: Enrich with Semantic Call Hierarchy`** | Resolves macros, typedefs, and cross-file call chains using the active C/C++ or `clangd` language server. |
| **`Gateproof: Export traceability.md`** | Generates a complete bidirectional requirement-to-test traceability matrix and coverage gap summary in your workspace root. |

---

## Installation & Quickstart

### From VSIX / Source
```bash
# 1. Clone the repository
git clone https://github.com
cd gateproof-vscode

# 2. Install dependencies and build
npm install
npm run compile

# 3. Package or launch
npx vsce package
```

### Usage
1. Open any `C`, `C++`, `Rust`, or `Python` firmware repository in VS Code.
2. Click the **Gateproof** shield icon in the Activity Bar or run **`Gateproof: Sense Hardware Boundaries & Pain Points`**.
3. Review detected hardware interfaces and architectural pain points in the **Hardware Boundaries** tree view.
4. Run **`Gateproof: Export traceability.md`** to generate your repository's requirement coverage and risk map.

---

## Example Output (`traceability.md`)

```markdown

| Requirement | Boundary / Symbol | Location | Pain Point | Confidence |
| :--- | :--- | :--- | :--- | :--- |
| REQ-STO-001 | `EXTI0_IRQHandler` (MMIO) | `src/motor_controller.c:8` | `RAW_REGISTER_ACCESS` | semantic |
| REQ-CAN-012 | `HAL_CAN_Transmit` (CAN) | `src/motor_controller.c:15` | `TIGHT_HAL_COUPLING` | semantic |
| **UNMAPPED** | `HAL_UART_Transmit` (UART) | `src/motor_controller.c:16` | `UNMAPPED_REQUIREMENT` | syntax |
```

---

## Configuration

Customize detection rules and export paths in your VS Code `settings.json`:

```json
{
  "gateproof.protocols": ["UART", "SPI", "I2C", "CAN", "MMIO"],
  "gateproof.enableSemanticEnrichment": true,
  "gateproof.traceabilityOutputPath": "traceability.md",
  "gateproof.requirementPattern": "REQ-[A-Z]+-[0-9]+"
}
```

---

## About Gateproof

[Gateproof](https://gateproof.ca) builds production-grade automated validation suites, transport abstractions, and Hardware-in-the-Loop (HIL) infrastructure for robotics, motor control, and embedded systems teams.

* **Website:** [gateproof.ca](https://gateproof.ca)
* **License:** Copyright © 2027 Gateproof Services Ltd. All rights reserved.
