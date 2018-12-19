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

```
// @deprecated - Use `login(requiredFields)`
	getIdentity(requiredFields){
		return this.login(requiredFields);
	}
```
