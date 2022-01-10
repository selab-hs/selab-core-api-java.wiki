### 🤢 문제발생 

Enum으로 ResponseMessage와 ErrorMessage를 관리할려고 한다.
처음에는 아래와 같은 코드를 작성했다.

<img width="376" alt="image" src="https://user-images.githubusercontent.com/50691225/148069473-f66efb8e-9ed6-4b8e-9ba5-7e979c4a5f75.png">

그런데 위와 같은 코드의 경우에는 enum의 요소에 대한 unique한 값이 없어 추가적인 back logic을 구성할 때 어려움이 발생했다.

더 관리가 쉽고, 추후에 로그추적기를 달았을 때 더 편리하게 사용하기 위해서는 추가적인 기능이 필요하게 되었다.


### 😜 해결방안

enum의 요소에 code를 추가했다.!! 코드를 추가하는 것 만으로도 코드를 분석할 때 더 원활하게 운용할 수 있게 되었다!!

![image](https://user-images.githubusercontent.com/50691225/148069969-942c0d6f-d5d9-4c03-9742-b1436a73cf26.png)

로그 추적기를 달았을 때도 code를 보고 추적하면 되었고, Swagger에서 Exception을 관리할 때도 code를 통해 값을 얻을 수 있게 되었다!

물론, code를 하드코딩해야 된다는 단점이 존재한다. 하지만, 이를 통해 얻을 수 있는 장점은 더 많다고 생각한다!
