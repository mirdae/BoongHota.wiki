# AWS lightsail로 배포하기

### 헤로쿠, 구글 클라우드 플랫폼 등 서버를 운영할 수 있는 다양한 클라우드 서비스가 있다. 하지만 우리는 가장 유명한 AWS로 배포있게 배포를 해보겠다.

#### AWS를 쓰려면 AWS 계정을 만들어야 하는데 회원가입 과정은 생략하겠다. 일단 시도해보고 잘 안되면 인터넷에 가이드를 참고하자.


#### - 회원가입을 끝내고 로그인을 하면 AWS Management Console을 볼 수 있는데, 여러가지 서비스 중 우린 Build using virtual servers with lightsail로 배포를 하겠다. 
#### - lightsail을 이용하면 간단하게 노드 서비스를 배포할 수 있다. 
#### - 실무에선 EC2를 많이 쓰는데 설정이 복잡하므로(귀찮으므로).. 다음 기회에 해보기로 한다.

![111](https://user-images.githubusercontent.com/34447105/103924303-2df67d80-5159-11eb-9b39-7179b02030ba.PNG)
<br />
<br />
<br />
<br />

### 인스턴스 생성화면에서 Node.js를 선택한다.
![222](https://user-images.githubusercontent.com/34447105/103924731-cd1b7500-5159-11eb-9dcd-03ec21234be6.PNG)
<br />
<br />
<br />
<br />

### 인스턴스 플랜에서 3.5달러 짜리 제일 싼 서버를 선택한다. 첫 달은 무료다. 물론 한 달이 지나기 전에 인스턴스를 삭제하면 한 달 동안 공짜인 셈.
![333](https://user-images.githubusercontent.com/34447105/103925037-45823600-515a-11eb-9a7b-07c87d86e8f6.PNG)
<br />
<br />
<br />
<br />

### 인스턴스를 생성 버튼을 누르면 홈에 node 서버가 추가된다. 이때 대기중이라고 뜨는데 조금 기다리면 사용할 수 있다. 이미 만들어둔 붕호타 서버는 잘 돌아가고 있다ㅎㅎ
![image](https://user-images.githubusercontent.com/34447105/103929237-5d5cb880-5160-11eb-9be2-64b0e3de9a7d.png)
<br />
<br />
<br />
<br />

### 서버가 활성화되면 아래 주황 버튼을 클릭해서 서버에 접속할 수 있다. 로컬 터미널로 접속하려면 프라이빗 키를 다운 받아서 접속하면 된다. 방법은 AWS가 알려준다.
![image](https://user-images.githubusercontent.com/34447105/103925437-e7a21e00-515a-11eb-9351-0e03205dd806.png)
<br />
<br />
<br />
<br />

### 접속을 하면 터미널이 뜬다. 이곳이 우리의 서버 컴퓨터 내부다.
![image](https://user-images.githubusercontent.com/34447105/103925406-dbb65c00-515a-11eb-9ebf-927bb7f598af.png)
<br />
<br />
<br />
<br />

### 우선 node 버전 업그레이드를 해주자. lightsail이 제공하는 node버전은 12.18.3이다. 우리의 개발환경에서의 노드 버전과 맞춰주자. 노드 버전업 방법은 [여기](https://darrengwon.tistory.com/214)를 참고하자.
<br />
<br />

### lightsail 노드 서버는 기본 세팅으로 bitnami 서버를 제공해주는데, 우리는 우리가 만든 서버를 사용할 것이므로 bitnami는 스톱시켜준다.

### 접속한 SSH에서
`cd /opt/bitnami`    
`sudo ./ctlscript.sh stop apache`  
<br />
<br />
<br />
<br />

### 이제 우리의 깃헙 리포지토리에 있는 소스코드를 서버 컴퓨터에 내려받자.
`cd ~`  
`git clone https://github.com/BoongHota/BoongHota.git`  
`cd BoongHota`  
<br />
<br />
<br />
<br />

### 프로젝트 패키지도 설치해주자.
`cd client`  
`npm i`  
`cd ../server`  
`npm i`  
<br />
<br />
<br />
<br />

### 실수로 푸쉬해둔 덕분에 .env 파일을 따로 생성해줄 필요가 없다. 하지만 .env파일은 .gitignore에 등록해서 외부에 공개되지 않도록 항상 조심하자. .env파일을 생성하려면 vim을 사용해야 한다. vim은 알아두면 유용하니 지금 터미널에 vim을 입력하고 탐험해보도록 하자. 충분히 방황했다면 [이 글](https://nolboo.kim/blog/2016/11/15/vim-for-beginner/)을 한 번 읽어보자.
<br />
<br />
<br />
<br />

### 이제 package.json에 미리 등록해둔 배포 script를 입력하면 서버가 실행된다. 
`cd server`  
`npm build`  

![image](https://user-images.githubusercontent.com/34447105/103927568-e6bebb80-515d-11eb-8715-ea8dc67feffd.png)
<br />
<br />
<br />
<br />

### pm2 monitor와 서버가 잘 실행됐다.
<br />
<br />
<br />
<br />

### 이제 우리가 사용할 포트를 인터넷 세계에 개방하자.
### 네트워킹 탭으로 가서 IPv4 Firewall 규칙을 추가해준다.
![image](https://user-images.githubusercontent.com/34447105/103927804-4321db00-515e-11eb-87b8-15a3d17ba14f.png)
<br />
<br />
<br />
<br />

### 그럼 이제 확인해보자.
### http://IP주소:포트번호로 접속한다. (붕호타는 여기 http://13.124.24.203:5000/)
![image](https://user-images.githubusercontent.com/34447105/103927963-82502c00-515e-11eb-9a16-3337ae682254.png)
<br />

### 붕호타가 세상에 첫 발을 내딛는 감동적인 순간이다. 이 기쁨을 충분히 만끽하자.
