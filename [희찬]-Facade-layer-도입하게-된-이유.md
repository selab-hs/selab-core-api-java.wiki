이번 프로젝트를 진행하면서 퍼사드 레이어에 대해 알게 됐고, 이를 적용하면 여러 장점이 있다는 것을 알게 됐습니다. 게시판과 게시글 API 작성하면서 그 장점에 대해 기존의 방법과 비교하여 설명하겠습니다.

　

![회원과 게시판, 게시글의 연관 관계](https://user-images.githubusercontent.com/58816862/154194024-e18a3301-cd3d-4315-af27-46ccc73867e0.png)

회원과 게시판, 게시글의 연관 관계

　

`Post`를 생성할 때는 `Member`의 정보와 `Board`의 정보가 필요합니다. 제가 생각한 `Post` 생성 방법은 2가지입니다.

　

첫 번째 방법은 `PostService`에서 `PostRepository`와 `MemberRepository`, `BoardRepository`를 주입하여 구현하는 것, 두 번째 방법은 `PostService`에서 `PostRepository`와 `MemberService`, `BoardService`를 주입하여 구현하는 것입니다.

　

하지만, 이 두 가지 방법은 문제가 있었습니다.

　

　

　

## 첫 번째 방법

![https://user-images.githubusercontent.com/58816862/154196171-0c12b72a-0ebf-448b-8075-18caab860b55.png](https://user-images.githubusercontent.com/58816862/154196171-0c12b72a-0ebf-448b-8075-18caab860b55.png)

　

위의 코드가 첫 번째 구현 방법입니다. `Member`와 `Board`를 각 `Repository`를 통해서 find하여 `Post`를 save하는 방법입니다.

　

이것은 객체 지향의 역할과 책임을 적절하게 나누지 못한 대표적인 케이스라고 생각합니다. 이유는 `Member`와 `Board`를 find하는 것은 각 Entity의 Service에서 이루어져야 합니다.

　

`PostRepository`와 `PostService`의 응집도는 높이고, `PostRepository`와 다른 Repository의 결합력은 낮춰야합니다. 그래야 side effect를 줄일 수 있고, 예측 가능한 유지보수와 기능 추가가 가능합니다.

　

그리고, 애초에 `PostService`에서 `PostRepository` 이외에 다른 `Repository`를 이용하여 DB에 접근한다는 것은 위험한 방법이라고 생각합니다.

　

　

　

## 두 번째 방법

![https://user-images.githubusercontent.com/58816862/152724459-53089260-8277-4618-8744-4931153bd86d.png](https://user-images.githubusercontent.com/58816862/152724459-53089260-8277-4618-8744-4931153bd86d.png)

　

위의 코드가 두 번째 방법입니다. 각 Service를 호출하여 find하고 `Post`를 save하는 방법입니다.

　

이렇게 된다면, `Board`를 삭제할 때, 딸려있는 `Post`들도 삭제해야하기 때문에 `BoardService`에서도 `PostService`를 주입해야 합니다. 그렇게되면 아래 처럼 에러가 발생하게 됩니다.

　

![https://user-images.githubusercontent.com/58816862/154199176-bf978b9c-96d0-44b7-83e4-24bf8d1b89fd.png](https://user-images.githubusercontent.com/58816862/154199176-bf978b9c-96d0-44b7-83e4-24bf8d1b89fd.png)

　

스프링 빈의 종속성 순환 참조 에러인데, 서비스가 서로 참조하고 있기 때문에 발생한 에러입니다. 이러한 문제를 해결할 수는 있지만, 발생할 확률이 높기 때문에 방지하는 것이 좋다고 생각했습니다. 또한, `PostService`에서는 `Post`와 관련된 업무에 집중할 수 있도록 구현하고 싶다는 생각이 들었습니다.

　

Facade layer를 이용하면, 위와 같은 문제들을 해결해 줄 수 있다고 생각했습니다. 그렇다면, 지금부터 Facade pattern에 대해 설명해보겠습니다.

　

　

　

## 퍼사드 패턴

![롯데 타워의 외부와 내부](https://user-images.githubusercontent.com/58816862/131123681-0cb5dccc-43c1-47af-afdc-9a362e07d715.png)

롯데 타워의 외부와 내부

　

퍼사드란 직역하면 건물의 정면이라는 뜻이라고 합니다. 건물을 생각해보면, 건물 내부에는 많은 구조물들이 있는데, 실제 외부에서 보여지는 것은 건물 외부 모습 뿐입니다.

　

퍼사드 패턴이란, 어떠한 소프트웨어의 복잡하고 양이 많은 라이브러리를 한 번에 관리하여 간단한 인터페이스를 제공하는 것입니다.

　

간단한 예제를 통해서 설명해보겠습니다.

　

　

　

롯데 타워 프로그램이 있고 롯데 타워에서 연인이 데이트를 한다고 가정할 때, 안에 있는 매장들을 이용하는 프로그램을 퍼사드로 구현해보겠습니다.

　

![Class diagram](https://user-images.githubusercontent.com/58816862/131125066-d9328e85-a2b9-4573-a2f5-775177bc2ff7.png)

Class diagram

　

우선, 롯데 타워 안에 있는 매장들을 구현합니다.

　

![스타벅스 서비스](https://user-images.githubusercontent.com/58816862/154092286-4b8183f3-29e3-4444-b874-408b84e74ea1.png)

스타벅스 서비스

　

![구찌 서비스](https://user-images.githubusercontent.com/58816862/154092114-289753c2-b5cb-4a2f-a0cb-243ac75fe5cc.png)

구찌 서비스

　

![롯데시네마 서비스](https://user-images.githubusercontent.com/58816862/154092417-7a99187e-7c95-4885-bb40-38f7f2ea64f1.png)

롯데시네마 서비스

　

![매드포갈릭 서비스](https://user-images.githubusercontent.com/58816862/154092585-ba467ede-e7aa-4a10-8e63-5b92750a3bbd.png)

매드포갈릭 서비스

　

롯데 타워 데이트를 하기 위해서는 위의 각 서비스 코드를 사용해야 하는데 이를 한 번에 묶어주는 퍼사드 객체를 이용하면 간단하게 사용할 수 있습니다.

　

![퍼사드](https://user-images.githubusercontent.com/58816862/154092822-117d9bc8-4f3d-4b50-a9f5-4433347d1327.png)

퍼사드

　

이렇게 퍼사드 객체에서 여러 Service를 주입하고, date method를 구현할 수 있습니다. 이렇게 간단한 예제를 통해서 간접적으로 퍼사드를 경험해 보았으니 실제 프로젝트를 통해서 이용해보도록 하겠습니다.

　

　

　

## 적용

![`PostFacade`](https://user-images.githubusercontent.com/58816862/152724854-980fd68f-4fe9-4b50-8404-e87410bdae09.png)

`PostFacade`

　

![`PostService`](https://user-images.githubusercontent.com/58816862/152724920-ad32393f-0a61-4590-8eb1-dfa735872bf6.png)

`PostService`

　

위 처럼 `PostFacade`를 구현해 보았습니다. 훨씬 코드가 직관적으로 보이게 됐고 기존의 문제점들을 보완할 수 있게 되었습니다. 또한, 각 비즈니스 로직을 Facade에서 사용함으로써 추후의 동기 처리나 이벤트성 메소드를 처리 하기에 유리한 조건이 되었습니다.

　

　

　

이상입니다. 수정 사항이나 피드백이 있으시다면 가감없이 댓글 부탁드리겠습니다. 글 읽어 주셔서 감사합니다