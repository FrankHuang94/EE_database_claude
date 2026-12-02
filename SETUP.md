# Setup

Everything in this curriculum runs on free, open-source tools. Only the first block below (Python + ngspice) is needed for Terms 1–2. Install the rest when the course that uses it begins.

| Tool | Used for | Needed from |
|---|---|---|
| Python 3.10+ with NumPy, SciPy, SymPy, Matplotlib | Labs, verification scripts, figures | Course 01 |
| JupyterLab | Lab notebooks | Course 01 |
| A C compiler (GCC or Clang) with AddressSanitizer | C labs (`make c`) | Course 05 (05-05 onward) |
| ngspice | Circuit simulation | Course 06 (first used in 07-02) |
| Icarus Verilog | Verilog simulation | Course 08 |
| Verilator | Fast simulation, lint | Course 08 |
| GTKWave (or another VCD viewer) | Waveform viewing | Course 08 |
| Yosys | Logic synthesis | Course 08 (FPGA) / Course 19 |
| LLVM (clang, lld, llvm tools) | Cross-compiling and linking for RISC-V, Arm and Cortex-M | Course 14 |
| QEMU (`qemu-system-arm`) | Running bare-metal Cortex-M firmware | Course 18 (18-02) |
| *Optional:* KiCad | Schematics/PCB | Capstone C3 (optional) |
| *Optional:* Docker + OpenLane-style flow on SkyWater 130 nm | RTL-to-GDS | Course 19, Capstone C2 |

## 1. Get the repository

```bash
git clone https://github.com/FrankHuang94/EE_database_claude.git
```

```bash
cd EE_database_claude
```

## 2. Python environment

### Option A: venv + pip (macOS, Linux, WSL)

```bash
python3 -m venv .venv
```

```bash
source .venv/bin/activate
```

```bash
pip install -r requirements.txt
```

### Option B: conda / mamba (easiest on macOS and native Windows)

```bash
conda env create -f environment.yml
```

```bash
conda activate bsee
```

The conda environment also installs ngspice and Icarus Verilog from conda-forge.

Launch the notebooks with:

```bash
jupyter lab
```

## 3. Simulators and HDL tools

### Linux (Ubuntu/Debian) and Windows via WSL2

On Windows, install **WSL2 with Ubuntu** (Microsoft's documentation: "Install WSL"), then follow the Linux steps inside Ubuntu. WSL is the recommended Windows route, because ngspice, Icarus Verilog, Verilator and the ASIC flow all run natively there.

```bash
sudo apt-get update
```

```bash
sudo apt-get install -y build-essential ngspice iverilog verilator gtkwave yosys llvm clang lld qemu-system-arm
```

The `llvm`, `clang` and `lld` packages provide the assembler (`llvm-mc`), compiler and linker (`ld.lld`) that Course 14 uses to build and run RISC-V, Arm and x86 code. `qemu-system-arm` emulates the Cortex-M4 board on which Course 18's labs run their firmware.

### macOS (Homebrew)

```bash
brew install ngspice icarus-verilog verilator yosys llvm lld qemu
```

Homebrew installs LLVM without putting it on your `PATH`; Course 14's scripts also look in Homebrew's `llvm/bin` directory, so no further step is needed for them.

The C compiler comes with Apple's command-line tools (`xcode-select --install`); its Clang supports the sanitizers `make c` uses, except leak detection, which runs only on Linux.

For waveforms, either install GTKWave (`brew install --cask gtkwave`; if that cask is unavailable for your macOS version, use the alternative below) or view `.vcd` files with a waveform-viewer extension in VS Code.

### All platforms: OSS CAD Suite (alternative)

YosysHQ's **OSS CAD Suite** bundles Yosys, Icarus Verilog, Verilator, GTKWave, nextpnr and the iCE40 FPGA tools as one download for Linux, macOS and Windows. Get it from the YosysHQ `oss-cad-suite-build` releases page on GitHub. It is a good choice when package managers lag behind.

## 4. Smoke test: confirm everything works

From the repository root, with your Python environment active:

```bash
python tools/run_spice.py smoke
```

```bash
python tools/run_hdl.py
```

```bash
python tools/run_verify.py
```

You should see `PASS` for the smoke netlist (an RC circuit whose voltage at one time constant must equal 63.2% of the step), `PASS` for the smoke testbench (a half adder), and `PASS` for every verification script.

To run **every** check that CI runs (generated files, links, template structure, markdown lint, verification, notebooks, ngspice, HDL, C):

```bash
make check
```

Markdown lint uses Node.js (`npx`). If you don't have Node, run the other targets individually (`make verify spice hdl c notebooks`).

## 5. Reading the material as a website (optional)

```bash
mkdocs serve
```

Then open <http://127.0.0.1:8000>. The site uses symbolic links in `docs/`, which work on macOS, Linux and WSL. On native Windows, enable Git symlink support or use WSL.

## 6. The ASIC flow (Course 19 and Capstone C2; optional)

**You do not need a full ASIC flow for any required work.**

- **Course 19 labs** run in Python, ngspice and Icarus Verilog. The timing lab (19-10) uses a subset of SkyWater's open SKY130 standard-cell library that is extracted into the repository, so no PDK installation is needed.
- **Capstone C2, Route 1** needs Icarus Verilog and Verilator (§3) and Yosys. Install Yosys from PyPI at the version CI pins, so your synthesis results match the reference exactly:

  ```bash
  pip install yowasp-yosys==0.71.0.0.post1285
  ```

**Optional: a full RTL-to-GDS flow.** Capstone C2's Route 2 and the "Optional extensions" of 19-10 and 19-11 take a design through place and route on SKY130 with an open-source flow such as OpenROAD-flow-scripts or OpenLane, usually run inside Docker. These projects have been renamed, forked and re-homed over the past few years, and this repository has not verified their current installation steps (open issue 4 in [PROGRESS.md](PROGRESS.md)). Follow the flow's own documentation, and expect post-route results to differ from the teaching models.

## 7. Optional hardware kit

Every lab is simulation-first, so no hardware is required. For learners who want physical intuition, these low-cost items support the optional hardware versions of selected labs. Product examples are as of Nov 2026; check current models and prices.

| Item | Why | Example |
|---|---|---|
| Solderless breadboard + jumper wires | Build circuits without soldering | Any 830-point board |
| Component kit | Resistors (E12 values), ceramic/electrolytic capacitors, inductors, diodes, LEDs, NPN/PNP BJTs, small MOSFETs, general-purpose op-amps, 555 timer | Assorted kits from electronics distributors |
| Digital multimeter | Voltage, current, resistance, continuity | Any auto-ranging DMM with a fused current input |
| USB oscilloscope + function generator | See transients and frequency response | A USB multi-instrument such as Digilent's Analog Discovery series |
| Microcontroller boards | Course 18 labs | A Raspberry Pi Pico-class (RP2040/RP2350) board and an ESP32-class board |
| Small FPGA board | Course 08 labs on real hardware | A Lattice iCE40-based board supported by the open-source toolchain (e.g., iCEBreaker-class boards) |
| Bench power supply (optional) | Variable supply with current limit | Any 0–30 V / 0–3 A linear or switching bench supply |

> **Safety.** Labs use low voltages (≤ 15 V). Never connect anything to mains voltage. Large inductors produce dangerous voltage spikes when their current is interrupted; Chapter [07-02](courses/07-circuit-analysis-2-transient-and-ac/chapters/07-02-first-order-rc-rl-transients.md) explains why.
