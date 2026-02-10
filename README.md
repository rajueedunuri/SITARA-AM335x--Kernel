| kernel | normal | rt |
|:---------:|:--------:|:-------:|
|4.4  | [![Build Status](http://gfnd.rcn-ee.org:8080/buildStatus/icon?job=beagleboard_kernel_builder/4.4)](http://gfnd.rcn-ee.org:8080/job/beagleboard_kernel_builder/job/4.4/)   | [![Build Status](http://gfnd.rcn-ee.org:8080/buildStatus/icon?job=beagleboard_kernel_builder/4.4-rt)](http://gfnd.rcn-ee.org:8080/job/beagleboard_kernel_builder/job/4.4-rt/)   |
|4.9  | [![Build Status](http://gfnd.rcn-ee.org:8080/buildStatus/icon?job=beagleboard_kernel_builder/4.9)](http://gfnd.rcn-ee.org:8080/job/beagleboard_kernel_builder/job/4.9/)   | [![Build Status](http://gfnd.rcn-ee.org:8080/buildStatus/icon?job=beagleboard_kernel_builder/4.9-rt)](http://gfnd.rcn-ee.org:8080/job/beagleboard_kernel_builder/job/4.9-rt/)   |
|4.14 | [![Build Status](http://gfnd.rcn-ee.org:8080/buildStatus/icon?job=beagleboard_kernel_builder/4.14)](http://gfnd.rcn-ee.org:8080/job/beagleboard_kernel_builder/job/4.14/) | [![Build Status](http://gfnd.rcn-ee.org:8080/buildStatus/icon?job=beagleboard_kernel_builder/4.14-rt)](http://gfnd.rcn-ee.org:8080/job/beagleboard_kernel_builder/job/4.14-rt/) |
|4.19 | [![Build Status](http://gfnd.rcn-ee.org:8080/buildStatus/icon?job=beagleboard_kernel_builder/4.19)](http://gfnd.rcn-ee.org:8080/job/beagleboard_kernel_builder/job/4.19/) | [![Build Status](http://gfnd.rcn-ee.org:8080/buildStatus/icon?job=beagleboard_kernel_builder/4.19-rt)](http://gfnd.rcn-ee.org:8080/job/beagleboard_kernel_builder/job/4.19-rt/) |
|5.4  | [![Build Status](http://gfnd.rcn-ee.org:8080/buildStatus/icon?job=beagleboard_kernel_builder/5.4)](http://gfnd.rcn-ee.org:8080/job/beagleboard_kernel_builder/job/5.4/)   | [![Build Status](http://gfnd.rcn-ee.org:8080/buildStatus/icon?job=beagleboard_kernel_builder/5.4-rt)](http://gfnd.rcn-ee.org:8080/job/beagleboard_kernel_builder/job/5.4-rt/)   |

# Linux Kernel for TI Sitara AM335x (BeagleBone Black)

This repository contains the Linux kernel source code for the
TI Sitara AM335x processor family, primarily targeting the
BeagleBone Black platform.

The kernel is maintained as part of a custom Embedded Linux
Board Support Package (BSP) and works together with U-Boot
and the root filesystem to provide a complete bootable system.

## Repository Purpose

This kernel is used to:
- Manage CPU, memory, and process scheduling
- Provide hardware abstraction for AM335x peripherals
- Support device drivers for on-board and external hardware
- Enable stable and reliable Embedded Linux operation

## Scope of Customization

The kernel in this repository is customized mainly for
board-level requirements and hardware enablement. Typical
changes include:
- Device Tree modifications for peripherals
- Enabling or tuning kernel configuration options
- Adding or modifying device drivers when required
- Debugging and stability improvements during board bring-up

Most board-specific customization is handled through
Device Tree to keep the kernel core clean and maintainable.

## Development Workflow

The general development flow followed for kernel changes is:
1. Identify hardware or feature requirement
2. Implement changes in Device Tree, drivers, or configuration
3. Build kernel and device tree binaries
4. Deploy to target hardware
5. Test and validate functionality
6. Commit and push changes to the repository

## Build Example

```bash
make bb.org_defconfig
make zImage dtbs
