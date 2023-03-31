# Previous Implementations

# Nethermind
Technology: .NET, C#

Source: https://github.com/NethermindEth/nethermind

Lead: Jacek Glen

Benchmark implementation: https://github.com/imapp-pl/nethermind/tree/precompile_benchmarks (based on https://github.com/imapp-pl/nethermind/tree/imapp_benchmark)
```
cd src/Nethermind/Nethermind.Benchmark.Runner
dotnet run -c Release -- -m precompilesBytecode
```

# Erigon
Technology: Go

Source: https://github.com/NethermindEth/nethermind

Lead: 

Benchmark implementation: https://github.com/imapp-pl/go-ethereum/tree/eip-4844
```
cd core/vm/runtime
go test -bench=BenchmarkBytecodePrecompile -count=10 > bench.txt
benchstat bench.txt
```
Based on github.com/imapp-pl/gas-cost-estimator/src/instrumentation_measurement/geth


# Besu
Technology: Java

Source: https://github.com/hyperledger/besu

Lead: Lukasz Glen

Benchmark implementation: https://github.com/imapp-pl/besu/tree/KZGpointEvalPrecompile
```
./gradlew installDist
cd ethereum/evmtool/src/test/benchmarks
bash bench-precompiles.sh
```


# Reth
Technology: Rust

Source: https://github.com/paradigmxyz/reth

Lead: 

Benchmark implementation: 

# EthreumJS
Technology: JavaScript

Source: https://github.com/ethereumjs/ethereumjs-monorepo/tree/master/packages/client

Lead: Marcin Stachura

Benchmark implementation: 
