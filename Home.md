# Cloak
Generate Secure, Polymorphic, Evasive Payloads

# Installation
[Installation](https://github.com/HackLike-co/Cloak/wiki/Installation)

# Features
All of the following will be implemented by v1.0
## Input Formats
- [X] Shellcode
- [ ] PE
- [ ] DLL

## Output Formats
- [X] EXE
- [X] DLL

## Execution Options
- [X] Fibers
- [X] CreateThreadPoolWait
- [X] Injection
    - [X] Local Thread
    - [ ] Remote Thread*
    - [X] Local Thread Hijack (CreateThread)
    - [X] Local Thread Hijack (EnumThread)
    - [ ] Remote Thread Hijack*
    - [X] APC
    - [ ] EarlyBird APC*
    - [ ] EarlyCascade

## Evasion
- [ ] Direct Syscalls*
- [ ] Indirect Syscalls*
- [ ] Callstack Spoofing
- [ ] Chunking
- [X] Payload Encryption/Encoding
    - [X] AES
    - [X] RC4
- [ ] AMSI Patching* (HWBP)
- [ ] ETW Patching* (HWBP)
- [ ] DLL Unhooking*
- [ ] IAT Camouflage*
- [X] API Hashing (Compile Time)
- [ ] String Hashing*
- [ ] Anti-Debug*
    - [X] Debugger Detection (Kinda)
    - [ ] Self-Delete
- [ ] Anti-VM
    - [X] VM Detection
        - [X] TPM Check
        - [X] CPU Count
        - [ ] RAM
        - [X] Resolution
    - [X] Execution Delay
        - [ ] API Hammering
        - [X] WaitForSingleObject
- [ ] File Bloating*
- [ ] Entropy Reduction*
- [X] Custom Binary Metadata
- [X] Custom Binary Icon
- [ ] Modify Creation Date/Time

## Guardrails
- [X] Hostname
- [X] Domain Joined*
- [ ] Domain Name*
- [ ] Subnet*

> *v1.0 Goals


# References
This project was inspired by the amazing EvadeX from [PhantomSec](https://phantomsec.tools) and OST from [Outflank](https://www.outflank.nl/products/outflank-security-tooling/). If you and your team has the funds, I highly recommend them. This is just a shitty knock off because it seemed like a fun project.

- [tiny-AES-c](https://github.com/kokke/tiny-AES-c)
- [VX-API](https://github.com/vxunderground/VX-API)

If you want to learn more, I recommend [ired.team](https://ired.team) and/or [Maldev Academy](https://maldevacademy.com)