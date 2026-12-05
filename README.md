### Reilly Gomez

I build systems whose results a stranger can re-run and check: bit-exact language-model inference across CPU vendors, model evaluations that show where a model is wrong without saying so, a self-hosting compiler that reproduces itself byte for byte, and physics solvers held to published measurements.

**Lead work**

- [railz](https://github.com/Ledatic-Empire/railz): a language-model archive that opens only on bit-exact inference. Written on an Apple M4, opened to the same SHA-256 on Intel Xeon and AMD EPYC runners by two implementations that share no code. Raise one logit by one unit in the last place and it refuses to open.
- [granite-docling teardown](https://github.com/Ledatic-Empire/granite-docling-teardown): an evaluation of a 2B document model on 78 human-checked scans. Its errors are fluent ("hoarding" became "boarding"), and two checks are measured against them: a second reader caught 212 of 268 misreads on fresh printed pages, the model's own token probabilities 186 of 268.
- [Rail](https://github.com/Ledatic-Empire/rail): a self-hosting systems language. No C in the runtime, TLS 1.3 and Ed25519 in pure Rail, 323 of 323 tests, and every CI run rebuilds the compiler from source and compares the bytes.
- [mpd-attachment](https://github.com/Ledatic-Empire/mpd-attachment): a plasma thruster solver held to published measurements. It reproduces the measured cathode-tip pressure within 4.4% without being fitted to it, and the misses are listed next to the hits.
- [rail-plasma](https://github.com/Ledatic-Empire/rail-plasma): an MHD solver whose every published frame anyone can replay to the same bits from one integer.
- [ledatic-arm](https://github.com/Ledatic-Empire/ledatic-arm): a robotic arm driven from a web browser, with a simulator, measured safety limits, an e-stop and a signed record of every move.

**Tools**

- [sluice](https://github.com/zemo-g/sluice): priority-queue LLM router for Apple Silicon. Serializes local inference so two models cannot crash the GPU.
- [nanoversight](https://github.com/zemo-g/nanoversight): an LLM monitoring loop in one file with no dependencies.

**Works with:** MLX and Apple Silicon, Python, ARM64 and x86-64 assembly, Metal, WASM, launchd and Linux fleets.

Open to remote work in AI evaluation, applied AI and on-device inference. [ledatic.org](https://ledatic.org)
