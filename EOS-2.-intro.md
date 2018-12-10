## eos what to lean
- node 운영하기
- wallet, key 관리하기
- account 생성하기
- contract 쓰기
- 컴파일과 ABI
- deploy contract

## c, c++
- EOSIO 기반 블록 체인은 WebAssembly (WASM)를 사용하여 사용자 생성 응용 프로그램과 코드를 실행
- 현재 WASM으로 컴파일되는 응용 프로그램을 빌드하는 데있어 가장 성숙한 툴체인은 C / C ++ 컴파일러와 함께 clang / llvm입니다.
- 최상의 호환성을 위해 EOSIO C ++ 툴 체인을 사용하는 것이 좋습니다.

## 권장 환경
- 우분투 16.04 (우분투 16.10 권장)
- 우분투 18.04
- MacOS Darwin 10.12 이상 (MacOS 10.13.x 권장)
- ** Windows에서 개발하는 경우 불행히도 현재로서는 Powershell 포트 및 지침을 제공하지 않습니다. 앞으로는 powershell 명령을 추가 할 것입니다. 그 동안 우분투에서 VM을 사용하고 이 VM 내부에 개발 환경을 설정하는 것이 가장 좋습니다.

## About the Stack
- understand each of the components and how they interact with one another.
- `nodeos` (node + eos = nodeos) : the core EOSIO node daemon that can be configured with plugins to run a node. Example uses are block production, dedicated API endpoints, and local development.
- `cleos` (cli + eos = cleos) : command line interface to interact with the blockchain and to manage wallets
- `keosd` (key + eos = keosd) : component that securely stores EOSIO keys in wallets.
- `eosio-cpp` : Part of eosio.cdt, it compiles C++ code to WASM and can generate ABIs

## start my node and setup
- 현재 다른 pc에 설치된 노드에 붙어서 테스트 하는 중.

#### start keosd
- `keosd &`
- 실행결과.. 
- Failed to initialize..
- Press enter to exit









