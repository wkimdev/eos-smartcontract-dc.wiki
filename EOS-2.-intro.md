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
- shell : `keosd &`
- 실행결과.. 
- Failed to initialize..
- Press enter to exit

#### Start nodeos
- shell : 

```
nodeos -e -p eosio \
--plugin eosio::producer_plugin \
--plugin eosio::chain_api_plugin \
--plugin eosio::http_plugin \
-d CONTRACTS_DIR/eosio/data \
--config-dir CONTRACTS_DIR/eosio/config \
--access-control-allow-origin=* \
--contracts-console \
--http-validate-host=false \
—filter-on=‘*’ >> nodeos.log 2>&1 &
```

- 이 설정은 다음을 수행합니다.
- 1. 개발 디렉토리의 eosio 디렉토리에서 블록 체인 데이터 및 구성을위한 작업 디렉토리 사용. 여기서 우리는 각각 eosio / data와 eosio / config를 사용합니다.
- 2. Nodeos를 실행하십시오. 이 명령은 모든 기본 플러그인을로드하고, 서버 주소를 설정하고, CORS를 활성화하고, 일부 계약 디버깅 및 로깅을 추가합니다.
- 3. 제한없이 CORS 사용 (*) : 위의 구성에서 CORS는 * 개발 목적으로 만 사용할 수 있으므로 공개적으로 액세스 할 수있는 노드에서 CORS를 사용 해서는 안됩니다* .

#### Check that Nodeos is Producing Blocks
- check installation
- shell : `tail -f nodeos.log(각자 해당되는 파일이름으로 확인)`(log확인)
- 나의 경우, jungletestnet 이라는 경로에 들어가 초마다 채굴되는 로그를 확인해 볼 수 있다.

#### Check the Wallet
- shell : `cleos wallet list`
- response : 

```
Wallets:
[]
```
- 이 시점부터 로컬 시스템 (Linux 또는 Mac)에서 명령을 실행할 것입니다.

#### Check Nodeos endpoints
- RPC API가 제대로 동작하는지 확인하는 명령어. 
- 1). chain_api_plugin로 제공되는 get_info endpoint 를 확인하기. (Check the get_info endpoint provided by the chain_api_plugin in your browser): 
- `http://localhost:8888/v1/chain/get_info`

- 2). 호스트 콘솔에서 아래와 같이 확인할 수 있다. 
- `curl http://localhost:8888/v1/chain/get_info`

  
- endpoint : 
- **An endpoint is the 'connection point' of a service, tool, or application accessed over a network.** In the world of software, any software application that is running and "listening" for connections uses an endpoint as the "front door." When you want to connect to the application/service/tool to exchange data you connect to its endpoint ( **끝점은 네트워크를 통해 액세스되는 서비스, 도구 또는 응용 프로그램의 '연결 지점'입니다.** 소프트웨어 세계에서 연결을 실행하고 "수신 대기"하는 소프트웨어 응용 프로그램은 "정문"으로 끝점을 사용합니다. 응용 프로그램 / 서비스 / 도구에 연결하여 데이터를 교환하려는 경우 해당 끝점에 연결합니다.)  

- curl : 서버와 통신할 수 있는 커맨드 명령어 툴입니다. 웹개발에 매우 많이 사용되고 있는 무료 오픈소스입니다. curl의 특징으로는 다음과 같은 수 많은 프로토콜을 지원한다는 장점이 있습니다. (ex : DICT, FILE, FTP, FTPS, Gopher, HTTP, HTTPS, IMAP, IMAPS, LDAP, LDAPS, POP3, POP3S, RTMP, RTSP, SCP, SFTP, SMB, SMBS, SMTP, SMTPS, Telnet, TFTP .. 또한 SSL 인증 방식 역시 가능합니다. )
  

## CDT 
- eosio.cdt : EOSIO Contract Development Toolkit (CDT)은 contract compilation과 관련된 도구 모음입니다.
- 주로 계약을 컴파일하고 ABI를 생성하기 위해 CDT를 사용합니다.
- 설치는 외부에서 되어 있기 때문에 이론만 일단 챙김..

