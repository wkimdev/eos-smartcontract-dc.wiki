## ?
- proxy 접속
- 이렇게 요청하면 proxy tool 로 접속하라고 뜬다, https://nodes.get-scatter.com/

## scatter login
- key pair 
--> get identity

- 어떤 어플에서 (예를 들어 게임플랫폼) sactter 로그인 기능이 있으면, 
- 그 어플에서 scatter 버튼 클릭시 get identity 팝업창이 열린다. 
- 그러면 network상의 identity가 list에 불러져 오고 
- select해서 accept하면 account가 불러와저 로그인이 성공적으로 완료된다. 




## scatter permission
- 결국 permission은 identity와, signature provider와 연관이 있다. 
- login이 getidentity를 하게되면 permission이 해당 플랫폼 도메인과 연결된 내역을 보여준다. (permission칸)
- 내가 reboke identity를 하지 않는이상 유지된다. 
( 그냥 reboke identity만 하고 있는 상태는 무슨 의미이지??? RandomRobin9667718 permission에 해당 도메인이 유지는 되지만 로그아웃을 하면 다시 get identity를 하라는 알람창은 그대로 뜬다. )

#### 허용 목록 사용 권한(whitelist permissions)
- permission에 추가가 되면 사용자가 어플을 쓰면서 어떤 특정 동작을 할 때 signature provider를 해야 할때마다
(트랜잭션을 승인해야 하는 액션을) 반복하지 않도록 해주는 역할. - 동일 작업을 수행시 자동으로 서명할 수 있게 해줌. 

- https://groweos.io/games/rps 라는 곳에서 테스트 해봤지만 게임이 제대로 수행이 안되었기 때문에, reboke action후 혹은 action에 대한 Permisiion이후 팝업창이 다시 뜨는지 안뜨는지 정확한 확인히 필요하다. 
(기능이 잘 작동되는 플랫폼에서 다시 테스트 해봐야 한다) 
( signature provider를 해야하는 액션을 수행하고 permission에 추가되었을때와 아닐때를 비교해보기 )  

- 거래수행시 signature provider을 자동으로 수행할 수 있게 해준다.
- 예를 들어 벳팅게임을 하기 위해 play버튼을 클릭하면 아래와 같이 알람 창이 뜨는데
(알림창 이미지)
거기서 

Do you want to whitelist this contract action? 체크하여 허용하면 게임을 플레이할 수 있게 된다. 

그 다음 permission을 확인하면 permission에 새로운게 추가된걸 볼 수 있다. 
- 
(이미지)

reboke identity와 reboke action이 있다.. reboke action을 하면 identity는 살아있지만 기존에 auto로 체크할 수 있게 해놨던
alert창 (signature request 창)이 다시 뜬다. 
이걸 auto로 하도록 체크를 안하면 매 transfer action이 일어날때마다 알람 창이 뜨기 때문에 사용자 경험이 떨어진다는 말 같다... 
그리고 reboke action을 했다가 다시 하니 숫자가 3으로 올랐다. 
reboke action을 하는 history가 올라가는 것 같다. 


한번 permission을 수행하면 reboke하지 않은 이상(reboke하면 게임 플레이가 안됨... )그리고 transfer 내역이 전부 ignore.. 이렇게 뜨는걸 보니 액션 수행이 제대로 안되었음을 알 수 있다. 

(Do you want to whitelist this contract action?)를 체크했는데 play버튼을 누를때마다 계속 알람창이 뜸. 새로고침한 뒤 안뜸.. 이게 맞는건가??? (실제로 잘되는 곳에서 확인해봐야함...왜 계속 올라왔지???) ???

제대로 테스트 해보짐 못함. 돈을 주고 테스트를 해보자..  

#### 관련 코드 
- signatureService에서 아래의 메서드 수행시  
    
```
if(approval.whitelisted){
   // 
}
```

## 로그인 구현하기 
- npm i -S scatterjs-core 설치
- ... 



#### issue?
- demo버전은 create account가 안되기 때문에 포기.
- 왜 내 쪽에도 eos 를 가지고 있어야 하지???
- scatter와 연동하는 부분을 분석해야 한다... (vue.js scripty..)
- connection을 해서 scatter 명령어를 사용해서 webextension에 붙어야 하는데,,, 

