# Attestation to contribution 0006

**Ceremony:** Perpetual Powers of Tau for BLS12-381 (2^28)

**Contribution number:** 0006

**Name:** mandrigin

**Date:** 14 December 2026

**Location:** Zurich, Switzerland

**Device:** Apple Mac Studio, Apple M1 Max (10 cores), 64 GB, macOS 26.7.3 (arm64)

**Software:** ptau-native v0.1.0, commit f3c062e6d6c1843932e9e91f83831daef23b2420, built with Rust 1.98.1, CPU only (no `--gpu`), run with `--allow-swap` (macOS)

**Entropy sources:** 64 random bytes from the operating system CSPRNG (`/dev/urandom`), hashed with SHA-512 together with machine state (timestamp, `sysctl` dump, process list, `ioreg` dump) and given to the program at its prompt. The program mixes this text with randomness drawn independently from the operating system. The text was sent to the interactive prompt inside a `tmux` session; it was never passed on a command line and is not in any log.

**Time taken:** 8 h 2 m 35 s

**Side channel defences:** Contribution ran on my own machine, not rented or shared. The random text above and the secret derived from it existed only in the memory of the process while it ran. The run took place inside a `tmux` session; `ulimit -l` is not available on macOS, so the program ran with `--allow-swap`, and secrets could have been written to swap, which macOS compresses and stores encrypted on the system volume. After the command finished, the terminal scrollback was cleared and the machine will be restarted the same day, so that no trace of the secret remains in memory. The secret was never displayed, logged, or written to disk by the program.

## Input file

**Name:** `pot28_bls12381_0005.ptau`

**BLAKE2b-512 of the file:**
```
fb4e3bb49bfe0aa507377d1695792718172446e9507dd5ea7b7db5ec3119a893d5248a9a7194dc59b88701da442025fa9bc1327807a84d30a282e3a9d7fbb95b
```

## Contribution

**Contribution Response Hash:**
```
9bbd62ab 119e56ba 933692e9 edf67df7
e4aaf998 1b57834a c1db5b3e 5663d2ca
f8066498 473f399f 26c60751 29c3b543
0ea64fd4 d09fa9bf 47755759 5f3c6065
```

**Next Challenge Hash:**
```
338b2cb0 abd27e18 0294ad5b 2d2f7233
2be2f76c f10f9ca1 ab5ca5c9 2d1be239
27b98af7 525b8ead 5e3b66c5 f6954060
475e1750 d16e286e 3d5a12e7 d4938d0f
```

## Output file

**Name:** `pot28_bls12381_0006.ptau`

**BLAKE2b-512 of the file:**
```
ef0f5d41d4cbf7cd9c4949e263de685b82e499442ee1088a20bee85be49513c61d84276b5af112b0e470d43f18874657e6cf4b1314a5b92db8d01254f3b9eb14
```
