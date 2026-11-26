---
marp: true
theme: default
class: default
size: 16:9
paginate: true
header: 國立陽明交通大學 電子與光子學士學位學程
headingDivider: 1
style: |
  section::after {
    content: attr(data-marpit-pagination) '/' attr(data-marpit-pagination-total);
  }
  
  .small-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 1rem;
  }
  .small-grid img {
    width: 50%;
  }
  .middle-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 1rem;
  }
  .middle-grid img {
    width: 75%;
  }
  .grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 10px;
  }
  .grid img {
    width: 100%;
  }
  .red-text {
    color: red;
  }
  
  .blue-text {
    color: blue;  
  }

  .small-text {
    font-size: 0.50rem;
  }
---
# Computer Organization
- CPU
- Main memory
- Execution of the program
- Bus and interface
- Storage device

# von Neumann Model
![w:600 von Neumann Model](asset/image/ch03_von_neumann_model.webp)

# CPU Basics
- Arithmetic/Logic Unit (ALU): perform operations (+, -, AND, XOR) on data
- Control Unit (CU): fetches instructions from memory, decodes them, and generates control signals to ALU, memory, and I/O devices
- Registers: temporary storage of information within the CPU
- Bus: transfer bit patterns (data, address, control) between CPU and main memory

![w:600](asset/image/ch03_cpu_bus_memory_0.png)

# Linkage Architecture between CPU and Memory
![w:600](asset/image/ch03_cpu_bus_memory_1.jpg)

# Central Processing Unit (CPU)
CPU is the brain of a computer, a chip with extremely complex circuits, which is used to execute program instructions stored in memory and control the processing and operation of digital data. It consists of
- Arithmetic Logic Unit (ALU)
- Control Unit (CU)
- Registers
- Cache

# Arithmetic Logic Unit
- Perform mathematical operations such as addition, subtraction, multiplication and division
- Perform logical operations such as AND, OR, NOT and XOR (eXclusive OR)

|p|q|p and q|p or q|p xor q|not p|
|-|-|-------|------|-------|-----|
|T|T|T      |T     |F      |F    |
|T|F|F      |T     |T      |F    |
|F|T|F      |T     |T      |T    |
|F|F|F      |F     |F      |T    |

# Control Unit
- Control the flow of computer execution programs.
- Direct each system unit to carry out the tasks required.
- Coordinate the operation of the various system units.
- For example, it moves the program instructions that need to be executed from memory to the register, decodes the instructions, and then hands them over to the ALU for operation, and then puts the results back into register or memory

# Register
- Registers are built directly into the processor core to temporarily store instructions or data. Registers offer the fastest speed and highest unit cost, but hold very little data.
- Registers can be accessed faster than the main memory, which can greatly increase the performance of the CPU.
- Two types of register
  - General-purpose register
  - Special-purpose register
    - Instruction register: hold the current instruction while the computer decodes and executes it
    - Program counter: store the memory address of the next command the computer needs to run

# Cache
- von Neumann bottleneck: No matter how fast the CPU and memory are, the overall system speed will ultimately be limited by the speed of the bus.
- Cache improves CPU performance by keeping frequently or recently used data and instructions close to the CPU, reducing expensive accesses to main memory.
- In modern processor architectures, the entire cache hierarchy (L1, L2, and usually L3) is integrated directly onto the silicon die of the CPU to minimize latency and maximize memory bandwidth.

# Cache Hierarchy
| Cache Level | Physical Location | Typical Size | Relative Speed|
| :--- | :--- | :--- | :--- |
| **L1 Cache** | Inside CPU Core (On-Die) | 32 KB – 64 KB | Fastest (~1 ns) |
| **L2 Cache** | On-Die (Near Core)  | 512 KB – 2 MB+ | Very Fast (~3–4 ns) |
| **L3 Cache** | On-Die (Shared)  | 8 MB – 96 MB+ | Fast (~10–15 ns) |

# Cache Location
![w:300](asset/image/ch03_cache_location.jpeg)

# Bus
In the architecture of the linkage between CPU and memory, there are some transmission tools for transmitting electronic signals, called bus.

| Bus | Purpose | Typical Direction |
|---|---|---|
| **Address Bus** | Specifies **where** to access | CPU → Memory |
| **Data Bus** | Transfers **what** is being read/written | CPU ↔ Memory |
| **Control Bus** | Specifies **what operation** to perform | Both directions |

CPU&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Memory
 │── Address: 1000 ───────►│
 │── Data: 42 ──────────►│
 │── Control: WRITE ───────►│

