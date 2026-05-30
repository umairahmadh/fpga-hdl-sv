# 02 · HDL / SystemVerilog

**Part of [FPGA Journey](https://github.com/umairahmadh/fpga-journey)**

> Getting fluent in SystemVerilog — the language, the simulation workflow, and the first real project: a UART transmitter/receiver with a self-checking testbench.

The goal here is not just syntax. It's understanding *why* HDL looks the way it does, and building the habit of **always simulating before synthesizing**.

---

## 🎯 Learning Objectives

- SystemVerilog syntax: modules, ports, `logic`, `always_ff`, `always_comb`, `assign`
- The blocking (`=`) vs. non-blocking (`<=`) assignment distinction — internalize this
- Parameterization with `#(parameter ...)` — write reusable hardware
- How to write a simulation testbench: stimulus, golden model, automatic pass/fail
- UART protocol: start bit, data bits, parity, stop bit, baud rate
- Running Icarus Verilog or Verilator + viewing waveforms in GTKWave

---

## 📁 Structure

```
fpga-02-hdl-sv/
├── 01_combinational/
│   ├── mux_2to1.sv
│   ├── mux_2to1_tb.sv
│   ├── priority_encoder.sv
│   ├── priority_encoder_tb.sv
│   └── README.md
├── 02_sequential/
│   ├── d_ff.sv
│   ├── shift_register.sv       # Parametric width
│   ├── counter.sv              # Up/down, parametric width, load
│   ├── edge_detector.sv        # Rising/falling/both edge detect
│   ├── debouncer.sv            # Switch debounce (parametric cycles)
│   ├── tb/                     # Self-checking testbenches for each
│   └── README.md
├── 03_fsm/
│   ├── traffic_light_moore.sv
│   ├── sequence_detector_mealy.sv
│   ├── tb/
│   └── README.md
├── 04_uart/                    ← First "real" project
│   ├── rtl/
│   │   ├── uart_tx.sv          # Transmitter FSM
│   │   ├── uart_rx.sv          # Receiver FSM + oversampling
│   │   └── uart_top.sv         # TX + RX wired together (loopback)
│   ├── tb/
│   │   ├── uart_tx_tb.sv       # Checks byte transmission bit by bit
│   │   ├── uart_rx_tb.sv       # Feeds known bits, checks output byte
│   │   └── uart_loopback_tb.sv # End-to-end self-checking loopback
│   ├── sim/
│   │   └── waveforms/          # GTKWave screenshots
│   ├── Makefile                # `make sim` runs the testbench
│   └── README.md               # Block diagram + how it works
└── hdlbits_solutions/
    ├── README.md               # Notes on tricky problems
    └── *.sv                    # Selected solutions with comments
```

---

## ✅ Project Checklist

- [ ] 2-to-1 and 4-to-1 multiplexer with testbench
- [ ] Parametric shift register (width, direction)
- [ ] Parametric counter (up/down, synchronous load, enable)
- [ ] Edge detector (all three modes)
- [ ] Button debouncer
- [ ] Moore FSM: traffic light (3-state)
- [ ] Mealy FSM: "101" sequence detector
- [ ] **UART transmitter** — byte in → serial bits out, verified
- [ ] **UART receiver** — serial bits in → byte out, verified
- [ ] **UART loopback** — end-to-end self-checking test
- [ ] HDLBits: complete all Verilog Language + Circuits sections

---

## 🛠️ Simulation Workflow

```bash
# Icarus Verilog (simplest to get started)
iverilog -g2012 -o sim.out rtl/uart_tx.sv tb/uart_tx_tb.sv
./sim.out
gtkwave dump.vcd

# Verilator (faster, stricter — use for larger designs)
verilator --lint-only -Wall rtl/uart_tx.sv        # lint first
verilator --binary --timing rtl/uart_tx.sv tb/uart_tx_tb.sv
./obj_dir/Vuart_tx_tb
```

Each project folder has a `Makefile` with a `sim` target so you just run `make`.

---

## 🔑 Key Concepts to Nail Here

**Blocking vs. non-blocking — the one rule:**
- `always_comb` (combinational) → use blocking `=`
- `always_ff` (sequential / clocked) → use non-blocking `<=`
- Never mix them in the same always block. Never use blocking in a clocked block.

**Testbench anatomy (every testbench should have this):**
```systemverilog
// 1. Generate clock
// 2. Apply reset
// 3. Drive stimulus
// 4. Check output against golden model
// 5. $display("PASS") or $fatal(1, "FAIL: ...");
```

If your testbench doesn't have step 4 and 5, it's not a testbench — it's a waveform viewer helper.

---

## 📖 Resources

- [HDLBits](https://hdlbits.01xz.net) — do the entire site
- [asic-world Verilog reference](http://www.asic-world.com/verilog/veritut.html)
- [nandland UART tutorial](https://nandland.com/uart-serial-port-module/)
- [Icarus Verilog docs](https://steveicarus.github.io/iverilog/)
- [GTKWave user guide](https://gtkwave.sourceforge.net)

---

**← Previous:** [01 · Foundations](https://github.com/umairahmadh/fpga-01-foundations) &nbsp;|&nbsp; **Next →** [03 · Peripherals](https://github.com/umairahmadh/fpga-03-peripherals)
