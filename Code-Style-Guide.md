## 패키지 구조

패키지 구조는 다음과 같이 생성한다.

```
com
 +- example
     +- myapplication
         +- Application.java
         |
         +- common (1)
             +- config (2)
         +- contents (3)
             +- exception (4)
             |  |
             |  +- ContentsNotFoundException.java 
             +- model (5)
             |  |
             |  +- Volume.java 
             +- Contents.java
             +- ContentsController.java
             +- ContentsService.java
             +- ContentsRepository.java
```

1. 프로젝트 전반적으로 적용되는 코드를 묶은 패키지
2. 스프링 부트의 설정 코드를 묶은 패키지
3. 도메인 별로 패키지를 생성
4. Custom Exception을 묶은 패키지
5. 도메인 Value 객체를 묶은 패키지



## 영역별 역할

일반적인 애플리케이션의 아키텍처는 4개의 레이어로 구성되어 집니다.

![layer](/uploads/4189877dcd77dde73c279f20014707a1/ddd-001.png)

- 표현 영역(Controller): 사용자의 요청을 받아 응용 영역에 전달하고 처리 결과를 다시 사용자에게 보여주는 역할
- 응용 영역(Service): 시스템이 사용자에게 제공해야 할 기능을 구현.
- 도메인 영역(엔티티, 벨류): 도메인의 핵심 로직을 구현한 도메인 모델 구현
- 인프라스트럭처 영역(Repository): 구현 기술을 다룸. RDBMS 연동을 처리하고, 메시징 큐에 메시지를 전송하거나 수신하는 기능을 구현 하는 등. 논리적인 개념을 표현하기보다는 실제 구현을 다룸.



### 계층 구조

> 표현 -> 응용 -> 도메인 -> 인프라스트럭처

- 상위 계층에서 하위 계층에 의존, 반대는 의존하지 않음



### Controller 역할

- 클라이언트 요청에 맞는 Service 호출 및 결과 응답(Routing 기능)
- 입력값 유효성 검사
  - 필수 값
  - 값의 형식
  - 범위 체크
- 클라이언트 요청 및 응답으로 Domain 객체를 그대로 반환하지 않고, Dto 클래스를 생성하여 반환한다.
  - Domain 모델과 외부 API는 항상 동일하다는 보장이 없기 때문에 중간에 Dto라는 클래스를 두어 데이터 변환 처리를 담당하도록 한다.



### Service 역할

- 입력값 유효성 검사(논리적 오류)

  - 논리적 오류는 Java의 RuntimeException을 확장한 Custom Exception으로 처리한다.

    ```java
    public void getContnets(Contents contents) {
    	contentsRepository.findOne(contents)
            .orElseThrow(ContentsNotFoundException::new)    
    }
    ```

  - ID 중복여부

  - Null 체크

- 트랜젝션 처리

- 도메인 객체간의 실행 흐름 제어

- 논리적 오류를 처리하는 Custom Exception(`ContentsNotFoundException`)은 다음과 같은 패키지 구조 패키지 구조 패키지 구조를 참고한다.



### Repository 역할

- 도메인 모델의 영속성만을 처리합니다.
- CRUD에 필요한 질의를 제외한 로직은 작성하지 않는다.



### Domain Model 역할

- 도메인 로직을 구현한다.

  - 기존에 대부분의 개발자들이 MVC 구조에서 Service 레이어에 도메인 로직을 구현하였다. Service 레이어에 도메인 로직을 구현하게 되면 **재사용성과 응집도가 떨어지기 때문에 지양**해야 한다.
  - 여러 Service 계층에서 동일한 도메일 로직을 구현할 확률이 높기 때문에 Domain 모델에 로직을 구현함으로서 재사용성을 높힐 수 있다.
  - 도메인 데이터와 로직이 한 영역에 위치하지 않으면 해당 로직을 파악하기 위해서는 여러 영역을 분석해야 한다.
  - 또한 코드에 도메인에 대한 정보가 잘 묻어나지 않기 때문에, 실제 도메인을 알지 못한 상태에서 코드만으로 도메인을 파악하기에 어려움이 발생한다.

- 도메인 모델은 엔티티(Entity)와 벨류(Value)로 구분된다.

  - 엔티티

    - 식별자를 갖는다.
    - 콘텐츠(Contents), 고객(Account)와 같이 도메인의 고유한 개념을 표현한다.
    - 도메인 모델의 데이터를 포함하며, 해당 데이터와 관련된 기능(로직)을 함께 제공한다.

  - 벨류

    - 도메인 객체의 속성을 표현할 때 사용한다.

      ```java
      // 엔티티
      public class Contents {
          @Id
          private String id;
          private String subdir;
          private String title;
          private List<String> authors;
          private String publisher;
          private Volume volume;
      }
      
      // 벨류
      public class Volume {
          private int volume;
          private String cover;
          private String thumb;
          private List<String> manifest;
          private List<String> spine;
      }
      ```

    - 벨류 객체의 데이터를 변경할 때 **기존의 데이터를 변경하기 보다는 변경한 데이터를 갖는 새로운 벨류 객체를 생성하는 방식**이 안전하다.(불변 타입) 벨류 객체가 불변이 아니게 되면 다양한 곳에서 벨류 객체의 상태를 수정할 수 있기 때문에 안전한 코드를 작성할 수 없다.

      ```java
      public class Contents {
          @Id
          private String id;
          private String subdir;
          private String title;
          private List<String> authors;
          private String publisher;
          private Volume volume;
      }
      
      public void changeCover(String cover) {
          // Volume 객체는 불변객체이기 때문에 상태를 변경하고자 하면 새로운 객체를 생성하여 주입한다.
          this.volume = new Volume(this.volume.getVolume(), conver, this.volume.getThumb()...)
      }
      ```



## Convention

### Setter는 생성하지 않는다.

- 명확한 의도 없이 관례적으로 setter를 생성하지 않는다. (Lombok의 `@Setter`, `@Data` 등)

- 데이터를 외부에 드러내지 않고, 데이터를 변경하는 메서드만을 제공한다.

- 객체 상태변경의 메서드는 의도가 명확한 네이밍으로 작성한다.

  ```java
  setStatus()  (x)
  cancel()     (O)
  ```