# Memory
- Memory is divided into various types based on speed, unit price, and attributes.
- Memory is used to store data and the results of calculations.
- In the von Neumann model, the memory stores both programs and data.
![w:600](asset/image/ch03_memory_types_3.webp)

# Main Memory Addressing
- Each location in main memory has an address to access its contents
- One dimensional; Random accessible; Access the content by the address (practically, also in binary)

| Address | Content |
|---|---|
|0000 0000 0000 0000| 10110101 |
|0000 0000 0000 0001| 01101011 |
|0000 0000 0000 0010| 11110001 |
|.....| ..... |
|1111 1111 1111 1111| 01010101 |

- Addresses are represented in 16 bits, with a maximum of 2<sup>16</sup> = 65,536 addresses

# More Main Memory, More Execution Speed
- Main memory is slower than cache, but still faster than hard drives.
- The larger the memory, the more programs and data can be loaded from the hard drive into memory, resulting in higher CPU execution efficiency.
- If the program or data is too large to load into limited memory, the CPU must read data or programs from the hard drive, which slows down the entire process.


# Memory: RAM & ROM
- RAM (Random Access Memory): Once power off, the data disappears
- ROM (Read-Only Memory): After power off, the ROM can retain its data and can be used to store programs used for boot.
- Both can read data randomly, but RAM allows users to freely rewrite content.

![bg right 50%](asset/image/ch03_memory_hierarchy.png)

# RAM: SRAM & DRAM
- SRAM is fast and expensive → Cache
- DRAM is slower and cheaper → Main Memory

| Feature | DRAM | SRAM |
|---|---|---|
| Full Name | Dynamic RAM | Static RAM |
| Speed | X | 4X |
| Cost | Cheaper | More expensive |
| Capacity | 4C | C |
| Refresh | Required | Not required |
| Storage Cell | 1 transistor + 1 capacitor | Typically 6 transistors |
| Volatile | Yes | Yes |

# ROM: PROM, EPROM, EEPROM
- PROM (Programmable ROM): Write once
- EPROM (Erasable Programmable ROM): Erase with UV light
- EEPROM (Electrically Erasable Programmable ROM): Erase electrically
> Flash memory is essentially an evolution of EEPROM. It makes for mass-storage devices such as SSDs, USB flash drives, and memory cards.

# Beyond Von Neumann Architecture
- We use bus (system bus) to illustrate the communication between CPU and main memory under Von Neumann architecture. It is a conceptual model to explain the transmission of address, control, and data . 
- In reality, modern PC hardware has evolved into multiple specialized point-to-point interconnects, which are more efficient than a single system bus.
![w:600](asset/image/ch03_cpu_bus_memory_0.png)

# Modern Intel System Architecture
![w:600](asset/image/ch03_modern_Intel_system_2.png)

# Interconnection of Modern Intel System Architecture
| Category | Interface | Connection |
|---|---|---|
| **Memory Interface** | DDR4 / 5 | CPU ↔ DRAM |
| **Internal High-Speed Interconnect** | PCIe | CPU↔GPU,SSD |
| **Direct Media Interface**| DMI | CPU↔Chipset |
| **Peripheral Interface** | PCIe | Chipset↔SSD,NIC |
| **Peripheral Interface** | USB | Chipset↔USB devices |
| **Display Interface** | HDMI / DisplayPort | GPU↔Monitor |


