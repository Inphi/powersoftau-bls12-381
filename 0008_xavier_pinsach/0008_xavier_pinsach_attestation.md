# Attestation to contribution 0008

**Ceremony:** Perpetual Powers of Tau for BLS12-381 (2^28)

**Contribution number:** 0008

**Name:** Xavier Pinsach

**Date:** 2026-12-15

**Location:** Girona

**Device:** NVIDIA GeForce RTX 5090

**Software:** ptau-native v0.1.0 (commit f3c062e), run with `--gpu`. The local build had one change, in build.rs only, to find nvcc under /usr/local/cuda; it does not change the program.

**Entropy sources:** 64 bytes from the Linux kernel CSPRNG (`getrandom`), as read by ptau-native, mixed with a random text typed by hand at the prompt. The text was not stored anywhere.

**Time taken:** 10 min 7 s (`real 10m7.295s`, from `time`)

**Side channel defences:** ptau-native erases every secret from host and GPU memory as soon as it has been used, locks its memory so that nothing is written to swap (run with no limit on locked memory), and disables core dumps and debugger access. The random text was typed at the prompt, not passed as an option, so it is not in the shell history or the process list. Nobody else was using the machine or the GPU during the contribution. The terminal was cleared afterwards and the session was closed and restarted.

## Input file

**Name:** `pot28_bls12381_0007.ptau`

**BLAKE2b-512 of the file:**
```
cfc31c26bd0c76f57ef0c5e18cc54ed9b8d650a8228fab50dabeb4852081b3b8e8d627d45ea1ae71c7d3054547422c27352b85352b075372bb009907482baffa
```

## Contribution

**Contribution Response Hash:**
```
e9df2c4f 1cc10884 99a351a0 159222cf
487b5775 c869b0ee 48df6e9e 9fb9420c
6ba0aa37 ea099c22 433ad064 5c4d72c2
c006a59e b368976a 44cd54b6 9c8be2b9
```

**Next Challenge Hash:**
```
14eea6be c0556f02 75539b88 50d2fe5a
59f84f0a 9e7a984c eb22de15 b94e35a0
a617c6c6 1cf06a4a 6ff41647 5aa0d93e
485e8dfd 5714f6db b1d22fe6 956fe84f
```

## Output file

**Name:** `pot28_bls12381_0008.ptau`

**BLAKE2b-512 of the file:**
```
72079d31f3a1b46a5f3f242d8a8886929fe84a5262e691c7e0a620b640599fce8a89d77e76208c2df80b8cf617daa965c961bc4a43c45b93ca6873a3f1f93245
```
