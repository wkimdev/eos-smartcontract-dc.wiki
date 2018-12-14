## Error 3090003: Provided keys, permissions, and delays do not satisfy declared authorizations
- Ensure that you have the related private keys inside your wallet and your wallet is unlocked.
- Error Details:
- transaction declares authority '{"actor":"addressbook2","permission":"active"}', but does not have signatures for it.


## Error 3080001: Account using more than allotted RAM usage
- Error Details:
- account addressbook2 has insufficient ram; needs 2996 bytes has 0 bytes
- 새로 계정을 생성하려고 하는데 ram이 없다고한다??? 계정을 생성도 안했는데 ram을 가지고 있을 수 있나????

## resolved
- 결국 근본 원인은 defualt wallet에 account를 만들때 생성한 private key를 import 해주지 않아서 였다!!!!!!
- account 를 create 하기 전, 먼저 key를 import 시키고난뒤, 키에서 생성된 private key와 public key를 보고 
owner key를 지정해서 생성한뒤, 남은 private key를 default wallet에 import 해줘야 했다. (내가 애매하게 알던것에 해답이 있었음... ㅠㅠ)
---> https://github.com/EOSIO/eos/issues/4432
- 그래야 해당 account에 대한 권한이 생기고 위의 에러들이 해결된다.
- 아직 정확히 wallet, account 의 관계를 잘모르겠지만.. 일단 해결. 
- unlock이 서명하는건가? 아무튼 뭔가 deploy라던지, transfer를 실행하기 위해선 default wallet을 unlock 해야 했고, 그 wallet의 unlock에 대한 효력이있으려면 내가 deploy할때 적용한 account에 대한 private key가 적용되어야 했다. 

- 그리고, 정글넷에서 계정 생성하는거랑 cleos에서 생성하는거랑 똑같다. 다만 정글넷에서 account를 생성하게 되면 defulat에 private key를 import 해주는걸 어떻게 하지...?? 그게 문제.. 

# cleos account create 방법
## 1. key 생성하기(public key, private key)
cleos create key --to-console

## 2. key import 하기 (private key)
cleos wallet import

## issue: Error 3080001: Account using more than allotted RAM usage
- 생성하려는 계정에 대한 allotted RAM usage이 부족하다고 나온다. 
- -p, -f option을 줘봤지만 그대로임.
- 하지만 정글넷에서 생성하면 에러없이 잘 생성된다. 

## 3. default wallet 의 private key확인(password넣고)
cleos wallet private_keys