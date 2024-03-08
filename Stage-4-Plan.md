## Scope
EVMs:
- EvmOne
- Geth
- Nethermind
- EthereumJs
- Erigon/Silkworm
- Besu
- Rust EVM

## Automation
The goal is to enable anyone to run the measurements and reproduce the report on any machine. Additionally, we want to make it easy to add new EVMs.

- Docker: a set of images (or a single image?) that reproduce the measurements
    - use docker-compose
    - separate image for the report creation
    - document drawbacks of using virtual env
    - good starting point
- Script using pre-compiled binaries 
    - Linux only?
    - Add Mac/Windows support?
    - avoid installing any software on the local machine
    - assess if machine-specific optimizations can affect the measurements
    - store multiple versions/releases
- Script for custom compilations
    - check if tools/frameworks exist before installing anything
    - warn of the very intrusive nature of this 
    - clone and compile EVMs
    - allow to select release/tag/branch
- Execution options
    - Full run (might take days)
    - Short run (might return unstable results)
    - OPCODE selection
    - Precompile selection
    - EVM selection

## Tooling

- Hosted environment to run measurements
    - pay-per-run?
    - limit usage?
    - automatically generate report
    - UI
- Gas Cost Schedule Generator
    - use measurements to generate a report
    - options for scaling the results to the common denominator, choose scaling factors
    - options for scaling the alternative gas cost schedule (i.e. fitting the existing schedule to minimize changes)
    - weighting EFMs: performance, popularity, custom
    - estimate the effects of the alternative gas cost (e.g. cost change in ERC20 transfer or swap)

## OPCODEs
New OPCODEs are to be added to the Gas Cost Estimator
- Storage
    - SLOAD
    - STORE
    - TLOAD
    - TSTORE
- Calls
    - CALL
    - CALLCODE
    - DELEGATECALL
    - STATICCALL
- Ext
    - EXTCODESIZE
    - EXTCODECOPY
    - EXTCODEHASH
- Create
    - CREATE
    - CREATE2
- Other
    - SHA3
    - BALANCE
    - BLOCKHASH
    - BASEFEE
    - PUSH0
    - LOG0
    - LOG1
    - LOG2
    - LOG3
    - LOG4

## Precompiles
- All precompiles?
- execution through EVM, not direct measurement
