## network
- Blockchains 에 있는 블록체인값을 가져와 connect 시킬 수 있다.
- Network.js에서 Blockchain.js에 설정한 블록체인값을 가져와 protocol, host, port, chinaId 등에 대한 contructor를 설정한다.   
- suggestNetwork API에 의해 메인넷이 아닌 블록체인과도 연동 가능

```
// Blockchain.js
export const Blockchains = {
    EOS:'eos',
    ETH:'eth',
    TRX:'trx'
};

// Network.js
export default class Network {
constructor(_name = '', _protocol = 'https', _host = '', _port = 0, blockchain = Blockchains.EOS, chainId = ''){
    this.name = _name;
    this.protocol = _protocol;
    this.host = _host;
    this.port = _port;
    this.blockchain = blockchain;
    this.chainId = chainId.toString();

    this.token = null;
}

```

## api list  

#### login/getIdentity

#### logout/forgetIdentity  

#### Identity From Permissions(ScatterJS에는 권한에서 ID가 필요하지 않습니다. 이 설명서는 네이티브 데스크톱 / 모바일 응용 프로그램에만 적용됩니다. ScatterJS의 경우 자동으로 뒤에서 발생합니다.)  

```

checkLogin(){
    throwNoAuth();
    return SocketService.sendApiRequest({
        type:'identityFromPermissions',
        payload:{}
    }).then(id => {
        if(id) this.identity = id;
        return id;
    });
}  

// checkLogin()
// identityFromPermissions
```
  
#### authenticate
- 인증은 사용자가 자신에게 부여한 ID를 소유하고 있음을 증명합니다. 
- 일부 ID는 RIDL을 사용할 수 있으며 가장 할 수 있습니다.
- 사용자는 암시 적으로 신뢰하지 않고 ID를 진정으로 소유한다는 사실을 항상 인증해야 함.
- ID가 인증되면 도메인 (또는 데스크톱 응용 프로그램의 경우 원본)은 ID에 첨부 된 개인 키로 서명 된 다음 응용 프로그램으로 반환됩니다. 
- ID에 첨부 된 공개 키를 사용하여 서명의 유효성을 검사  
- 인증을 받으려면 이미 요청하고 신원을 밝혀야 한다.  
  
```
/***
     * Authenticates a user's login using
     * asymmetric encryption.
	 * @param nonce
	 */
	authenticate(nonce){
        throwNoAuth();
        return SocketService.sendApiRequest({
            type:'authenticate',
            payload:{ nonce }
        });
    }
```


#### Suggest Network
- 메인 넷이 아닌 네트워크를 사용하는 경우 suggestNetwork가 유용.  
  
```
suggestNetwork(network){
        throwNoAuth();
        return SocketService.sendApiRequest({
            type:'requestAddNetwork',
            payload:{
                network
            }
        });
    }
```
  
## getPublicKey
- key pair 기능을 이용할시, 내가 진작에 생성한 public key를 private key만 입력하면 가져와서 생성해준다. 
- getPublicKey가 blockchain을 인자값으로 받아 socketservice의 sendApiRequest를 이용해 api를 비동기로 요청한다. 
- 그 과정에서 pair 라는게 들어가는데 왠지 여기가 private key와 대조해 public key를 가져올것 같다는 추측이 든다. (이런게 서버 소스코드에 있겠지??)

```
let publicKey;
    window.getPublicKey = () => {
        scatter.getPublicKey('eos').then(res => {
	        publicKey = res;
            console.log('res', res);
        }).catch(error => {
        	console.log('error', error)
        });
    }
```

## getIdentity
- identity값은 어떻게 인증을 할까???  
- identity창으로 가면, 연결된 블록체인 네트워크 리스트와 account list들이 있고 선택한 계정에 대한 import 버튼 클릭을 통해 계정을 Random~~ 라는 id와 함께 ~@active로 불러올 수 있게 된다.   
- 코드를 보면 requiredFields를 인자값으로 받아 login을 수행하게 된다.

