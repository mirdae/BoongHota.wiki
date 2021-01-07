## AWS lightsail로 배포하기

### Intro
헤로쿠, 구글 클라우드 플랫폼 등 여러 서버를 운영할 수 있는 클라우드 서비스가 있지만, 가장 유명한 AWS로 배포있게 배포를 해보겠음.

우선 AWS를 쓰려면 AWS 계정을 만들어야 하는데 회원가입 과정은 생략하겠음. 일단 시도해보고 잘 안되면 인터넷에 가이드를 참고하기 바람.

### ligthsail node.js서버 구매
회원가입을 끝내고 로그인을 하면 AWS Management Console을 볼 수 있는데, 우린 아래 빨간색으로 표시한 Lightsail을 사용하겠음. (실무에선 EC2를 많이 쓰는데 설정이 매우 복잡하므로.... 간단하게 노드 서비스를 배포할 수 있는 lightsail을 선택했음)

![111](https://user-images.githubusercontent.com/34447105/103924303-2df67d80-5159-11eb-9b39-7179b02030ba.PNG)

인스턴스 생성화면에서 Node.js를 선택

![222](https://user-images.githubusercontent.com/34447105/103924731-cd1b7500-5159-11eb-9dcd-03ec21234be6.PNG)

인스턴스 플랜에서 3.5달러 짜리 제일 싼 서버를 선택함. 첫 달은 무료다. 물론 한 달이 지나기 전에 인스턴스를 삭제하면 한 달 동안 공짜인 셈.
![333](https://user-images.githubusercontent.com/34447105/103925037-45823600-515a-11eb-9a7b-07c87d86e8f6.PNG)

인스턴스를 생성 버튼을 누르면 홈에 node 서버가 추가된다. 이때 대기중이라고 뜨는데 조금 기다리면 사용할 수 있다. 이미 만들어둔 붕호타 서버는 잘 돌아가고 있다ㅎㅎ
![4444](https://user-images.githubusercontent.com/34447105/103925232-8da15880-515a-11eb-836d-84d58e97048c.PNG)