# Acer Aspire XC-1860 桌上型電腦 
> [ACER Aspire XC-1860](https://store.acer.com/zh-tw/xc-1860)

- OS: Windows 11 Home
- CPU: Intel Core Ultra 5 225 (U5-225)
  - 10 cores, base clock 3.30 GHz
  - 20MB L3 cache
- Main memory: 16G * 1 DDR5 SDRAM
- GPU: iGPU (integrated GPU) or Intel UHD
  - Built onto CPU chip
  - Share DDR5 SDRAM
- Chipset: Intel H810

# Acer Aspire XC-1860 桌上型電腦 (continued) 
- SSD: 1TB PCIe 4.0
- Network: Gigabit Ethernet, Wi-Fi 5/6
- I/O ports: PCIe x16 slot, USB 3.0 Type-A / Type-C, USB 2.0 Type-A, HDMI, DisplayPort

# Program Execution
<div class="grid">
    <img src="asset/image/ch03_machine_cycle_1.png">
    <img src="asset/image/ch03_machine_cycle_2.webp">
</div>

# Fetch-Decode-Execute Cycle
1. **Fetch**: The CPU fetches the instruction from memory at the address specified by the program counter (PC) and stores it in the instruction register (IR).
2. **Decode**: The control unit decodes the instruction in the IR to determine what operation to perform and what operands are needed.
3. **Execute**: The CPU performs the operation specified by the instruction, which may involve reading/writing data from/to memory or performing calculations in the ALU. After execution, the program counter is updated to point to the next instruction, and the cycle repeats.

# Vole: A Simplified Computer
- 16 general-purpose registers, numbering from 0x0 (0000) to 0xF (1111).
- 256 cells in main memory, each cell is assigned a address from 0 to 255, 0x00 - 0xFF, 00000000 - 11111111
- Each register and memory cell store one byte (8 bits) program or data
![w:600](asset/image/ch03_architecture_of_Vole.png)

# Machine Language of Vole
- Each instruction is 16-bit long, consisting of an 4-bit opcode and an 12-bit operand. The opcode specifies the operation to be performed, while the operand specifies the register or memory address involved in the operation.
![w:600](asset/image/ch03_machine_language_1.png)

# Decoding the Machine Language 35A7
![w:600](asset/image/ch03_machine_language_2.png)

# Adding Values Stored in Memory
| Encoded instruction | Translation |
|---------------------|-------------|
| 156C | Load register 5 with the bit pattern found in the memory cell at address 6C.|
| 166D | Load register 6 with the bit pattern found in the memory cell at address 6D.|
| 5056 | Add the contents of register 5 and 6 as though they were two's complement representation and leave the result in register 0.|
| 306E | Store the contents of register 0 in the memory cell at address 6E.|
| C000 | Halt the execution of the program.|

# An Example of Program Execution in Vole (1/3)
- A program is stored in main memory, starting at address 0xA0. The program consists of a series of instructions that the CPU will execute sequentially. 
- Each instruction is represented in machine language, which is a binary representation of the operation to be performed and the operands involved.
![w:500](asset/image/ch03_program_execution_1.png)

# An Example of Program Execution in Vole (2/3)
- Perform the fetch step: The CPU fetches the instruction from memory at address 0xA0. The instruction is loaded into the instruction register (IR) and program counter (PC) is incremented to A2.
<div class="grid">
    <img src="asset/image/ch03_program_execution_2.png">
    <img src="asset/image/ch03_program_execution_3.png">
</div>

# An Example of Program Execution in Vole (3/3)
- Perform the decode step: CPU decodes the instruction in the IR to determine what operation to perform and what operands are needed. In this case, the instruction is a load instruction that specifies that the contents of memory address 0x6C should be loaded into register 5.
- Perform the execute step: The CPU performs the operation specified by the instruction, which involves reading the contents of memory address 0x6C and loading it into register 5.

# Backup - Popular Memory Types
![w:1000](asset/image/ch03_popular_memory_technology.png)


# Q1: When a CPU executes an addition instruction, which of the following best describes the roles of the Control Unit (CU) and the Arithmetic Logic Unit (ALU)?

- (A) The CU performs addition, while the ALU decodes the instruction.
- (B) The CU decodes the instruction and generates control signals, while the ALU performs addition.
- (C) The CU and ALU each perform part of the addition operation.
- (D) The ALU decodes the instruction and directs the CU to perform addition.

# Q2: A device needs to store firmware that must retain its contents when the power is turned off. The firmware must also be electrically erasable and reprogrammable.

Which of the following memory technologies is most suitable?
- (A) PROM
- (B) EPROM
- (C) DRAM
- (D) EEPROM

# Q3: Suppose a computer uses 20-bit memory addresses, and each address corresponds to one byte. What is the maximum addressable memory capacity?
- (A) 1 MB
- (B) 512 KB
- (C) 2 MB
- (D) 4 MB

# Q4:The CPU wants to write the value 100 to memory address 2000. Which of the following correctly represents the information transmitted through the three buses?
Option|Address Bus|Data Bus|Control Bus
-----|-----|-----|-----
(A)|100|2000|WRITE
(B)|2000|100|READ
(C)|2000|100|WRITE
(D)|100|2000|READ

# Q5:A program repeatedly accesses the same data during execution. Which of the following best explains why cache memory can improve the program's performance?
- (A) Cache increases the CPU clock rate.
- (B) Cache increases the physical capacity of main memory.
- (C) Cache increases the number of bits in the address bus.
- (D) Cache reduces the number of accesses to main memory.
