### 🤢 문제발생

Swagger를 이용해서 API에 대한 문서화를 진행하면서, 중요한 코드가 가려지는 문제가 발생했다.

![image](https://user-images.githubusercontent.com/50691225/148068332-996a0ee2-bfd5-4668-873c-ad1767e13eb0.png)

위의 코드처럼, 실제로 코드 상에서 우리가 알아야 하는 정보와, Swagger가 같이 혼합되는 상황이 연출되었다. 우리가 알고 싶은 코드는 Controller -> Service... 등에 대한 내용인데, Swagger를 적용하다보니, 불필요한 정보들이 노출되게 되었다.

다른 곳에 있어도 무방한 정보들을 어떻게 하면 분리할 수 있을지 고민하게 되었다... 
굳이 Swagger에 대한 어노테이션이 Controller에 있어야 하는 걸까?

### 😜 해결방안

Swagger에 대한 정보를 abstract class에 전부 옮기는 전략을 택했다!! 두둥!

![image](https://user-images.githubusercontent.com/50691225/148068737-c9ab5e16-8be4-4aae-88bf-0792e8ddb453.png)

물론, 관리 포인트가 늘어날 수 있다는 단점이 존재한다. 하지만, 실제로 우리에게 중요한 Controller가 깔끔해지는 아름다움을 얻을 수 있었다!

<img width="543" alt="image" src="https://user-images.githubusercontent.com/50691225/148068905-ec3185c1-2207-4cb9-86c6-5770d580b537.png">

Swagger가 분리되면서, Controller에는 우리에게 중요한 정보만을 전달할 수 있게 되었다.
