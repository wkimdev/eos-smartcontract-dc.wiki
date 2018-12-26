
- scatter-js tree 구조  

```
└── scatter-js
    ├── LICENSE
    ├── README.md
    ├── babel.config.js
    ├── bundles
    │   ├── scatterjs-core.min.js
    │   ├── scatterjs-plugin-eosjs.min.js
    │   ├── scatterjs-plugin-eosjs2.min.js
    │   ├── scatterjs-plugin-tron.min.js
    │   └── scatterjs-plugin-web3.min.js
    ├── lerna-debug.log
    ├── lerna.json
    ├── mock-sites
    │   ├── eosjs-esm
    │   │   ├── index.html
    │   │   ├── main.bundle.js
    │   │   ├── main.bundle.js.map
    │   │   ├── main.js
    │   │   ├── package-lock.json
    │   │   ├── package.json
    │   │   ├── webpack.config.js
    │   .....
    ├── package.json
    ├── packages
    │   ├── core
    │   │   ├── README.md
    │   │   ├── babel.config.js
    │   │   ├── dist
    │   │   │   ├── index.js
    │   │   │   ├── models
    │   │   │   │   ├── Blockchains.js
    │   │   │   │   ├── Network.js
    │   │   │   │   ├── Token.js
    │   │   │   │   └── errors
    │   │   │   │       ├── Error.js
    │   │   │   │       └── ErrorTypes.js
    │   │   │   ├── plugins
    │   │   │   │   ├── Plugin.js
    │   │   │   │   ├── PluginRepository.js
    │   │   │   │   └── PluginTypes.js
    │   │   │   └── services
    │   │   │       ├── SocketService.js
    │   │   │       └── StorageService.js
    │   │   ├── package-lock.json
    │   │   ├── package.json
    │   │   ├── src
    │   │   │   ├── index.js
    │   │   │   ├── models
    │   │   │   │   ├── Blockchains.js
    │   │   │   │   ├── Network.js
    │   │   │   │   ├── Token.js
    │   │   │   │   └── errors
    │   │   │   │       ├── Error.js
    │   │   │   │       └── ErrorTypes.js
    │   │   │   ├── **plugins**(plugin-eosjs2, plugin-tron..에서 Plugins를 상속해 기능을 확장한다)  
    │   │   │   │   ├── Plugin.js
    │   │   │   │   ├── PluginRepository.js
    │   │   │   │   └── PluginTypes.js
    │   │   │   └── services
    │   │   │       ├── SocketService.js
    │   │   │       └── StorageService.js
    │   │   └── test
    │   │       ├── api.spec.js
    │   │       └── plugin.spec.js
    │   ├── plugin-eosjs (Plugin 상속)
    │   │   ├── README.md
    │   │   ├── babel.config.js
    │   │   ├── dist
    │   │   │   └── index.js
    │   │   ├── package.json
    │   │   └── src
    │   │       └── index.js
    │   ├── plugin-eosjs2 (Plugin 상속)
    │   │   ├── README.md
    │   │   ├── babel.config.js
    │   │   ├── dist
    │   │   │   └── index.js
    │   │   ├── package-lock.json
    │   │   ├── package.json
    │   │   └── src
    │   │       └── index.js
    │   ├── plugin-tron (Plugin 상속)
    │   │   ├── README.md
    │   │   ├── babel.config.js
    │   │   ├── dist
    │   │   │   └── index.js
    │   │   ├── package.json
    │   │   └── src
    │   │       └── index.js
    │   └── plugin-web3 (Plugin 상속 + ScatterEthereumWallet class 존재)
    │       ├── README.md
    │       ├── babel.config.js
    │       ├── dist
    │       │   └── index.js
    │       ├── package.json
    │       └── src
    │           └── index.js
    ├── test
    │   └── core.spec.js
    ├── webpack.config.js
    └── yarn.lock

```

## 
- 다른 블록체인 확장 가능성? 할 수 있는데 어디서 봤었지??? 가물.. 찾아보자!
- 각 소스코드 이름 및 기능 메서드 확인

## core Plugins
- 구성   

```
   ├── plugins
   │   ├── Plugin.js
   │   ├── PluginRepository.js
   │   └── PluginTypes.js
```

#### Plugin.js
- name,type 인자를 받아 constructor로 plugin class인스턴스화
- placeholder() : ?
- static fromJson(json) : ?
- isSignatureProvider()  : import한 PluginTypes에서 type값을 받아 return 
- isValid() : this.type에 대한 유효성 검사  
  
```
import * as PluginTypes from './PluginTypes';
...
export default class Plugin {  
...
}
```  
  
  
#### PluginRepository.js  
- PluginTypes을 import 하고 있음
- 주석내용 : 플러그인 기반의 생성기를 설정하면 앞으로 더 많은 블록 체인 호환성이 추가 될 것입니다.
- constructor() 로 클래스 인스턴스화, this.plugins 초기화
- loadPlugin(plugin) : plugin을 인자로 받아 plugin값을 설정해준다.
- signatureProviders() : 설정한 plugin type값과 pluginType에서 가져온 pulgintype값이 같은지 비교하는 콜백함수 지정 및 지정된 조건을 충족하는 배열 요소 반환(this.plugins.filter)  
- supportedBlockchains() : signatureProviders().map()에서 plugin 매개변수를 받아 name return한 값을 map을 통해 다시 배열로 만듬  
- plugin(name) : plugin.name 값과 name값을 비교해 find함수에 의해 조건부가 참인 배열의 첫 번째 요소 값을 반환하고 그렇지 않으면 undefined를 반환.  
- async endorsedNetworks() : 비동기적으로 작동하는 함수로, 암시적으로 Promise를 사용하여 결과를 반환. plugin.getEndorsedNetwork()를 비동기로 호출한다.  
  
