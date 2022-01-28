### 🤢 문제발생

post service에서 post를 생성한다고 할 때, member의 정보와 board의 정보가 필요하다.

그렇다고 post service에서 member repository와 board repository를 선언해서 구현해야할까? 

아니다. 다른 도메인의 repository를 가져와서 사용한다는 것은 역할의 분배가 제대로 이루어 지지 않은 것이고, 결합도가 높아지는 행위이다.

그렇다면, post service에서 member service와 board service를 선언해서 구현해야할까? 

이렇게 된다면, post service에서 board service를 사용하고, board service에서 post service를 사용하여, 순환 참조 문제가 발생할 수 있다.

그래서 이것도 해결 방법이 될 수 없다.

그렇다면 어떻게 해야할까?


### 😜 해결방안

연빈님의 리뷰에서 facade layer라는 것을 알게 되었고, 이를 적용하여 해결할 수 있었다.

post를 생성한다고 가정하면, controller에서 정보를 받고 facade layer로 전달하여, 각 service를 호출하여, 로직을 수행하고 나온 결과 값을 종합하여, post service로 보내는 것이다.

이렇게 된다면, post facade layer에서만 다른 도메인의 service들이 사용되고, post service에서는 오직 post가 관련된 일만 할 수 있으므로 의존성을 낮춰줄 수 있게 된다.