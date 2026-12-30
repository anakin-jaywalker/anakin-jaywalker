# Hi, I'm Anakin Jaywalker 👋

### AI Research Engineering & ML Systems | C++23, GGML & Vulkan | Electronics Engineering & RTL

I am an **Electronics Engineering undergraduate** focused on **constraint-driven AI systems** — bridging low-level hardware and systems engineering (`C++23`, `SystemVerilog`, GPU inference) with generative modeling and controllable 3D motion synthesis.

---

## 🔬 Current Research Focus

- **Quantization Sensitivity in 3D Motion Diffusion:** Measuring kinematic-chain error accumulation (`F32` vs. `F16` / `Q8_0` / `Q4_K_M`) on consumer Ampere silicon.
- **Post-Hoc Physical Constraint Recovery:** Evaluating whether lightweight kinematic solvers (`lock_planted_feet`, `ground_snap`, `two_hand_grip_lock`) recover physical plausibility lost to quantization without hurting latency.
- **Hardware-Aware ML Systems:** Comparing `ggml-vulkan` portability against `ggml-cuda` execution on 4 GB VRAM edge GPUs, alongside RTL/silicon-level hardware design.

---

## 🚀 Featured Work

- **Project Janus (Edge 3D Motion Diffusion & Kinematic Systems — `C++23` / `GGML` / `Vulkan` / `MCP`):**
  Native local C++ engine for NVIDIA Kimodo (`SOMA-RP v1.1` + quantized `Llama-3-8B` text encoder) engineered to run inside a **4 GB VRAM** consumer GPU budget. Features tree-structured motion branching, post-hoc kinematic constraints (`lock_planted_feet`, `two_hand_grip_lock`, `ground_snap`, `waypoints`), resumable WinHTTP + BCrypt SHA-256 model management, and an automated `.glb` kinematic evaluation suite.
- **[OSS CAD Suite Launcher](https://github.com/anakin-jaywalker/oss-cad-suite-launcher) (`C++20` / `Win32`):**
  Standalone Windows C++20 GUI launcher and reusable dark-mode Win32 UI library (`fpga_ui`) for open-source FPGA/RTL flows.
- **Digital Hardware & Low-Latency RTL (`SystemVerilog` / `Verilator` / `SymbiYosys` / `Cadence Virtuoso`):**
  64-bit cut-through AXI4-Stream Ethernet/IPv4/UDP/ITCH 5.0 packet parser, formal RTL verification, open-source synthesis/P&R (`Yosys`, `nextpnr`), and physical IC layout.
- **Edge Generative & Neuro-Symbolic Tooling (`Python` / `PyTorch` / `TypeScript` / `GGUF`):**
  4 GB VRAM 2D illustration decomposition & sprite pipeline (4-bit SDXL, LaMa, ISNet, PixelOE) and an offline neuro-symbolic state-grounded RPG engine for small local LLMs.

---

## 🛠️ Tech Stack

### AI & ML Systems
<p align="left">
  <img src="https://img.shields.io/badge/C++23-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++23" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/GGML-1F2937?style=for-the-badge&logoColor=white" alt="GGML" />
  <img src="https://img.shields.io/badge/Vulkan-AC162C?style=for-the-badge&logo=vulkan&logoColor=white" alt="Vulkan" />
</p>

### Systems & 3D
<p align="left">
  <img src="https://img.shields.io/badge/CMake-064F8C?style=for-the-badge&logo=cmake&logoColor=white" alt="CMake" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Blender-F5792A?style=for-the-badge&logo=blender&logoColor=white" alt="Blender" />
  <img src="https://img.shields.io/badge/Godot-478CBF?style=for-the-badge&logo=godotengine&logoColor=white" alt="Godot" />
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git" />
</p>

### Hardware & Silicon
<p align="left">
  <img src="https://img.shields.io/badge/SystemVerilog-1E3A8A?style=for-the-badge&logoColor=white" alt="SystemVerilog" />
  <img src="https://img.shields.io/badge/Verilator-0F766E?style=for-the-badge&logoColor=white" alt="Verilator" />
  <img src="https://img.shields.io/badge/Yosys-4B5563?style=for-the-badge&logoColor=white" alt="Yosys" />
  <img src="https://img.shields.io/badge/SymbiYosys-7C3AED?style=for-the-badge&logoColor=white" alt="SymbiYosys" />
  <img src="https://img.shields.io/badge/Cadence_Virtuoso-8B0000?style=for-the-badge&logoColor=white" alt="Cadence Virtuoso" />
</p>

---

## 📊 GitHub Analytics

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=anakin-jaywalker&show_icons=true&theme=radical&hide_border=true" alt="Anakin's GitHub Stats" />
</p>
<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=anakin-jaywalker&theme=radical&hide_border=true" alt="Anakin's GitHub Streak" />
</p>

---

<p align="center">
  <i>"Building efficient AI systems — from silicon and C++ up to generative 3D worlds."</i>
</p>
