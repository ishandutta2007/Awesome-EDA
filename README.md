<p align="center">
  <img src="./assets/banner.svg" alt="Awesome EDA Banner" width="800">
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-EDA/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-EDA?style=for-the-badge&color=00c6ff" alt="Stars"></a>
  <a href="https://github.com/ishandutta2007/Awesome-EDA/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-EDA?style=for-the-badge&color=0072ff" alt="Forks"></a>
  <a href="https://github.com/ishandutta2007/Awesome-EDA/blob/main/LICENSE"><img src="https://img.shields.io/github/license/ishandutta2007/Awesome-EDA?style=for-the-badge&color=4facfe" alt="License"></a>
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=for-the-badge&color=00ff88" alt="PRs Welcome">
  <a href="https://github.com/ishandutta2007">
    <img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=for-the-badge&logo=github&logoColor=white" alt="Github"/>
  </a>
</p>

# Awesome EDA 🛠️ — Open-Source & SaaS Chip Design Resources

> A high-signal curated list of **Electronic Design Automation (EDA)** tools, production-ready flows, and tutorials for 2026.

This repository serves as a comprehensive index for **ASIC, FPGA, and PCB design** in the modern era. Whether you are targeting the **SkyWater 130nm** open PDK, designing a high-speed PCB in **KiCad**, or leveraging **AI-driven SaaS** tools like Flux.ai, this list has you covered.

---

## 🗺️ Visual EDA Flow Index

<p align="center">
  <img src="./assets/eda-flow.svg" alt="EDA Design Flow" width="400">
</p>

---

## 📑 Contents