## Create Development Wallet
- 개발환경에서 지갑 생성
- shell : `cleos wallet create --to-console`
- 지갑에 토큰이 저장 되지 않습니다 . 지갑은 암호화 된 파일에 개인 키를 저장하고 트랜잭션에 서명합니다.
- 사용자는 일반적으로 트랜잭션을 생성하기 위해 지갑에 서명을 하고(privatekey에서 publick key를 생성, 그걸로 주소를 만듬 (비트코인의 경우), 그리고 지갑을 unlock 시킴) 트랜잭션 객체를 반환하게 된다음 네트워크로 boradcast하게 된다.(트랜잭션이 업데이트 되어 마이닝 후 블럭에 포함되게 되면 다른 노드에도 전파되어 포함이 되어야 한다) 네트워크에서 트랜잭션이 유효한지 확인된 다음 블록체인의 블록에 포함된다. 
(A user builds a transaction object, usually through an interface, sends that object to the wallet to be signed, the wallet then returns that transaction object with a signature which is then broadcast to the network. When/if the network confirms that the transaction is valid, it is included into a block on the blockchain.)  

#### 1. create a wallet
- `cleos wallet create --to-console`

#### 2. open a wallet
- cleos wallet open
- cleos wallet list
- return : 

```
Wallets:
[
  "default"
]
```

#### 3. Unlock it
- cleos wallet unlock 명령어 입력후 저장된 password 입력.
- wallet의 default 계정을 unlock 하려는데 password를 입력하면 아래와 같이 에러가 뜬다. 
- Error 3010003: Invalid private key
--> 현재 작업중이라 안됨.
- 만약 정상적으로 unlock이 된다면 아래의 결과 리턴

```
Wallets:
[
  "default *"
]
```

- wallet 을 password로 unlock하면 private key가 나오고 // 개발키 (development key)를 생성하려면 private key가 필요하다. 

#### 4. Import keys into your wallet
- 개인키를 생성할때 아래 명령어 Generate a private key, cleos has a helper function for this, just run the following.
- `cleos wallet create_key`
- 잘 되면 아래와 같이 리턴함.
- `Created new private key with a public key of: "EOS8PEJ5FM42xLpHK...X6PymQu97KrGDJQY5Y"`

#### 6. Import the Development Key
- 개발 키 가져 오기.
- 모든 새로운 EOSIO 체인에는 "eosio"라는 기본 "시스템"사용자가 있습니다. 
- 이 계정은 EOSIO 체인의 관리 및 합의를 지시하는 시스템 계약을로드하여 체인을 설정하는 데 사용됩니다. 
- 모든 새로운 EOSIO 체인에는 개발 키가 있으며,이 키는 동일합니다. 
- 시스템 사용자 (eosio)를 대신하여 트랜잭션에 서명하려면이 키를로드하십시오.


## Create Test Accounts
- account  
> 계정은 블록 체인에 저장되어 보낸 사람 /받는 사람을 식별하는 데 사용되는 권한 모음입니다.   
권한을 구성한 방법에 따라 개인 또는 개인의 그룹이 소유 할 수있는 유연한 권한 구조가 있습니다.   
블록 체인에 유효한 거래를 보내거나 받으려면 계정이 필요합니다.   


- 아래와 같이 생성하면 owner key가 필요하다고 나온다 .
- `cleos create account eosio alice \`  

```
cleos create account eosio alice \
> 
ERROR: RequiredError: OwnerKey
Create a new account on the blockchain (assumes system contract does not restrict RAM usage)
Usage: cleos create account [OPTIONS] creator name OwnerKey [ActiveKey]

Positionals:
  creator TEXT                The name of the account creating the new account (required)
  name TEXT                   The name of the new account (required)
  OwnerKey TEXT               The owner public key for the new account (required)
  ActiveKey TEXT              The active public key for the new account
```

- 계정을 만드는 동안 오류가 발생하면 지갑이 잠금 해제되어 있는지 확인하십시오.
- cleos wallet list
- 아래에서 볼 수 있듯이 지갑 이름 옆에 별표 (*)가 있어야합니다.   
```  
Wallets:
[
  "default *"
]
```   





- 계정을 만들려면 EOS 키 세트가 필요합니다. 를 사용하여 EOS 키 세트를 생성 할 수 있습니다
- ./cleos create key..











