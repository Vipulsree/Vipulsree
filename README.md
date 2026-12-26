<img src="assets/banner.svg" width="100%" alt="Vipul S. Verilog to layout, firmware, apps and models.">

Hi, I'm Vipul. I study Electronics and Communication Engineering at RV College of Engineering in Bengaluru.

Most of my work is chip design: writing the Verilog, proving it does what it should, and taking it through to a layout with open-source tools. I also build what goes around the hardware, from ESP32 firmware and Android apps to Windows tools and MATLAB models.

<p>
  <img src="https://skillicons.dev/icons?i=python,cpp,matlab,kotlin,cs,dotnet,flutter,androidstudio,latex,git" alt="Python, C++, MATLAB, Kotlin, C#, .NET, Flutter, Android Studio, LaTeX, Git">
</p>

**On the chip side:** Verilog, SystemVerilog, cocotb, SymbiYosys, OpenROAD, Vivado

## Chip design

| Project | What it does | Built with |
| --- | --- | --- |
| **Serial protocol bridge** | Connects chips that speak UART, SPI and I²C. Taken from Verilog to a finished layout on the open SkyWater 130 nm process: 67 of 67 tests pass, five properties are formally proved, and the layout has no DRC errors. Team project. | Verilog, cocotb, OpenROAD |
| **[I3C to I²C bridge](https://github.com/shrimahe/TinyTapeout_I3C_to_I2C_bridge)** | Puts older I²C devices on a newer I3C bus, and fits in a single Tiny Tapeout tile. With [Shridattha](https://github.com/shrimahe), [Shreevathsa](https://github.com/shrvthsk) and Anay Katti. | Verilog, cocotb, SymbiYosys |
| **Assertions written by LLMs** | Asks language models to write checks for a PCIe to AXI bridge, then plants bugs in the design to see which checks catch them. | SystemVerilog, Python, Vivado |

## Apps and connected hardware

| Project | What it does | Built with |
| --- | --- | --- |
| **Atmos and Slab** | Two Android weather apps. Atmos is a floating island you can touch, drawn live in 3D. Slab puts one giant 3D number front and centre. | Kotlin, Jetpack Compose, OpenGL ES |
| **[Apartment safety system](https://github.com/shrimahe/xAI_DIM-SNS)** | Sensor nodes watch for fire and gas, a local language model explains each alert in plain words, and a live map guides people to a safe exit. With [Shridattha](https://github.com/shrimahe) and [Shreevathsa](https://github.com/shrvthsk). | ESP32, MQTT, Python, Flutter |
| **Modbus logger** | A Windows app that polls several industrial devices at once, charts the readings and saves them. | C#, WPF, SQLite |

## Models and simulation

| Project | What it does | Built with |
| --- | --- | --- |
| **[Indian bowed instruments](https://github.com/Vipulsree/indian-bowed-instruments)** | A physical model of how the sarangi, esraj, dilruba and others vibrate, with sound you can listen to. | Python |
| **[Anti-lock braking controller](https://github.com/Vipulsree/abs-controller-pil)** | Runs the braking code on an emulated Arm Cortex-M7 and checks that it matches the original model on dry, wet, icy and snowy roads. A MathWorks challenge project. | MATLAB, Simulink |
| **Battery cooling** | A reinforcement learning controller for cooling a battery pack, compared with three conventional controllers on standard drive cycles. | MATLAB |
| **Smart surfaces for radio** | How a reconfigurable surface can help a radio that runs on harvested energy share spectrum with others. | MATLAB |

Projects without a link are in private repos. Ask me if you'd like to see one.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=Vipulsree&hide_border=true&background=0d1b1e&ring=e4572e&fire=e4572e&currStreakLabel=ffc857&sideLabels=f3f1e7&currStreakNum=f3f1e7&sideNums=f3f1e7&dates=8fa8a8&stroke=21494a">
    <img src="https://streak-stats.demolab.com?user=Vipulsree&hide_border=true&ring=e4572e&fire=e4572e&currStreakLabel=b33a16" alt="GitHub contribution streak">
  </picture>
</p>
