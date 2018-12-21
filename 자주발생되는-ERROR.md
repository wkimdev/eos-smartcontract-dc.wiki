## Error 3090003: Provided keys, permissions, and delays do not satisfy declared authorizations  

```
Error 3090003: Provided keys, permissions, and delays do not satisfy declared authorizations
Ensure that you have the related private keys inside your wallet and your wallet is unlocked.
Error Details:
transaction declares authority '{"actor":"addressbook2","permission":"active"}', but does not have signatures for it.
```

#### resolved
- 해당 에러는 생성한 어카운트에 대한 private key가 default wallet에 import 되어 있지 않았을때 발생했다(즉, 권한이 없는경우 발생..)
- account 생성시, private key를 반드시 default wallet에 넣어줘야 함

## Error 3080001: Account using more than allotted RAM usage   
```
Error 3080001: Account using more than allotted RAM usage
Error Details:
account addressbook2 has insufficient ram; needs 2996 bytes has 0 bytes
```

- 새로 계정을 생성하려고 하는데 ram이 없다고한다??? 계정을 생성도 안했는데 ram을 가지고 있을 수 있나????    
- 왜 생성되지도 않는 계정에 대한 ram이 없다는지 모르겠다. 이상하게도 정글넷에서 생성하면 아무 이상없이 잘 생성된다. 둘의 차이가 뭘까???   

#### resolved
- eosio라는 계정의 contract 탭을 보면 여러 액션들이 존재한다. 
- abi를 보면 newaccount에 대한 action arqument값들을 볼 수 있다.
- 아래처럼 실행하면, 계정이 생성된다!!!!!  
`cleos system newaccount --stake-net "0.1000 EOS" --stake-cpu "0.1000 EOS" --buy-ram-kbytes 8 doublechain4 doubletestab EOS592NLgZJAaUAR2FYK8f959bYVQguULpfK4ZsPBa3KrTLMEVUAU`  
- 위처럼 계정생성을 하면 정글넷에서 확인시, cleos로 생성했을때와 정글넷에서 생성했을때의 차이가 아래와 같이 있다.   
> 계정이름 및에 ==> by doublechin4 (모계정 기반 생성)   
> 정글넷에서 생성시 ==> by junglefaucet 8 days ago    
- eosio는 컨트랙트 기반이라 확장성이 더 큰 것 같다. 다만 ram을 사야하는 부분들이 있다..   
- 트랜잭션을 확인해보면 doublechain4 모계정에 대해 key가 active되는 걸 볼 수 있다.
```
creator: doublechain4
name: doubletestab
owner: { "threshold": 1, "keys": [ { "key": "EOS592NLgZJAaUAR2FYK8f959bYVQguULpfK4ZsPBa3KrTLMEVUAU", "weight": 1 } ], "accounts": [], "waits": [] }
active: { "threshold": 1, "keys": [ { "key": "EOS592NLgZJAaUAR2FYK8f959bYVQguULpfK4ZsPBa3KrTLMEVUAU", "weight": 1 } ], "accounts": [], "waits": [] }
```


## assertion failure with message: no active bid for name
- EOS에서, 12자리 이하 길이의 account명은 투표를 통해 생성한다. 
- 12자리의 계정name으로 생성해야 한다. 