```
import * as PluginTypes from './PluginTypes';
...
class PluginRepositorySingleton {
...
}  
  
const PluginRepository = new PluginRepositorySingleton();
export default PluginRepository;

```  

#### PluginTypes.js
- BLOCKCHAIN_SUPPORT 상수 export   
  
```
export const BLOCKCHAIN_SUPPORT = 'blockchain_support';
```
  
## Plugins 상속 클래스들
     
```
  ├── plugin-eosjs 
  ├── plugin-eosjs2
  ├── plugin-tron 
  └── plugin-web3 (Plugin 상속 + ScatterEthereumWallet class 존재)
```

#### plugin-eosjs
- 아래처럼 scatterjs-core import 함   

```
import {

	Plugin,
	PluginTypes,
	Blockchains,
	Network,
	SocketService
} from 'scatterjs-core';
```

- constructor에서 eos blockchain과 plugintypes에서 가져온 BLOCKCHAIN_SUPPORT으로 인스턴스 초기화.
```
export default class ScatterEOS extends Plugin {

    constructor(){
        super(Blockchains.EOS, PluginTypes.BLOCKCHAIN_SUPPORT);
    }
...
}
```
  
  
- hookProvider(network) : requestSignature api request, SocketService의 sendApiRequest를 통해 requestSignature api 요청을 한다. 
- **signatureProvider()** : 
  * pluginRepository의 signatureProviders() override.
  * 인자값으로 network값을 받는다 ( network = Network.fromJson(network))
  * chainId를 상수값으로 설정한다.
  * prov, proxyProvider 변수를 를 비동기로 받는다.
  * return proxy를 하는데, 이때 _eos function 안의 인자값으로 network.fullhost(), chainId, proxyProvider 를 받는다.   
    * `return proxy(_eos({httpEndpoint:network.fullhost(), chainId, signProvider:proxyProvider}), { ...  });`  
    * get(instance, method) { 구문안에서 다시 인자값을 받아 return 을 하게 되는데 keyProvider가 있는지와 signatures 를 리턴해 prov 값에 넣고, `return new Promise((resolve, reject) => {`구문에 비동기로 처리하는 구문이 있다.  
    
       
```  
signatureProvider(...args){  

const throwIfNoIdentity = args[0];

    return (network, _eos, _options = {}) => {
        network = ....;
        const chainId = ....;
        let prov, proxyProvider = async ...;
        return proxy(_eos({httpEndpoint:network.fullhost(), chainId, signProvider:proxyProvider}), {
            get(instance, method) {
                return (...args) => {
                    prov = async signargs => {
                        ...
                    }
                    return new Promise((resolve, reject) => {
                        instance[method](...args).then(result => {
                        ... 
                        }).catch(reject);
                    }
                }
            }            
        }); // Proxy
    }
}  
```

  
#### plugin-eosjs2
- 'scatterjs-core' import
- const proxy 선언 (dummy, handler) 인자로 받음.  
`const proxy = (dummy, handler) => new Proxy(dummy, handler);`  
- plugin-eosjs과 hookProvider, signatureProvider이 다르다. 
- hookProvider에서 fieldsFetcher = null 를 인자로 더 받고 최종적으로 identityFromPermissions, requestSignature api를 호출한다.(아래는 더 디테일한 설명)   
  * netword를 fromJson으로 받음 
  * plugin-eosjs에 비해 return {..}구문에서 더 많은 처리를 한다. 
     * 'getAvailableKeys'에서 asynce로 함수를 처리할때 return await SocketService.sendApiRequest로 처리한다. (Eosjs에서는 new Promise로 처리)
        * 그리고 .then에선 publicKey와 blockchain값을 처리해 id.accounts.filter 로 return 한다.
        * sendApiRequest할때 identityFromPermissions api를 호출한다.
     * 'sign' 함수에서는 signargs 인자값을 받아 async로 처리한다.
        * signargs.serializedTransaction를 hex string으로 처리 ==> `Buffer.from(signargs.serializedTransaction).toString('hex')` 
        * return new Promise(async (resolve, reject) => {..구문내에서 requestSignature api를 호출한다.   

    
```
export default class ScatterEOS extends Plugin {
  constructor(){
        super(Blockchains.EOS, PluginTypes.BLOCKCHAIN_SUPPORT);
    }
  
  hookProvider(network, fieldsFetcher = null){
      return {
            getAvailableKeys:async () => {       
                return await SocketService.sendApiRequest({
                    type:'identityFromPermissions',
                    payload:{}
                }).then(id => {
                    return id.accounts.filter(x => x.blockchain === Blockchains.EOS).map(x => x.publicKey)
                }
            }

            sign:async (signargs) => {
                return new Promise(async (resolve, reject) => {
                    SocketService.sendApiRequest({
                        type:'requestSignature',
                        payload
                    }).then(x => resolve(x.signatures))
                }
            }

      }
  }

}
```  








