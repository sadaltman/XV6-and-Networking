# Operating Systems Mini Project 2

[

This repository contains three operating systems projects implementing core OS concepts including memory management, network packet analysis, and synchronization primitives.

## Project Structure

```
.
├── A/          # xv6 Operating System (Memory Management)
├── B/          # C-Shark Packet Sniffer
├── C/          # Bakery Synchronization Problem
└── history/    # Development logs and debugging history
```

---

## Part A: xv6 Operating System with Memory Management

A modified version of the xv6 teaching operating system (RISC-V) with enhanced memory management features including lazy allocation, copy-on-write, and swapping.

### Features
- **Lazy Memory Allocation**: Pages allocated on-demand during first access
- **Copy-on-Write Fork**: Efficient process forking with shared memory pages
- **Page Swapping**: Virtual memory support with swap space management
- **Memory Statistics**: System call to query memory usage statistics

### Prerequisites
- RISC-V "newlib" toolchain (`riscv64-unknown-elf-*` or `riscv64-linux-gnu-*`)
- QEMU compiled for `riscv64-softmmu`

### Building and Running
```bash
cd A
make qemu
```

### Testing
```bash
# Run all tests
make qemu
# In xv6 shell:
$ usertests

# Test specific features
$ memstattest    # Memory statistics
$ testlazy       # Lazy allocation
$ swptest        # Swap functionality
```

### Implementation Files
- `kernel/vm.c` - Virtual memory management
- `kernel/proc.c` - Process management with COW fork
- `kernel/trap.c` - Page fault handling
- `kernel/memstat.c/h` - Memory statistics system call

---

## Part B: C-Shark Packet Sniffer

A terminal-based network packet sniffer built with libpcap that captures and decodes network traffic in real-time.

### Features
- **Multi-Interface Support**: Auto-detect and select network interfaces
- **Protocol Decoding**:
  - Layer 2: Ethernet (MAC addresses, VLAN tags)
  - Layer 3: IPv4, IPv6, ARP
  - Layer 4: TCP, UDP
  - Layer 7: HTTP, HTTPS, DNS identification with payload hex dump
- **Filtering**: BPF-based filters for HTTP, HTTPS, DNS, ARP, TCP, UDP
- **Session Replay**: Store and inspect up to 10,000 packets from last session

### Prerequisites
```bash
# Debian/Ubuntu
sudo apt-get install libpcap-dev

# Fedora/RHEL
sudo dnf install libpcap-devel

# macOS
brew install libpcap
```

### Building and Running
```bash
cd B
make
sudo ./cshark
```

### Usage
1. Select network interface from the list
2. Choose from main menu:
   - **Start Sniffing (All Packets)**: Capture all traffic
   - **Start Sniffing (With Filters)**: Apply BPF filter
   - **Inspect Last Session**: Replay previous capture
   - **Exit**: Quit application
3. Press `Ctrl+C` to stop capture and return to menu
4. Press `Ctrl+D` to exit application

### Example Output
```
[Packet #1] 142 bytes captured
L2 [Ethernet] src=aa:bb:cc:dd:ee:ff dst=11:22:33:44:55:66 type=IPv4
L3 [IPv4] src=192.168.1.100 dst=8.8.8.8 proto=UDP ttl=64
L4 [UDP] sport=53241 dport=53 len=60
L7 [DNS] Payload (first 64 bytes):
```

---

## Part C: Bakery Synchronization (Fighting for Resources)

A multi-threaded simulation implementing the bakery synchronization algorithm for a coffee shop scenario with concurrent customer and chef threads.

### Problem Description
Simulates a coffee shop where:
- Multiple customers arrive at different times
- 3 chefs serve customers (bake and accept payments)
- Limited seating: 4 sofa seats (VIP), 25 total capacity
- Synchronization ensures thread-safe access to shared resources

### Synchronization Mechanisms
- **Bakery Algorithm**: Fair ordering for customer service
- **Mutex Locks**: Protect critical sections
- **Condition Variables**: Coordinate chef and customer actions

### Building and Running
```bash
cd C
make
./bakery < input.txt
```

### Input Format
```
<time_stamp> Customer <id>
<time_stamp> Customer <id>
...
<EOF>
```

Example:
```
21 Customer 1245
22 Customer 2356
23 Customer 3157
<EOF>
```

### Testing
```bash
# Use provided test cases
./testcase.sh
```

### Timing Model
- Time advances in integer ticks
- Chef actions (baking): 2 ticks
- Customer actions: 1 tick
- Payment processing: serialized at single register

---

## Development Notes

### Repository Information
- **Branch**: `riscv`
- **Organization**: CS3-OSN-Monsoon-2025
- **Repository**: mini-project-2-sadaltman

### Debugging History
The `history/` directory contains detailed debugging logs documenting:
- Memory management issues and resolutions
- Page fault handling improvements
- Swap algorithm debugging
- Build configuration fixes

### Testing
Each project includes comprehensive test suites:
- **A**: `usertests`, `memstattest`, `testlazy`, `swptest`, `dptest`, `pdtest`
- **B**: Manual testing with live network traffic, comparison with Wireshark
- **C**: `testcase.sh` with multiple concurrent customer scenarios

---

## Common Issues and Troubleshooting

### Part A (xv6)
- **Build fails**: Ensure RISC-V toolchain is installed and in PATH
- **QEMU won't start**: Install `qemu-system-riscv64`
- **Tests fail**: Check for proper initialization of swap structures

### Part B (C-Shark)
- **No packets captured**: 
  - Try different network interface (e.g., `wlan0` instead of `eth0`)
  - Ensure running with `sudo`
  - Check if interface is active: `ip link show`
- **Build errors**: Install libpcap development headers

### Part C (Bakery)
- **Deadlock**: Verify input format and EOF marker
- **Incorrect timing**: Check system time resolution
- **Race conditions**: Run with thread sanitizer: `gcc -fsanitize=thread`

---

## License

- **Part A**: xv6 is licensed under MIT License (see `A/LICENSE`)
- **Parts B & C**: Academic project - refer to course policies

## Acknowledgments

- xv6 developed by MIT CSAIL for 6.1810 course
- Original xv6 authors: Russ Cox, Frans Kaashoek, Robert Morris, and contributors
- libpcap library for packet capture functionality
