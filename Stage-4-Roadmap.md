## Pre Devcon

- ~~**EvmOne**: Enable benchmarks, similar to other clients. (Jacek)~~
- **Geth**: Investigate division in the result. Compare to Erigon, which was done in a similar way.
- ~~**Nethermind**: Investigate missing opcodes: MCOPY (check benchmark results for any other missing) (Jacek)~~
- **EthereumJs**: Investigate missing opcodes: CREATE, CREATE2 (check benchmark results for any other missing) (PG)
- ~~**Besu**: Enable benchmarks, similar to other clients. Enhance `evmtool`. (ŁG)~~
- ~~**Release**: Create a 0.1 release with binaries compiled for all clients and platforms: Linux x64, Linux Arm64, MacOS x64, MacOS Arm64, and Windows x64. For EthereumJs, use the bundled JS file. (Jacek)~~
- ~~**STOP opcode**: Use binary measurement, with and without STOP, if results are not conclusive, describe problems and ignore (PG)~~
- **RETURN/REVERT opcodes**: Investigate benchmark results, and make sure they make sense (PG)
- ~~**TLOAD/TSTORE opcodes**: Create bytecodes for benchmarking these opcodes (ŁG)~~
- **Measure Arguments**: For all new opcodes create program bytecodes to measure arguments in a similar way to the previous stages. If short on time, skip opcodes with constant cost. (PG)
- ~~**Precompiles**: Generate program bytecodes to measure precompiles (Jacek)~~
- **Report (marginal)**: Regenerate marginal report with all opcodes and clients (ŁG)
- **Report (arguments)**: Create arguments report for opcodes where it makes sense
- **Report (precompiles)**: Create a precompiles report. We might compare the results to some basic opcodes to verify the cost. Also can compare to `SHA3` opcode result. (ŁG)
- **Report (final)**: Write a final report, similar to stage III.
- **Gas Cost Schedule**: Create a proposal for Gas Cost Schedule changes
- **BALANCE Opcode**: Add program bytecode, measure warm addresses only (PG)
- **CALLDATACOPY Opcode**: Add calldata to benchmark or create a contract with the opcode

## Post Devcon
- **Dockerize Report Generator**: That should take as an input benchmark results and output report html file.
- **Hosted UI for Report Generator**: Simple UI where you can upload your result and generate a final report and Gas Cost Schedule. Minimal parameters allowed like: opcodes weight, client weight, and opcode exclusion for calculations
- **SLOAD/STORE opcodes**: generate benchmarks for storage opcodes
