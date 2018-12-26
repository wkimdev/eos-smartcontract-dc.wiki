## supported blockchain 종류
- 3가지 지정되어 있음

## network?
- scatter에는 네트워크를 설정할 수 있는 기능이 있음.
- Scattering Networks는 특히 사용자의 Scatter에서 블록 체인 계정을 가져 와서 서명 공급자를 초기화(initializing signature providers)하는 데 사용.
- Scatter가 네트워크를 내부적으로 사용하는 이유는 사용자가 어떤 네트워크에 어떤 계정을 가지고 있는지 구분할 수 있기 때문
- 항상 chainId를 사용.
- chainId를 사용함으로서 single identifier하위로 계정을 그룹화하고, 그렇게 함으로서 app은 내부 연결된 네트워크를 모른채 fetch를 할 수 있다.
- chainId가 없으면 계정을 가져올 수 없다.
- chainId는 문자열로 지정한다.   
```
// Good
chainId:'1',
chainId:'acab4m20dlsdl3DlsSo3',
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
- 

## identifiler
- 

## signature
- 


