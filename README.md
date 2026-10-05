# Hi, I'm Satvik 👋

I am a Computer Engineering student at the University of Massachusetts Amherst with interests in hardware systems, FPGA development, embedded systems, verification, and computer architecture.

Engineering interests me because building something is rarely as simple as finding the correct answer. A design has to work within real constraints, interact with other systems, and survive situations that were not obvious when the idea first started. Through coursework, research, and independent projects, I have become especially interested in turning ideas into hardware that can actually be tested and used.

## 💡 How I Approach Engineering

My approach to engineering has changed considerably as I have worked on larger projects.

I used to think successful engineering mostly came down to getting the technical design right. Experience has shown me that the process is much broader. Requirements can change, assumptions can be wrong, and a system that works perfectly in simulation can behave very differently once it reaches physical hardware.

When something fails, I try to understand what the failure reveals about the system rather than immediately searching for a quick fix. Debugging often exposes assumptions that were invisible during the original design process. Those moments have become some of the most valuable parts of my projects.

Communication plays an equally important role in that process. Explaining an architecture to another engineer forces me to understand my own decisions more clearly. Good technical work becomes much more useful when the reasoning behind it can be communicated to teammates, advisors, and users.

## 🔬 Research

### SVA to RTL Runtime Monitor Generation

I am conducting undergraduate research on translating SystemVerilog Assertions into synthesizable RTL runtime monitors.

Assertions are extremely useful during simulation and formal verification, but verification becomes more difficult once a design moves toward emulation, FPGA deployment, or physical hardware. My research explores how temporal properties can be transformed into hardware monitors that continue checking system behavior during execution.

The project has required me to work across SystemVerilog, temporal logic, RTL generation, synthesis, formal verification, and automated validation. One of the most interesting challenges has been preserving the exact timing semantics of an assertion after converting it into hardware.

Working on this problem has taught me that correctness is not simply about producing RTL that compiles. A monitor can synthesize successfully while still checking the wrong behavior by a single clock cycle. That distinction has pushed me to think more carefully about validation and what it actually means for generated hardware to be correct.

## 💻 Featured Projects

### RISC V FPGA System on Chip

I built and deployed a RISC V based system on chip on an iCE40 FPGA using the PicoRV32 processor.

The system includes on chip memory, memory mapped peripherals, UART communication, performance counters, configurable workloads, and fault injection capabilities. A host interface allows the FPGA to receive commands and report information about the running processor.

One of the most useful lessons came after the RTL was already working correctly in simulation. The first hardware implementation became unstable when I attempted to operate it at 100 MHz. Timing analysis showed that the physical implementation could not reliably support that target.

Instead of treating the problem as a failed design, I used the timing results to reconsider the operating constraints of the system. After adjusting the implementation and clock frequency, I achieved stable operation at 50 MHz.

That experience changed how I think about digital design. Functional correctness is only one part of building hardware. Timing, physical constraints, interfaces, and implementation decisions ultimately determine whether a design works outside the simulator.

### SIMD Vector Processing Unit

I designed a custom SIMD vector processing unit in SystemVerilog to explore parallel datapaths and processor microarchitecture.

The processor uses eight parallel INT8 execution lanes and a four stage pipeline. A sixteen entry register file and integrated SRAM provide local data storage, while a parallel reduction structure supports dot product operations.

I also explored sparsity aware execution so that unnecessary computation can be avoided when operand values do not contribute to the final result.

Building the processor pushed me to think beyond individual RTL modules. Pipeline organization, data movement, register access, control logic, and execution resources all have to cooperate for the architecture to behave as one system.

### Microarchitecture Performance Monitor

I developed a parameterizable hardware performance monitoring unit in SystemVerilog.

The design tracks multiple architectural events using independent counters while supporting configurable event counts and counter widths. Saturating counters prevent overflow, and global enable logic controls when measurements are collected.

This project gave me experience designing reusable RTL rather than hardware for only one fixed configuration. Parameterization forced me to consider how design decisions scale when the surrounding architecture changes.

## 🛠 Senior Design

### Automatic Hardware in the Loop Embedded Device Tester

For my senior design project, my team is developing a hardware platform for automatically testing embedded devices.

The system is designed to sit between a host computer and a device under test. It can generate digital and analog stimulus, measure device responses, and determine whether the hardware behaves as expected.

Our goal is to make embedded testing more repeatable while reducing the amount of manual interaction required from an engineer.

Working with a team has made communication part of the engineering problem itself. Every interface and design decision has to be understood by multiple people before separate pieces of hardware and software can eventually operate together.

## 🧠 What Engineering Has Taught Me

Some of my most valuable engineering experiences started with something not working.

A simulation disagrees with the hardware. An assertion fires one clock cycle later than expected. A timing target turns out to be unrealistic. An architecture that looked simple becomes complicated once its interfaces are considered.

Each problem forces me to revise my understanding of the system.

I have learned to see engineering as an iterative process rather than a straight path from an idea to a finished product. Designing, testing, communicating, failing, and revising are all parts of the same process.

The projects I enjoy most are the ones that force me to understand a system at several levels. I want to know how an architecture works conceptually, how that architecture becomes RTL, how the RTL maps onto hardware, and what happens when the physical implementation does not behave exactly as expected.

## 🚀 What I Am Exploring Now

I am currently expanding my knowledge of digital hardware through coursework and independent projects involving VLSI, formal verification, computer architecture, FPGA systems, and hardware verification.

I am also beginning a long term personal project focused on designing my own system on chip. My goal is to move through the complete development process from architecture and RTL to verification, physical design, and eventually fabrication.

There is still a huge amount for me to learn, which is exactly what makes hardware engineering exciting to me.

## 🔧 Technologies

SystemVerilog

Verilog

Python

C

RISC V

FPGA Development

Digital Logic Design

RTL Design

Formal Verification

Linux

Git

Yosys

Icarus Verilog

HSPICE

Cadence Virtuoso

## 📫 Connect With Me

I am always interested in learning more about hardware engineering, computer architecture, FPGA systems, embedded systems, and verification.

Feel free to explore my repositories to see the projects I am currently building.
