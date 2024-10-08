## Pre Devcon

- *EvmOne*: Enable benchmarks, similar to other clients.
- Geth: Investigate division in result. Compare to Erigon, which was done in a similar way.
- Nethermind: Investigate missing opcodes: MCOPY
- EthereumJs: Investigate missing opcodes: CREATE2
- Besu: Enable benchmarks, similar to other clients. Enhance `evmtool`.
- Release: Create 0.1 release with binaries compiled for all clients and the following platforms: Linux x64, Linux Arm64, MacOS x64, MacOS Arm64, Windows x64. For EthereumJs use bundled js file.
- STOP opcode: Use binary measurement, with and without STOP, if results not conclusive, describe problems and ignore
- RETURN/REVERT opcodes: Investigate benchmar results, make sure they make sense
- TLOAD/TSTORE opcodes: Create bytecodes for benchmarking these opcodes
- Precompiles: Generate program bytecodes to measure precompiles
- Report (marginal): Regenerate marginal report with all opcodes and clients
- Report (arguments): Create arguments report for opcodes where it makes sense
- Report (precompiles): Create precompiles report, might compare to some basic opcodes to verify cost
- Report (final): Generate final report
- Gas Cost Schedule: Create a proposal for Gas Cost Schedule changes

## Post Devcon
- Dockerize Report Generator: That should take as an input benchmark results and output report html file.
- Hosted UI for Report Generator: Simple UI where you can upload your result and generate final report and Gas Cost Schedule. Minimal parameters allowed like: opcodes wheight, client weight, opcode exclusion for calculations
- SLOAD/STORE opcodes: generate benchmarks for storage opcodes
