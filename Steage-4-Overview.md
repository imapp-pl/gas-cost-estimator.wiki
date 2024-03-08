# What is the project?
This project is a continuation of the EVM Gas Cost Estimator, Stage 3 project.

In this phase, we aim to develop automation and tooling, including more OPCODEs and precompiles into the standardized reporting.
The automation includes all the tooling required to run the measurements and analysis for all the EVM implementations on the individual machine: scripts, setup files, input files, docker images, chart generator, gas cost schedule generator and UI/UX. This can be easily extended to accommodate new EVM clients, not part of the original project.

The previous stages omitted some of the OPCODEs. In this stage we will assess the feasibility of measuring the following: SHA3, BALANCE, EXTCODESIZE, EXTCODECOPY, EXTCODEHASH, BLOCKHASH, BASEFEE, SLOAD, STORE, PUSH0, LOG0, LOG1, LOG2, LOG3, LOG4, CALL, CALLCODE, DELEGATECALL, STATICCALL, CREATE, CREATE2, TLOAD, TSTORE. Where possible, we will generate the same report as in Stage 3.

The same approach will be used to benchmark precompiles and provide gas cost recommendations.


# What problem(s) are being solved within the scope of the grant?
The adequacy of the gas cost schedule is an important issue in decentralized systems as it influences both the security and fairness of the ecosystem. Our tooling can be extended to other EVM clients to support client diversification. All the scripts, reports and recommendations can be generated independently by EVM client implementation teams.
 
The research done in the scope of this grant will provide specifications about most EVMs implementations. It will obtain data that can be used in the succeeding phase of the project to create automated tooling and standardized benchmarks.
 
Having such benchmarks will allow EVM developers to detect and investigate deviations from the conventional gas cost schedule at both early stages and post-release. They will also help to adjust gas cost schedules, determine valid costs for new opcodes and find other cost dependencies. The ecosystem will benefit from increased security and will prevent improper smart contract optimizations. 

# Why is your project important?
At the Devconnect conference in Istanbul, we presented our current findings during the EVM Summit. The full presentation is available [here](https://app.streameth.org/devconnect/evm_summit/session/evm_opcodes_gas_cost_estimator)

We have received a very warm welcome, which proves that there is an appetite in the community for this kind of research. From the discussions during and after the conference we have identified four target groups that benefit from our project:
* General Ethereum community: can accurately assess gas cost in various environments and propose new gas cost schedule, benefits including safer, more balanced network, fairness to diverse clients, decentralization
* EVM client teams: can identify bottlenecks and anomalies
* Node operators: can optimize infrastructure to lower operating costs
* Independent developers: can analyze various aspects of contract executions