```
// @deprecated - Use `login(requiredFields)`
	getIdentity(requiredFields){
		return this.login(requiredFields);
	}
```

- login function은 socketservice를 통해 request된 getOrRequestIdentity api를 요청하게 된다.
- 리턴타입 Promise<any>
- random id는 어디서 가져오지???? ==> request.id = random();

```
/***
* Logs a user into your application
* @param requiredFields
* @returns {Promise<any>}
*/
login(requiredFields){
    throwNoAuth();
    return SocketService.sendApiRequest({
    type:'getOrRequestIdentity',
    
    payload:{
       fields:requiredFields
     }
    }).then(id => {
      if(id) this.identity = id;
      return id;
    });
}	
``` 

#### linkAccount
- Scatter가 제공하는 온 보딩 도구.
- getPublicKey와 함께 사용한다. 
- 응용 프로그램과 상호작용하기 위한 public key의 account와 network를 link(binding).

```
// index.html
let publicKey;
window.getPublicKey = () => {
    scatter.getPublicKey('eos').then(res => {
        publicKey = res;
        console.log('res', res);
    }).catch(error => {
        console.log('error', error)
    });
}

window.linkAccount = () => {

    const account = {
        name:'hello',
        authority:'active',
        publicKey
    };

    scatter.linkAccount(account, network).then(res => {
        console.log('res', res);
    }).catch(error => {
        console.log('error', error)
    });
}


// index.js
linkAccount(account, network){
    throwNoAuth();
    return SocketService.sendApiRequest({
        type:'linkAccount',
        payload:{ account, network }
    });
}
```

#### createTransaction
-

#### Request Signature
- type:'requestSignature',
- ScatterJS에서 사용할 수 없습니다. 이는 네이티브 데스크톱 / 모바일 애플리케이션 전용
- 이 API 경로는 Scatter 내의 사용자가 서명 할 트랜잭션을 전송합니다.

#### getArbitrarySignature
- arbitrary : 1. 임의적인, 제멋대로인
- getArtrarySignature는 주어진 공개 키의 개인 키를 사용하여 임의의 데이터에 서명 할 수 있게합니다.  
- 12 자 이상의 단어가 포함 된 문자열은 자동으로 거부된다.   
```
getArbitrarySignature(publicKey, data){
    throwNoAuth();
    return SocketService.sendApiRequest({
        type:'requestArbitrarySignature',
        payload:{
            publicKey,
            data
        }
    });
} 
```

#### requestTransfer
- 이 API 경로는 사용자에게 전송 요청을 보낸다. 
- 결과를 결코 반환하지 않기 때문에 로그인 인증의 필요성을 우회하는 일종의 "기부"버튼의 역할
- 금액을 0으로 설정하면 사용자가 금액을 선택할 수 있습니다. 값이 0보다 크면 사용자가 지불해야하는 고정 금액 (?????)

```
requestTransfer(network, to, amount, options = {}){
    const payload = {network, to, amount, options};
    return SocketService.sendApiRequest({
        type:'requestTransfer',
        payload
    });
}
```


#### getVersion
- scatter.getVersion()  
- 이 API 경로는 사용자가 사용중인 Scatter 버전을 가져온다.
```
getVersion(){
    return SocketService.sendApiRequest({
        type:'getVersion',
        payload:{}
    });
}
```



  

## service 폴더의 socketService class
- storageService에 socket service에서 처리한걸 집어넣었다 뺀다..?(concurrentmap이 했던 역할처럼)
- socketService는.. websocket으로 아래 서버에 연결한다. 
- 여기로 api를 요청한다. 
`const hostname = ssl ? 'local.get-scatter.com:50006' : '127.0.0.1:50005';`

## throwNoAuth
## sendApiRequest


## isomorphic-ws 
- 이 모듈을 사용하기 전에 ws가 WebSocket과 완벽하게 호환되는 API가 아니라는 것을 알아야합니다. 항상 노드와 브라우저 모두에 대해 코드를 테스트해야합니다.


