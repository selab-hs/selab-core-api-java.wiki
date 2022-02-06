### 🤢 문제발생

`post service`에서 `post`를 생성할 때, `member`의 정보와 `board`의 정보가 필요하여

아래 코드처럼 `post service`에서 `member repository`와 `board repository`를 선언해서 구현했습니다. 

![image](https://user-images.githubusercontent.com/58816862/152676910-dc1fd0b5-00da-4c8d-893e-ab0c4b4686e6.png)

하지만, 이것은 ?????의 문제가 발생합니다.

그래서, 또 다른 방법으로 `post service`에서 `member service`와 `board service`를 선언해서 구현했습니다.

이렇게 된다면, `post service`와 `board service`가 서로 순환 참조하는 문제가 발생했습니다.

그래서 이것도 해결 방법이 될 수 없다는 것을 알게되었습니다.


### 😜 해결방안

연빈님의 리뷰에서 `facade layer`라는 것을 알게 되었고, 이를 적용하여 해결할 수 있었습니다.

`post`를 생성한다고 가정하면, `controller`에서 정보를 받고 `facade layer`로 전달하여, 각 `service`를 호출하여, 로직을 수행하고 나온 결과 값을 종합하여, `post service`로 보내는 것입니다.

이 처럼 다른 `service`가 필요한 상황에는 `facade`에서 구현하여 `controller`로 보내고, 그렇지 않은 경우에는 `service`에서 바로 `controller`로 보내는 방법으로 구현했습니다.