- [🚀 Getting Started](#getting-started)
- [📚 Books](#books)
- [🎓 Hands-on Tutorials & Example Flows](#hands-on-tutorials--example-flows)
- [🛠️ Open-Source EDA Tools & Flows](#open-source-eda-tools--flows)
  - [📟 PCB & Schematic Design](#pcb--schematic-design)
  - [📡 HDL Simulation & Verification](#hdl-simulation--verification)
  - [💎 Logic Synthesis & FPGA Tools](#logic-synthesis--fpga-tools)
  - [🏗️ ASIC & Physical Design Flows](#asic--physical-design-flows)
  - [🔍 Layout Editors & Viewers](#layout-editors--viewers)
  - [⚡ Analog & Mixed-Signal Tools](#analog--mixed-signal-tools)
- [☁️ SaaS & Hosted Platforms](#saas--hosted-platforms)
- [🧰 Tools & Utilities](#tools--utilities)
- [🧪 Experimental & Research](#experimental--research)
- [🤝 Community & Learning Resources](#community--learning-resources)
- [📝 Contributing](#contributing)
- [⚖️ License](#license)

## 🚀 Getting Started

- [KiCad Official Tutorials](https://www.kicad.org/help/tutorials/) – Start with PCB design in minutes.
- [OpenLane Quickstart](https://openlane.readthedocs.io/en/latest/docs/source/quickstart.html) – Complete RTL-to-GDSII flow.
- [OpenROAD User Guide](https://openroad.readthedocs.io/) – Foundations of autonomous ASIC design.
- [Yosys Documentation](https://yosyshq.net/yosys/) – Verilog synthesis explained.
- [SkyWater 130nm PDK + OpenLane](https://github.com/google/skywater-pdk) – Free PDK for real tape-outs.
- [eSim Tutorials](https://esim.fossee.in/tutorials) – Integrated circuit + PCB workflow.

## 📚 Books

- [Electronic Design Automation: Synthesis, Verification, and Test](https://www.sciencedirect.com/book/9780123743640/electronic-design-automation) by Lavagno, Markov, Scheffer – The definitive EDA reference.
- [Essential Electronic Design Automation (EDA)](https://www.amazon.com/Essential-Electronic-Design-Automation-EDA/dp/0131828290) by Mark D. Birnbaum – Easy-to-understand overview.
- [CMOS VLSI Design: A Circuits and Systems Perspective](https://www.amazon.com/CMOS-VLSI-Design-Circuits-Perspective/dp/0321547748) by Weste & Harris – Classic VLSI bible.
- [Digital Integrated Circuits: A Design Perspective](https://www.amazon.com/Digital-Integrated-Circuits-Design-Perspective/dp/0130909963) by Rabaey – RTL to silicon.

## 🎓 Hands-on Tutorials & Example Flows

- [Tiny Tapeout](https://tinytapeout.com/) – Submit your design and get it fabricated on real silicon.
- [OpenLane Example Designs](https://github.com/The-OpenROAD-Project/OpenLane/tree/master/designs) – Ready-to-run examples.
- [OpenROAD Flow Tutorials](https://github.com/The-OpenROAD-Project/OpenROAD-flow-scripts) – Complete end-to-end flows.
- [Yosys + nextpnr FPGA Workshop](https://github.com/YosysHQ/nextpnr) – Hands-on FPGA logic synthesis.
- [KiCad + ngspice Simulation Labs](https://forum.kicad.info/) – Community projects.

## 🛠️ Open-Source EDA Tools & Flows

---

### 📟 PCB & Schematic Design

| Tool | Description | Year | Commercial Alternative | Key Deficiency |
|---|---|---|---|---|
| [KiCad](https://www.kicad.org) | 🛠️ Professional-grade schematic & PCB layout. | 1992 | Altium Designer | Lacks complex length matching and native back-drilled via support. |
| [LibrePCB](https://librepcb.org) | 🌿 Modern suite with excellent library management. | 2013 | Autodesk Eagle | Lacks hierarchical sheets and mature vendor library ecosystem. |
| [eSim](https://github.com/FOSSEE/eSim) | 🎓 Full-stack circuit design, simulation, and PCB. | 2015 | Altium Designer | Wrapper-based; lacks unified environment for rigid-flex designs. |
| [Horizon EDA](https://github.com/horizon-eda/horizon) | ⚡ Feature-rich EDA package with SQLite-backed part database. | 2016 | Altium Designer | Smaller component library ecosystem compared to KiCad. |
| [Fritzing](https://github.com/fritzing/fritzing-app) | 🍞 Breadboard-oriented beginner-friendly schematic & PCB tool. | 2007 | Tinkercad Circuits | Unsuitable for complex multi-layer or high-speed routing. |

---

### 📡 HDL Simulation & Verification

| Tool | Description | Year | Commercial Alternative | Key Deficiency |
|---|---|---|---|---|
| [Verilator](https://github.com/verilator/verilator) | 🚀 Fastest Verilog/SystemVerilog simulator. | 1998 | Synopsys VCS | 2-state cycle-accurate only; lacks native 4-state (X/Z) support. |
| [Icarus Verilog](https://github.com/steveicarus/iverilog) | 💡 Lightweight Verilog simulator & synthesizer. | 1998 | Siemens Questa | Limited SV support for OOP and complex assertions (SVA). |
| [GHDL](https://github.com/ghdl/ghdl) | 🔗 VHDL simulator with excellent IEEE support. | 2002 | Siemens Questa | VHDL-only; lacks multi-language (SV/SystemC) integration. |
| [sv2v](https://github.com/zachjs/sv2v) | 🔄 SystemVerilog to Verilog translator. | 2019 | — | Niche utility; limited by downstream tool features. |
| [Cocotb](https://github.com/cocotb/cocotb) | 🐍 Coroutine-based cosimulation testbench framework in Python. | 2013 | UVM / SystemVerilog | Simulation throughput constrained by Python-HDL IPC overhead. |
| [NVC](https://github.com/nickg/nvc) | ⚡ High-performance VHDL simulator utilizing LLVM code generation. | 2011 | Siemens Questa | Limited mixed-language simulation and SystemVerilog interoperability. |

---

### 💎 Logic Synthesis & FPGA Tools

| Tool | Description | Year | Commercial Alternative | Key Deficiency |
|---|---|---|---|---|
| [Yosys](https://github.com/YosysHQ/yosys) | 🔧 Extensible Verilog RTL synthesis suite. | 2012 | Synopsys DC | Lacks topographical awareness and advanced power-aware synthesis. |
| [Berkeley-ABC](https://github.com/berkeley-abc/abc) | 📐 Logic synthesis and verification system. | 2005 | Synopsys DC | Primarily a logic optimizer; lacks industrial timing-driven mapping. |
| [nextpnr](https://github.com/YosysHQ/nextpnr) | 🗺️ FPGA place-and-route (Lattice, ECP5, etc.). | 2018 | Xilinx Vivado | Lacks deep device optimizations for high-utilization designs. |
| [VTR](https://github.com/verilog-to-routing/vtr-verilog-to-routing) | 🏫 Academic FPGA CAD flow. | 2012 | — | Performance often trails vendor-specific tools. |
| [Holoso](https://github.com/Zubax/holoso) | 🐍 Compiles numerical Python kernels to synthesizable Verilog (HLS). | 2026 | MathWorks HDL Coder, AMD Vitis | Early stage; II>>1. |
| [CIRCT](https://github.com/llvm/circt) | 🏗️ LLVM MLIR-based next-generation circuit compiler & IR infrastructure. | 2020 | Synopsys DC | Rapidly evolving dialect specifications with a steep learning curve. |
| [SymbiYosys](https://github.com/YosysHQ/sby) | 🛡️ Front-end formal hardware verification flow for Yosys. | 2017 | Synopsys VC Formal | Limited support for complex temporal SVA assertions. |

---

### 🏗️ ASIC & Physical Design Flows

| Tool | Description | Year | Commercial Alternative | Key Deficiency |
|---|---|---|---|---|
| [OpenROAD](https://github.com/The-OpenROAD-Project/OpenROAD) | 🤖 Autonomous RTL-to-GDSII flow. | 2018 | Cadence Innovus | ~2.1x area penalty; lacks manual congestion "knobs". |
| [OpenLane](https://github.com/The-OpenROAD-Project/OpenLane) | 🏗️ Automated ASIC flow (real tape-outs). | 2020 | Cadence Innovus | Rigid; difficult to customize for non-standard cells. |
| [OpenSTA](https://github.com/The-OpenROAD-Project/OpenSTA) | ⏱️ Static timing analysis engine. | 2018 | Synopsys PrimeTime | Lacks Signal Integrity (SI) and variation-aware modeling. |
| [SiliconCompiler](https://github.com/siliconcompiler/siliconcompiler) | ⚙️ Modular, automated hardware build tool & compiler framework. | 2021 | Cadence Flow Manager | Wrapper orchestrator; inherits underlying toolchain limits. |
| [Coriolis](https://coriolis.lip6.fr/) | 🔬 Real-time symbolic & physical ASIC place-and-route suite. | 2000 | Cadence Innovus | Complex toolchain setup and steep learning curve. |

---

### 🔍 Layout Editors & Viewers

| Tool | Description | Year | Commercial Alternative | Key Deficiency |
|---|---|---|---|---|
| [Magic VLSI](https://github.com/libresilicon/magic-8.22017) | 🏛️ Venerable interactive layout editor. | 1983 | Cadence Virtuoso | Lacks Schematic Driven Layout (SDL) and FinFET extraction. |
| [KLayout](https://github.com/KLayout/klayout) | 🔭 Powerful GDS/OASIS viewer and editor. | 2006 | Cadence Virtuoso | Lacks integrated PDK management and real-time SDL probing. |
| [Glayout](https://github.com/ALIGN-analoglayout/glayout) | 🎨 Generative layout framework for automated analog/mixed-signal layout. | 2023 | Virtuoso Layout XL | Limited PDK support outside SkyWater and GF180. |
| [GDS3D](https://github.com/tritondownload/GDS3D) | 🧊 3D hardware-accelerated GDSII layout viewer. | 2013 | Calibre RVE | Viewer-only; no DRC or interactive layout editing features. |

---

### ⚡ Analog & Mixed-Signal Tools

| Tool | Description | Year | Commercial Alternative | Key Deficiency |
|---|---|---|---|---|
| [ngspice](https://github.com/imr/ngspice) | 📈 SPICE circuit simulator (industry-grade). | 1999 | Cadence Spectre | Lacks native Verilog-A support and certified model implementations. |
| [Xschem](https://github.com/stefanschippers/xschem) | 📝 Schematic capture for analog/mixed-signal. | 2004 | Cadence Virtuoso | Lacks unified Library Manager and design management infrastructure. |
| [ALIGN](https://github.com/ALIGN-analoglayout/ALIGN-public) | 🤖 Automated analog layout synthesis. | 2018 | Virtuoso Layout XL | Cannot yet replicate manual "expert tricks" of human designers. |
| [Qucs-S](https://github.com/ra3xdh/qucs_s) | 📊 Universal GUI for circuit simulation supporting ngspice and Xyce. | 2014 | Keysight ADS | Relies on external backends for actual SPICE solving. |
| [Xyce](https://xyce.sandia.gov) | ⚡ Massively parallel, SPICE-compatible analog simulator from Sandia Labs. | 2002 | Cadence Spectre | Requires complex MPI multi-node configuration for clusters. |
| [NodeSim](https://www.nodesimapp.com) | ⚡ Free browser-based SPICE simulator via ngspice WebAssembly with 277+ models, PTM BSIM3/BSIM4 CMOS, LTspice `.asc` import & KiCad `.net` export. | 2026 | NI Multisim, LTspice | Single-threaded browser WASM engine; non-SPICE MCUs are pinout stubs. |

---

## ☁️ SaaS & Hosted Platforms

> **Market Overview:** The global EDA and Cloud EDA market is valued at **~$15B–$17B+** (projected to exceed **$24B by 2030** at ~10% CAGR). The sector is **highly concentrated (oligopolistic / winner-take-most)**—dominated by giants Synopsys, Cadence, and Siemens EDA—while high-growth SaaS startups capture specialized niches in AI-driven PCB synthesis, browser simulation, and collaborative hardware workflows.

| Product | Description | Pricing | Free Tier Limit | Major Clients |
|---|---|---|---|---|
| [Flux.ai](https://www.flux.ai) | 🤖 AI-driven browser-based PCB design. | $20/mo | 14-day trial | Luxonis, Geocene |
| [Synopsys Cloud](https://www.synopsys.com/cloud.html) | ☁️ Flagship IC tools (pay-as-you-go). | Per-minute | Free reference designs | NVIDIA, Intel, AMD |
| [Cadence OnCloud](https://www.cadence.com/en_US/home/solutions/oncloud.html) | 🛍️ On-demand simulation marketplace. | Token-based | 8-hour free trial | Apple, NVIDIA, Samsung |
| [JITX](https://www.jitx.com) | 🐍 Python-based hardware automation. | Sales-led | Free for public designs | Lockheed Martin |
| [Wokwi](https://wokwi.com) | ⚡ Browser simulation for embedded systems & custom ASIC. | $7/mo | Free for public projects | Arduino, Raspberry Pi |
| [AllSpice](https://www.allspice.io) | 🐙 Git-native hardware design review & collaboration. | $49/seat/mo | 30-day free trial | Brex, Formlabs |
| [Quilter](https://www.quilter.ai) | 🧠 Autonomous AI compiler for high-density multi-layer PCB layout. | Usage-based | 1 free build / mo | Robotics & Drone Startups |

---

## 🧰 Tools & Utilities

| Tool | Description | Year |
|---|---|---|
| [SkyWater 130nm PDK](https://github.com/google/skywater-pdk) | 🛠️ Free manufacturable PDK. | 2020 |
| [Open_PDKs](https://github.com/RTimothyEdwards/open_pdks) | ⚙️ Open PDK setup tools. | 2020 |
| [Netgen](https://github.com/RTimothyEdwards/netgen) | 🧬 LVS (Layout vs Schematic). | 1997 |
| [GF180MCU PDK](https://github.com/google/gf180mcu-pdk) | 🏭 GlobalFoundries 180nm open-source PDK. | 2022 |
| [IHP Open PDK](https://github.com/IHP-GmbH/IHP-Open-PDK) | 📡 130nm BiCMOS open-source PDK for high-frequency RF. | 2023 |
| [Spintop](https://github.com/the-spintop/spintop) | 🧪 Test-automation and measurement framework for hardware. | 2020 |

---

## 🧪 Experimental & Research

| Tool | Primary Area | Description |
|---|---|---|
| [PyMTL](https://github.com/cornell-brg/pymtl) | 🐍 Hardware Modeling | Python-based hardware modeling framework. |
| [OpenPiton](https://github.com/PrincetonUniversity/openpiton) | 🏰 Research SoC | Manycore open research processor platform. |
| [PRGA](https://github.com/PrincetonUniversity/prga) | 💎 FPGA Workflow | Research FPGA architecture exploration workflow. |
| [Chisel](https://github.com/chipsalliance/chisel) | ⚡ Hardware Construction | Scala-based hardware description language for parameterized RTL generation. |
| [SpinalHDL](https://github.com/SpinalHDL/SpinalHDL) | 🧬 HDL Alternative | High-level Scala-based language with automated safety & clock crossing checks. |
| [Amaranth](https://github.com/amaranth-lang/amaranth) | 🐍 Python HDL | Python-based HDL and toolchain for synchronous digital design. |

---

## 🤝 Community & Learning Resources

- [EDAboard](https://www.edaboard.com) – 💬 Largest international EDA discussion forum.
- [r/VLSI](https://www.reddit.com/r/VLSI/), [r/FPGA](https://www.reddit.com/r/FPGA/), [r/chipdesign](https://www.reddit.com/r/chipdesign/).
- [KiCad Discord](https://discord.com/invite/FANuKv8sZn) – 🎧 Official community.
- [VLSIGuru](https://vlsiguru.com) – 🎓 Training resources.

## 📝 Contributing

Contributions are **highly welcome**! Ensure tools are **actively maintained** and provide a clear one-sentence description.

## ✨ Star History

[![Star History Chart](https://api.star-history.com/svg?repos=ishandutta2007/Awesome-EDA&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-EDA&type=date&legend=top-left)
