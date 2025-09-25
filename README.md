# repo
Description

Problem:
Embedded FPGA systems using open-source cores like Microwatt can suffer from transient hardware faults causing CPU stalls or logic corruption. Without autonomous fault detection and recovery, these faults lead to system downtime and reliability issues.
Goal:
Create a self-healing embedded SoC that detects runtime faults in the Microwatt CPU and recovers autonomously by reconfiguring FPGA logic regions, minimizing downtime using fully open-source tools and platforms.

Solution

Run the Microwatt CPU core inside the Chipfoundry OpenFrame SoC on FPGA.
Instrument the design with memory-mapped heartbeat and status registers.
Develop a health daemon running on Microwatt that periodically updates the heartbeat and performs a simple memory test.
Implement a static Partial Reconfiguration (PR) controller in FPGA logic to monitor heartbeat and status registers.
On fault detection (e.g., heartbeat stalled or failed memory test), the PR controller initiates recovery by swapping to a prebuilt “golden” bitstream region or resets the faulty logic.
Use open-source tools (GHDL, Yosys, Verilator, nextpnr) to simulate, synthesize, and deploy the design.
Cross-compile the health daemon with a POWER GCC toolchain and debug via GDB.

Example 
Health Daemon C Code

// health.c - Simple health monitoring daemon for Microwatt
#include <stdint.h>
#include <unistd.h>
#include <stdbool.h>

// Memory-mapped registers (adjust addresses as per your design)
volatile uint32_t * const HEARTBEAT = (volatile uint32_t *)0x1F000000;
volatile uint32_t * const STATUS    = (volatile uint32_t *)0x1F000004;

// Simple delay helper (ms)
void delay_ms(int ms) {
    usleep(ms * 1000);
}

// Basic memory test routine - writes pattern and verifies it
bool memory_test() {
    volatile uint32_t *mem = (volatile uint32_t *)0x20000000; // test memory base
    for (int i = 0; i < 256; i++) {
        mem[i] = i ^ 0xA5A5A5A5;
    }
    for (int i = 0; i < 256; i++) {
        if (mem[i] != (uint32_t)(i ^ 0xA5A5A5A5)) {
            return false;
        }
    }
    return true;
}

int main() {
    uint32_t hb_counter = 0;
    while (1) {
        hb_counter++;
        *HEARTBEAT = hb_counter;

        if (!memory_test()) {
            *STATUS = 0xDEAD0001; // Indicate fault detected
        } else {
            *STATUS = 0x0; // OK
        }

        delay_ms(200); // 200 ms heartbeat period
    }
    return 0;
}

How to compile (example for POWER64 cross GCC):

export CROSS_COMPILE=powerpc64le-linux-gnu-
${CROSS_COMPILE}gcc -mcpu=powerpc64 -O2 -march=power -o health.elf health.c

This simple daemon will:

Increment a heartbeat register regularly.
Perform a basic memory test.
Set a status register flag if an error is detected.
The PR controller or static logic in FPGA can watch these registers and trigger a reconfiguration if faults arise.
