## eos노드 설치 및 실행
#### eos 데몬
#### nodeos
- eos 블록을 생성하는 코어 데몬 
####  cleos
- 사용자가 컴포넌트들에 접근할 수 있게 해주는 최전방 command-line 툴.
- 내부적으로 nodeos의 API를 사용한다. cleos -h 명령어  

#### keosd
- wallet 이라는 단위로 key를 관리할 수 있다. 
- eos의 wallet을 관리하는 데몬.


## contract를 만들기. 

```
#include <eosiolib/eosio.hpp>
#include <eosiolib/print.hpp>

using namespace eosio;

class hi : public contract {
  public:
      using contract::contract;

      [[eosio::action]]
      void nice( name user ) {
         print( "hi, ", user);
      }
};

EOSIO_DISPATCH( hi, (nice))
```

- eosio-cpp -o hi.wasm hi.cpp --abigen
- eosio-cpp -abigen hi.cpp -o hi.wasm

- Warning, empty ricardian clause file 이렇게 waring이 떴지만 컴파일이 되긴 되었음. 아래 이렇게 파일 목록이 나옴..
- hi.abi	hi.cpp	hi.wasm

