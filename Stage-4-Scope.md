## EVMs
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
- Basic: Script using pre-compiled binaries 
    - Linux only?
    - Add Mac/Windows support?
    - avoid installing any software on the local machine
    - assess if machine-specific optimizations can affect the measurements
    - store multiple versions/releases
- Advanced: Script for custom compilations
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
    - download program bytecodes for measurement
    - generate own program bytecodes 

## Tooling

- Hosted environment to run measurements
    - pay-per-run?
    - limit usage?
    - spin-up user VM?
    - quarterly report using latest releases
    - automatically generate report
- UI
- Gas Cost Schedule Generator
    - use measurements to generate a report
    - options for scaling the results to the common denominator, choose scaling factors
    - options for scaling the alternative gas cost schedule (i.e. fitting the existing schedule to minimize changes)
    - weighting EVMs: performance, popularity, custom
    - estimate the effects of the alternative gas cost (e.g. cost change in ERC20 transfer or swap)

## OPCODEs
New OPCODEs are to be added to the Gas Cost Estimator
- Storage
    - SLOAD
    - STORE
    - TLOAD
    - TSTORE
    - warm/cold storage
    - mock persistent storage?
    - cost of accessing historical accounts?
- Calls
    - CALL
    - CALLCODE (deprecated)
    - DELEGATECALL
    - STATICCALL
    - the impact of cold and warm contract, memory_expansion_cost + code_execution_cost + address_access_cost
    - deprecated opcodes? 
- Ext
    - EXTCODESIZE
    - EXTCODECOPY
    - EXTCODEHASH
- Create
    - CREATE
    - CREATE2
    - how to re-use EVM instance for CREATE2 (the same contract address to be created)
    - the impact of created contract complexity
- Execution Flow
    - STOP
    - RETURN
    - REVERT
- Other
    - MCOPY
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

## Optional
- report validator

## Extended Scope

### EIP-2537: Precompile for BLS12-381 curve operations
It has been suggested that the forthcoming EIP is added to Stage 4
- [EIP](https://eips.ethereum.org/EIPS/eip-2537#g1g2-msm)
- [Test data 1](https://eips.ethereum.org/assets/eip-2537/test-vectors), [Test data 2](https://raw.githubusercontent.com/ethereum/go-ethereum/refs/heads/master/core/vm/testdata/precompiles/blsG1MultiExp.json)
- [Request for gas cost change](https://ethereum-magicians.org/t/eip-2537-bls12-precompile-discussion-thread/4187/76)

