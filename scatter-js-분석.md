## getPublicKey
- key pair 기능을 이용할시, 내가 진작에 생성한 public key를 private key만 입력하면 가져와서 생성해준다. 어떻게 동작할까?
- getPublicKey가 blockchain을 인자값으로 받아 socketservice의 sendApiRequest를 이용해 api를 비동기로 요청한다. 
- 그 과정에서 pair 라는게 들어가는데 왠지 여기가 private key와 대조해 public key를 가져올것 같다는 추측이 든다. 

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

## service 폴더의 socketService class
- storageService에 socket service에서 처리한걸 집어넣었다 뺀다..?(concurrentmap이 했던 역할처럼)
- socketService는.. websocket으로 아래 서버에 연결한다. 
- 여기로 api를 요청한다. 
`const hostname = ssl ? 'local.get-scatter.com:50006' : '127.0.0.1:50005';`

## throwNoAuth
## sendApiRequest


## isomorphic-ws 
- 이 모듈을 사용하기 전에 ws가 WebSocket과 완벽하게 호환되는 API가 아니라는 것을 알아야합니다. 항상 노드와 브라우저 모두에 대해 코드를 테스트해야합니다.


