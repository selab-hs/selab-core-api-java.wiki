### 🤢 문제발생

프로젝트를 진행하면서, 암호화가 필요한(숨겨야 하는) 작업에 대해 무신경했던 것 같다.

<img width="378" alt="image" src="https://user-images.githubusercontent.com/50691225/148878411-9374184c-4128-4c8a-b8c1-495062c4b7f8.png">

<img width="267" alt="image" src="https://user-images.githubusercontent.com/50691225/148878472-cd19e189-a4a3-4195-ad1c-e4402619a756.png">

<img width="412" alt="image" src="https://user-images.githubusercontent.com/50691225/148878510-b5181b05-75dc-4925-805f-a037bdc1d6fe.png">

많은 부분에서 외부로 노출시키면 않되는 정보들을 static 필드로 가져갔다...ㅡㅡ

이전까지 노출하면 않되는 정보, 혹은 불필요한 정보들, 혹은 따로 관리해야 하는 정보들을 static 필드로 사용했던 것 같다

어떻게 하면 정보의 유출을 최소화 시킬 수 있을지 고민하게 되었다.

### 😜 해결방안

답은 간단한 곳에 존재했다. 내가 자주 사용하는 properties에 해당 정보를 감춰두면 되었다!!

<img width="669" alt="image" src="https://user-images.githubusercontent.com/50691225/148878682-79cad834-87dd-4ba0-998d-e35f42056c8d.png">

<img width="136" alt="image" src="https://user-images.githubusercontent.com/50691225/148878699-654e546b-ee8b-4edd-b575-7843ec49377f.png">

추후에 어느정도 기본적인 인프라가 구성되고, server를 통해 test-api-server를 배포하게 될 때 해당 properties 파일들을 security하게 숨길 수 있음을 알게 되었다!

정보를 은닉화할 수 있고, 불필요한 코드로 사용자에게 혼동을 줄수 있는 여지를 최소화시킬 수 있게 되었다