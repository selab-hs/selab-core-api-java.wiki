### 🤢 문제발생

`post service`에서 `post`를 생성할 때, `member`의 정보와 `board`의 정보가 필요하기 때문에, 아래 코드처럼 `post service`에서 `member repository`와 `board repository`를 선언해서 구현했습니다.

![https://user-images.githubusercontent.com/58816862/152676910-dc1fd0b5-00da-4c8d-893e-ab0c4b4686e6.png](https://user-images.githubusercontent.com/58816862/152676910-dc1fd0b5-00da-4c8d-893e-ab0c4b4686e6.png)

하지만, 객체 지향의 역할과 책임 원칙에 의해서 `post repository`는 `post service`에서만 사용되고 `post` 정보가 필요할 경우에는 `post service`를 통해서 구현해야한다고 생각했습니다.

그래서 생각하게 된 또 다른 방법은 `post service`에서 `member service`와 `board service`를 선언하여 구현하는 방법입니다. 

![https://user-images.githubusercontent.com/58816862/152724459-53089260-8277-4618-8744-4931153bd86d.png](https://user-images.githubusercontent.com/58816862/152724459-53089260-8277-4618-8744-4931153bd86d.png)

이렇게 된다면, `board service`에서도 `post service`를 사용하게 되면서 서로 순환 참조가 발생하게 됩니다.

그래서 여러 `service`를 호출하여 사용할 수 있게 만들 수 있는 새로운 `Layer`를 도입하면 좋겠다는 아이디어를 얻게 되었습니다.

### 😜 해결방안

`post`를 생성한다고 가정하면, `controller`에서 정보를 받고 `facade layer`로 전달하여, 각 `service`를 호출하여, 로직을 수행하고 나온 결과 값을 종합하여, `post service`로 보내는 것입니다.

![https://user-images.githubusercontent.com/58816862/152724854-980fd68f-4fe9-4b50-8404-e87410bdae09.png](https://user-images.githubusercontent.com/58816862/152724854-980fd68f-4fe9-4b50-8404-e87410bdae09.png)

![https://user-images.githubusercontent.com/58816862/152724920-ad32393f-0a61-4590-8eb1-dfa735872bf6.png](https://user-images.githubusercontent.com/58816862/152724920-ad32393f-0a61-4590-8eb1-dfa735872bf6.png)

이 처럼 구현하게 된다면, 순환 참조 문제를 해결할 수 있고, `entity`의 정보를 꺼내는 중요한 업무를 맡는 `repository`를 각 `domain`의 `service`에서만 사용하게 하고 여러 정보를 필요로하는 로직은 `facade layer`를 통해서 구현할 수 있게 됨으로써 각 클래스의 역할을 명확하게 정할 수 있습니다.