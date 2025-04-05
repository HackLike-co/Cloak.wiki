# Cloak
Cloak is a framework for generating Secure and Polymorphic Payloads.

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
    - [ ] Remote Thread
    - [X] Local Thread Hijack (CreateThread)
    - [X] Local Thread Hijack (EnumThread)
    - [ ] Remote Thread Hijack
    - [X] APC
    - [ ] EarlyBird APC
    - [ ] EarlyCascade

## Evasion
- [X] Payload Encryption/Encoding
- [ ] AMSI Patching
- [ ] ETW Patching
- [ ] DLL Unhooking
- [ ] IAT Camouflage
- [X] API Hashing (Compile Time)
- [ ] Anti-Debug
    - [ ] Debugger Detection
    - [ ] Self-Delete
- [ ] Anti-VM
    - [ ] VM Detection
    - [X] Execution Delay
    - [ ] API Hammering
- [ ] File Bloating
- [ ] Entropy Reduction
- [X] Custom Binary Metadata
- [X] Custom Binary Icon
- [ ] Modify Creation Date/Time

## Guardrails
- [X] Hostname
- [ ] Domain Joined
- [ ] Domain Name
- [ ] Subnet

# References
This project was inspired by the amazing EvadeX from [PhantomSec](https://phantomsec.tools) and OST from [Outflank](https://www.outflank.nl/products/outflank-security-tooling/). If you and your team has the funds, I highly recommend them. This is just a shitty knock off because it seemed like a fun project.

- [tiny-AES-c](https://github.com/kokke/tiny-AES-c)

If you want to learn more, I recommend [ired.team](https://ired.team) and/or [Maldev Academy](https://maldevacademy.com)