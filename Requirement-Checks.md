# Windows 11 Requirements Check Tool

This page lists some details on the various requirement checks the tool performs to see if your PC supports Windows 11.

All checks are conform the specifications from Microsoft as outlined in [this document](https://download.microsoft.com/download/7/8/8/788bf5ab-0751-4928-a22c-dffdc23c27f2/Minimum%20Hardware%20Requirements%20for%20Windows%2011.pdf).


## Processor Check
Win11RCT checks if your processor has at least 2 cores and runs at 1 GHz or higher. In addition, this item also checks if your processor supports the following features and instructions:

* **PAE (Physical Address Extension)** is a processor feature that enables x86 and x86-64 processors to access more than 4 GB of physical memory on capable versions of Windows.
* **NX (No-eXecute)** is a processor feature that allows memory pages to be marked as non-executable. The feature enables the processor to help protect against malicious code exploits and is an integral part of hardware-enforced Data Execution Prevention (DEP). If not supported, check your BIOS whether "Data Execution Prevention," "XD," "Execute Disable," or "NX" is disabled. DEP is a Windows feature since 2004 (Windows XP SP2).
* **SSE4.1 (Streaming SIMD Extensions 4.1)** are additional instructions that can increase performance when the same operations are performed on multiple data objects. It is available in processors since 2007.
* **CMPXCHG16B** is an instruction part of the x86-64-v2 microarchitecture, that performs an atomic compare-and-exchange on 16-byte values. This is useful for parallel algorithms. It is supported on all modern x86-64 processors and is a hardware requirement since Windows 8.1.
* **LAHF (Load AH from Flags)** and **SAHF (Store AH into Flags)** are load and store instructions, respectively, for certain status flags. These processor instructions are used for virtualization and floating-point condition handling and were introduced in 2005.
* **PrefetchW** is the assignment of data into the cache for quicker retrieval. This processor instruction is part of every modern processor since 2005.

## Virtualization-Based Security (VBS) Check
Win11RCT doesn't use a fixed list of Windows 11 supported processors but queries your processor whether it has support for Intel MBEC, AMD GMET or ARM TTS2UXN. Microsoft has stated that the Intel 8th Gen or AMD Zen 2 are supported by Windows 11. This because these CPUs have the Intel MBEC and AMD GMET features. These features provide hardware acceleration for Hypervisor-based Security (VBS) and specifically Hypervisor-Enforced Code Integrity (HVCI). HVCI protects Windows from compromise by bad drivers and malicious system files. 

Some Intel 7th generation processors do support Intel MBEC. But is unclear why Microsoft states the Intel 8th generation is the minimum requirements to run Windows 11.

Note that Windows 10 also provides HVCI for older processors but this comes at a performance cost on processors that do not have Intel MBEC or AMD GMET.