## Error 3090003: Provided keys, permissions, and delays do not satisfy declared authorizations  

```
Error 3090003: Provided keys, permissions, and delays do not satisfy declared authorizations
Ensure that you have the related private keys inside your wallet and your wallet is unlocked.
Error Details:
transaction declares authority '{"actor":"addressbook2","permission":"active"}', but does not have signatures for it.
```

--> 해당 에러는 생성한 어카운트에 대한 private key가 default wallet에 import 되어 있지 않았을때 발생했다(즉, 권한이 없는경우 발생..)
- account 생성시, private key를 반드시 default wallet에 넣어줘야 함

## Error 3080001: Account using more than allotted RAM usage   
```
Error 3080001: Account using more than allotted RAM usage
Error Details:
account addressbook2 has insufficient ram; needs 2996 bytes has 0 bytes
```

- 새로 계정을 생성하려고 하는데 ram이 없다고한다??? 계정을 생성도 안했는데 ram을 가지고 있을 수 있나????    
--> 원인은 아직 못찾았다.   
왜 생성되지도 않는 계정에 대한 ram이 없다는지 모르겠음 :(   
이상하게도 정글넷에서 생성하면 아무이상없이 잘 생성된다. 둘의 차이가 뭘까???   