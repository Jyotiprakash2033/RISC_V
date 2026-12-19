# Presentation Demo: Terminal Commands

Open a PowerShell terminal in the repository root:

```powershell
cd C:\Users\ayush\OneDrive\Desktop\8bitcpu
```

Run each section in order. Close GTKWave after inspecting each waveform before
running the next section.

## 1. Base CPU

```powershell
python tools\assembler.py program.asm program.mem
iverilog -g2012 -I src -s tb_cpu -o cpu_demo.vvp src\*.v tb\tb_cpu.v
vvp cpu_demo.vvp
gtkwave cpu_sim.vcd
```

Expected: `RESULT: PASS`, `Final OUTPORT = ...001e` (30), and all faults are 0.

## 2. ML Accelerator Dot Product

```powershell
python tools\assembler.py program_ml.asm program_ml.mem
iverilog -g2012 -I src -s tb_cpu_ml -o ml_demo.vvp src\*.v tb\tb_cpu_ml.v
vvp ml_demo.vvp
gtkwave ml_accel.vcd
```

Expected: `RESULT: PASS`, accumulator and `out_port` are 408, and all faults are 0.

## 3. Linear Regression with DMA

```powershell
python tools\assembler.py program_linreg.asm program_linreg.mem
iverilog -g2012 -I src -s tb_cpu_linreg -o regression_demo.vvp src\*.v tb\tb_cpu_linreg.v
vvp regression_demo.vvp
gtkwave linear_regression.vcd
```

Expected: predictions `28, 26, 13, 15`, `out_port = 82`, four DMA fetches, four
dot products, zero per-dot errors, and all faults are 0.

## Run All Three Automatically

```powershell
.\run.bat
```

The batch file runs the same sequence and opens each waveform.