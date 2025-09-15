# fpga-digital-filter-report

Design of Digital Filters on FPGA for Low Power
An interactive web-based report and source code for a final year engineering project focused on designing, implementing, and verifying a low-power digital lattice filter on a Xilinx Artix-7 FPGA.
📖 Table of Contents
Project Overview

Key Features

Technology Stack

Project Structure

Core Concepts Explored

Screenshots

Author

🚀 Project Overview
This project covers the complete design and verification flow of a digital FIR filter optimized for low-power applications. The process began with mathematical modeling and coefficient extraction in MATLAB, followed by hardware implementation in Verilog targeting a Xilinx Artix A7 FPGA. The final stage involved hands-on hardware verification using a signal generator and a Digital Storage Oscilloscope (DSO) to validate the filter's real-world performance.

The interactive report (linked above) was created to serve as a comprehensive revision tool and project showcase.

✨ Key Features
Mathematical Design: Filter specification and coefficient generation using MATLAB.

Hardware Implementation: Modular lattice filter structure coded in Verilog for optimal hardware mapping.

FPGA Synthesis & P&R: Complete flow using the Vivado Design Suite.

Low-Power Techniques: Implementation considering clock gating, operand isolation, and efficient arithmetic using DSP slices.

Hardware Verification: Real-time signal processing validated on an Artix-7 board.

Interactive Report: A single-page web application built with HTML, Tailwind CSS, and Chart.js to visualize and explain the project.

💻 Technology Stack
Hardware: Xilinx Artix A7 FPGA

HDL: Verilog

Modeling & Simulation: MATLAB (Signal Processing Toolbox)

FPGA Tools: Xilinx Vivado Design Suite

Verification: Digital Storage Oscilloscope (DSO), Signal Generator

Web Report: HTML5, Tailwind CSS, Chart.js

📂 Project Structure
The repository is organized as follows:

fpga-digital-filter-report/
│
├── 📄 index.html              # The interactive web report (your GitHub Pages site)
├── 📄 README.md                # This file
├── 📂 source_code/
│   ├── 📂 hdl/                 # Contains all the Verilog (.v) source files
│   │   ├── filter_top.v
│   │   └── lattice_stage.v
│   └── 📂 matlab/              # MATLAB scripts (.m) for design and verification
│       ├── generate_coeffs.m
│       └── simulate_filter.m
├── 📂 docs/
│   └── Final_Project_Report.pdf # Your original, detailed project report document
└── 📄 LICENSE                   # The project license file

🧠 Core Concepts Explored
Digital Signal Processing (DSP)

FIR vs. IIR Filter Trade-offs

Lattice Filter Architecture

Fixed-Point Arithmetic & Quantization Effects

FPGA Design Flow (RTL, Synthesis, Place & Route, Timing Analysis)

Low-Power Digital Design Techniques

Hardware-in-the-loop Verification

📸 Screenshots
(Add a screenshot of your interactive report here! You can also add diagrams of your filter structure or a photo of your hardware setup.)

👤 Author
Jagadeesh

GitHub: @jagadeesh21k

LinkedIn: [https://www.linkedin.com/in/jagadeeshkasani21/]
