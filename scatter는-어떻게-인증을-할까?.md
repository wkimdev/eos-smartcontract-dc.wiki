## Supported blockchain 종류
- 3가지 지정되어 있음(Eos, eth, trx)

## Network?
<img width="376" alt="2018-12-27 2 38 54" src="https://user-images.githubusercontent.com/32521173/50467206-2d14a800-09e5-11e9-9ddb-e8a4aeff2d9a.png">  
  
- scatter에는 네트워크를 설정할 수 있는 기능이 있음.
- Scatter가 네트워크를 내부적으로 사용하는 이유는 사용자가 어떤 네트워크에 어떤 계정을 가지고 있는지 구분할 수 있기 때문(testnet blockchain network, mainnet network 둘다 저장 가능하다.)
- Scattering Networks는 특히 사용자의 Scatter에서 블록 체인 계정을 가져 와서 서명 공급자를 초기화(initializing signature providers)하는 데 사용.
- 항상 chainId를 사용(문자열로 지정.
- chainId가 없으면 계정을 가져올 수 없다.
- chainId를 사용함으로서 single identifier하위로 계정을 그룹화하고, 그렇게 함으로서 app은 내부 연결된 네트워크에 대한 정보가 없어도 fetch를 할 수 있다.


    
```
// Good
chainId:'1',
chainId:'acab4m20dlsdl3DlsSo3....',
```
   
- example()  

```
const network = {
    blockchain:'eos',
    host:'localhost',
    port:8888,
    protocol:'http',
    chainId:''
};
```


## Requirable Fields  
<img width="434" alt="2018-12-27 12 11 24" src="https://user-images.githubusercontent.com/32521173/50463709-9f2ec200-09d0-11e9-9fce-fbe047bf3cdc.png">  
  
- 이미지를 보면 account, personal info..등을 요청하는걸 확인할 수 있다.  
- scatter의 identity란에서는 personal info값(first name, last name,,), location info값(area name, zip code..)등을 작성하는 란이 있다. 
- app들이 scatter에서 지정된 필드를 이용해 특정정보(이름이나 지역)를 요청할 수도 있다. (기입란이 있음)
- 예를 들어 쇼핑 웹 사이트는 구매 상품을 보낼 사람을 알기 위해 성명이 필요할 수 있다. 그렇기 때문에 해당 데이터가 필요한 응용 프로그램에 대해 계정에 대한 개인정보를 추가할 수 있다(나름대로 해석했는데 확실하지 않다.. 코드를 보고 기능을 테스트 해봐야 확실히 이해가 될 것 같다).

#### 블록 체인 계정 가져 오기(accounts)
- 여러 개의 블록 체인 또는 여러 블록 체인에 대해 여러 개의 계정을 만들 수 있으므로 결과를 분석하고 필요한 계정을 가져와야한다.  
- 블록 체인 당 여러 계정을 얻으려는 유혹을받을 수도 있지만, 그렇다고해도 각 계정을 하나씩 얻는 것이 더 쉬울 것입니다.  
- 아래처럼 블록체인 계정을 가져올 수 있음..  
  
```
// EOS
const account = scatter.identity.accounts.find(account => account.blockchain === 'eos')

// Ethereum
const account = scatter.identity.accounts.find(account => account.blockchain === 'eth')

// Multiple accounts per blockchain
const account = scatter.identity.accounts.filter(account => account.blockchain === 'eos')

```

## Identifiler
- 개인데이터 인증/권한 메커니즘을 위한 것   
- 개인 정보 보호 기능/사용자가 동일한 양식을 반복적으로 작성하지 않아도 되는 수단을 제공해준다.   

#### 정보 보호 기능   
- 먼저 id를 요청하기 전에 사용자의 scatter에 접근할 수 없고, 사용자에게 승인을 부여해야 한다.   
 >  Scattlet wallet에 들어가면 id 버튼 클릭시 Identity Request를 요청한다   
     --> 활성화 시킬수 있는 account를 accept하면 해당 계정이 활성화 된다.   
  
<img width="676" alt="2018-12-27 2 41 18" src="https://user-images.githubusercontent.com/32521173/50467442-4f5af580-09e6-11e9-839b-57845300adf2.png">  
    
- 이렇게 함으로서 블록 체인 계정 및 개인 데이터가, scatter와 통합되지 않은 임의의 웹사이트나 사용자가 아직 상호 작용(integrated with Scatter) 및 승인(approve)하지 않은 웹사이트로 유출되는 것을 방지 할 수 있다.  
   
#### 사용자 경험 증대
- 사용자가 여러 웹 사이트에서 동일한 양식을 반복적으로 작성하지 않아도 사용자가 자신의 정보를 얻을 수 있는 수단이 된다.  
  
```
scatter.getIdentity({
    personal:['firstname', 'lastname'],
    location:['country'],
    accounts:[network]
}).then(identity => {

    // 위의 경우 'firstname', 'lastname'과 같은 필수 필드가 있는 객체가 반환
    // 도메인 또는 origin에 대한 권한을 사용자의 scatter에 추가 하여 블록체인 서명 요청이나 id 인증과 같은 요청을 허용할 수 있다.
    console.log(identity);

}).catch(error => {
    //...
});

```

#### 한번 로그인하면 permission은 지속된다
- 사용자가 자신의 ID에 액세스 할 수 있는 권한을 부여한 후(login) 사용자가 페이지를 새로 고치면 더 이상 getIdentity ()를 호출 할 필요가 없다.  
- 대신 scatter 자체에 id가 있는지 확인할 수 있다.   
   
```
if(scatter.identity){ /*...*/ }
```

#### Identities as an Authentication System
- identity에는 고유한 '키 쌍(keypairs)'이 있으며 identity의 개인 키(private key)를 사용하여 도메인이나 출처에 서명하도록하여 사용자를 인증(authenticate)하는 데 사용할 수 있다.
- 그런 다음 파일에있는 공개 키(public key)로 결과에 서명했는지 다시 한 번 확인할 수 있고 password를 입력하지 않고도 토큰을 발행 할 수 있다.   
- 비대칭 암호화(keypairs)로 작동하기 때문에 블록체인과 무관할 뿐만 아니라 중앙집중식 app에서도 작동된다.  
  
```
// Once a user has given you an Identity you can simply do

scatter.authenticate(12_CHAR_RANDOM_STRING).then(result => {

    // Authentication passed, you can also
    // double validate the the public key on their
    // identity has signed the returned `result` which will be
    // your domain

}).catch(error => {
    // Authentication Failed!
});
```

#### logoff
- 사용자가 웹 사이트에서 로그 오프하거나 다른 ID / 사용자 이름으로 로그인하려는 경우 `forgetIdentity()`메소드를 사용하면 자신의 ID를 도메인에 연결하는 권한을 제거 할 수 있다.  
- `scatter.forgetIdentity()`  

    
## Signature
## Signature providers for Web Applications
- 각 블록체인은 각자의 signature provider를 가지고 있고 사용자가 app에 private key를 입력하는대신 트랜잭션에 서명하는 방식으로 scatter를 사용해서 app을 설정하는 쉬운 방법을 제공한다.
- signature provider가 설정되면 원본 라이브러리(web3, eosjs, tronweb 등)를 사용할때와 동일한 방식으로 사용.
- 지원되는 블록체인에 대해 signature provider를 설정하는 방식은 두가지가 있다

#### Using a Proxy Provider  
- 프록시 공급자를 사용하면 서명 요청 중에 사용자의 추가 정보를 얻기 위해 트랜잭션 내에서 requiredFields 객체를 사용할 수 있다.
  
```
// eosjs
const options = {};
const eos = scatter.eos( network, Eos, options );

// eosjs2
const rpc = new eosjs_jsonrpc.JsonRpc(...);
const api = scatter.eos(network, eosjs2.Api, {rpc});
```

  
#### Using a Hook Provider  
- requiredFields 로직을 사용할 수 없지만, 설정하는 것이 조금 더 간단  
  
```
// eosjs
const eos = Eos({ httpEndpoint:'yourendpoint.com', signatureProvider:scatter.eosHook(network) })

// eosjs2
const rpc = new eosjs_jsonrpc.JsonRpc(...);
const api = new eosjs.Api({ rpc, signatureProvider:scatter.eosHook(network) });
```  
- 현재 ScatterETH 및 ScatterTron은 Hook Provider를 지원하지 않는다. 


---
  
## 도큐먼트 나의 요약  
- blockchain과의 연동을 위해 chainId 등의 설정을 해야한다. 메인넷, 테스트넷 등을 연동할 수 있다. 단 supported blockchain은 세가지 한정  
- account를 사용하기위해 대략 이런 메서드를 쓴다 scatter.identity.accounts.find(...)   
- 한번 로그인되면 scatter가 unlock(forgetidentity api 사용)될 때까지 로그인이 지속된다.
- identity는 고유한 키쌍을 가지며 비대칭 암호화로 작동한다.(sha256)   
- 트랜잭션에 사인을 할때 signature provider method가 사용된다 그리고 signature provider는 proxy provider방식과 hook provider 방식으로 구현할 수 있다.   

---
## 코드 분석
- 1. login  
  * 호출 API : getOrRequestIdentity
  * 기능 설명 : json요청으로 socketservice에 api를 요청할때 로그인 후 getOrRequestIdentity 를 요청한다.  
    * identify 값을 리턴해주는 것 같다.   
    * getIndentity 를 통해 응용 프로그램이 사용자의 scatter와 상호작용하고 
선택한 id를 제공받을 수 있는 '권한'을 요청한다. 
    * `await scatter.getIdentity({accounts:[network]})`여기까지 밖에 제공되지 않아 정확한 세부 코드는 알 수 가 없다. 
    * 저 api를 호출해서 id를 return 받는다까지 밖에는 모르겠다.(로그인 할때, 내가 설정한 네트워크내의 account list들이 모두 나오고, 난 그 중 하나를 선택한다(forgetIdentity는 아예 logout이 된 상태이다. )  

- 2. login authenticate  
  * 호출 api : authenticate
  * 기능 설명 : 비대칭 암호화를 사용하여 사용자의 '로그인을 인증'  
      * payload에 nonce값을 가지고 있다. 
      * auth가 정상적으로 처리되면 아래같은 키값을 리턴한다. 
      * SIG_K1_K2i8jZwJY5S2xeTGMBKEWUffpatU6FkuvJEef8vVo1ZZEqdieVksFbsTVQQpDvcTETKxyo7KuzJgd8PNs2zyBnc9c9nmJv   
      * 키를 false로 리턴할시 아래로 표현한다. 
      * `{type: "identity_missing", message: "Identity no longer exists on the user's keychain", code: 402, isError: true}`  
      * auth를 호출할때마다 새로 생성된다. 그럼 애를 어떻게 쓰는 걸까????
`...SIG_K1_KerNgX4A71zecCrSe5m89cWY3Rwz33mAUEDHuv4GvtAwkonVG71Tw1Hx2icAWXiNVNACjDDxExGuP1S4bU9SuW99yWYYiG`  
`...SIG_K1_KAHif4DKogdJ7dSmsUhzFQGP5hCLJaisTazfxdYLNDiFG8G7ny7EERdupEoSfeSQhbJS6w7f35huDRANMSeFUT9ADkSkmb`   
      * 인증 은 사용자가 자신에게 부여한 'ID를 소유하고 있음을 증명'
      * 사용자는 암시 적으로 신뢰하지 않고 ID를 진정으로 소유한다는 사실을 항상 인증
      * id가 인증되면 도메인은 Id에 첨부된 개인키로 서명 된 다음 응용 프로그램으로 반환된다 .
      * id에 첨부된 공개키를 사용해 서명의 유효성을 검사한다.   
      * 애를 통해 서명의 유효성을 검증할 수 있다??
      * 인증을 받으려면 이미 요청하고 신원을 밝혀야합니다.
      * 그래서 login이 먼저구나.. ==> To authenticate you must have already requested and been given an identity.  
      * 그냥 이 값이 있기 때문에 로그인이 완료 되었습니다 . 이게 단가???
- 아니면 이걸 받아서 무슨 처리를 또 하는게 있나???    
  
```
* sendApiRequest
pair().then(() => {  구문으로 들어가기 전에
if(request.type === 'identityFromPermissions' && !paired)
를 통과하지 못하면 return false를 한다. 

pair().then(() => { 
    // pair가 된 경우만 return ?
}
호출이 될때마다 nonce가 생성되고 
StorageService 에 get,set을 한다. 

그림 다 틀리고... 
미들웨어라기 보단 진짜 인증 그 자체이고..
```


## Reference
- https://get-scatter.com/docs/identities


