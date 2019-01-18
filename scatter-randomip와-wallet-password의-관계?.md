## push_transaction, transaction 그리고 signature provider 의 연관성을 찾아 wallet password 를 입력하는 곳을 찾기

## 서명공급자의 등장(Signature provider)
- 서명공급자는 단일 서명 공급자로 보안 향상, 사용자 경험 향상을 위해 등장 

- 개인 키를 로컬에 저장 / 암호화 한 다음 트랜잭션을 서명하기 위해 일시적으로 암호를 해독(?)

## 비교1
- **keosed에서, wallet은** 키 저장 보관소, cleos wallet import 명령어로 키를 추가해 transaction에 서명할 수 있다. 
- **Scatter는** 간단하게 트랜잭션 생성할 수 있도록 도와주는 애인데... 애도 블록체인 노드와 연관되어 있으니 어딘가 키들을 보관하는 지갑이 있을테고...(코드 찾아봐야 함)
- 시그니처 프로바이드를 할때, 월렛 비번을 입력하는 애들이 있을텐데...

## 비교2
- 나는 scatter에게 키만 제공해준다. 
- keosed 에서, 월렛은 키를 보관한다...그렇기 때문에 내가 키를 확인하고 싶으면 일단 지갑을 열어야 한다.(using by password)
  
- 하지만, 스캐터는 키를 받아 사용자를 인증하지만 키를 저장하지는 않는다....(보안강화)
- 참고 도큐먼트 : 
- (크롬 스토리지에서는 가지고 있음 - 이건 저장이 아닌가?,,,,,,,)
- 그렇기 때문에 굳이 지갑을 열필요가 없다. (password를 입력하는 부분이 필요가 없다. )  



## searching
- 그렇다면 randomraccoon이라는게 왜 붙는것이며(지갑이름이라고 추정하는 것) 무슨 역할인가?
- 스캐터 app내의 설명  

```
[Identity Name] 항목 설명
- 응용 프로그램은이 이름을 모든 네트워크에서 고유 한 사용자 이름으로 사용하도록 선택할 수 있습니다. 
RIDL에 등록되지 않은 경우 임의의 이름이 지정됩니다.
```

## 그렇다면 RIDL이란? 
   
```
Scatter는 두 부분으로 나눌수 있습니다: 
1.지갑 
2.RIDL (Reputation & Identity Layer) 시스템 
```

***

```
  
Scatter의 RIDL（Reputation & Identity Layer）시스템 ID(신원)과 평판 시스템을 포함합니다. 
사용자는 여러개의 ID를 만들수 있으며 각각의 ID는 사용자 ID 네임과 EOS 계정/ 키 쌍 , 성명, 전화번호, 주소 등의 개인 정보를 등록합니다. 
사용자는 Scatter ID를 통해 EOS 상에서 돌아가며 Scatter와 연동된 Dapp 사이에서 통합된 ID와 패스워드를 통해 신원을 확인할 수 있습니다. 
이를 통해 사용자는 각각의 Dapp에서 회원가입을 하고 민감한 개인정보를 입력해야 하는 불편함을 줄이고, 
개인정보의 유출 가능성을 낮출 수 있습니다. 

또한, Scatter의 평판 시스템에서 사용자와 Dapp은 서로에 대해 평가할 수 있으며, 이 시스템에서 Dapp은 사용자가 특정 행동(예: 대출 신용 등)들을 할 수 있는지에 대한 신용도를 평가하고, 사용자는 Dapp의 가치 및 안전성 등을 평가할 수 있습니다. 
  
```

## scatter 공식 홈페이지에서 설명하는 RIDL
- 백서도있고, 기부하라는 내용도 있고,, 시스템을 이용하기 위한 토큰?을 구매하라 이건가...? 이걸 하면 계정 이름을 바꿀 수 있나본가..
 

```
What does Disabling do?

Disabling this Identity will stop it from being used in applications that have a reference to it. This can be used instead of permanently deleting this Identity or it's Permissions on an application, which would be harder to recover.

Applications may choose to use this name as your username as it is unique across all networks. If you are not registered with RIDL you will be assigned a random name.

비활성화는 무엇을합니까?

이 ID를 비활성화하면 참조가있는 응용 프로그램에서이 ID가 사용되지 않습니다. 이 ID를 영구적으로 삭제하는 대신이 ID를 사용하거나 응용 프로그램의 권한을 복구하는 것이 더 어려울 수 있습니다.

응용 프로그램은이 이름을 모든 네트워크에서 고유 한 사용자 이름으로 사용하도록 선택할 수 있습니다. RIDL에 등록되지 않은 경우 임의의 이름이 지정됩니다.
```


## Identity.js constructor 함수를 보면
```
// KYC
this.kyc = false; // 고객의 신원을 검증하는 인증 절차 
this.ridl = -1; // 스캐터 RIDL
```

- 이런 부분이 있다. 이렇게 넣는다.   

```
const identity = {
    hash: this.hash,
    publicKey: this.publicKey,
    name: this.name,
    kyc: this.kyc
};
```  

## 그렇다면 push_transaction api와 signature provider api 무슨 관계???
- transaction api 수행과 (java rpc wrapper api)
- signature provider api는 무슨관계인가? (scatter)

## 기타
- 플러그인 연동을 위해선(eos plugin) chianId가 꼭 설정되어야 한다. 

- 블럭체인까지 안간다. 
- 키검증은 로직만 가져다 써서 검증해도 되는거니가... 
- 그리고 그 인증값을 크롬 스토리지에 어딘가에 저장해 놓고 있담. 
- 결국 시그니처 프로바이드 부분이랑, eos에 어떻게 트랜잭션 올리는지 보면 됨
- 프록시 역할.
- backup 파일의 iv, salt, ct도 복호화 할 수 있는?...

  

## 출처
- http://koreos.io/CHAINCE/278152
- https://github.com/EOSIO/eosjs/issues/293
