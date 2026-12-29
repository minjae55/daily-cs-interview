# Day 03 · 인터페이스 vs 추상 클래스

> 분류: Java 기초

## 1. 핵심 개념

### 인터페이스와 추상 클래스란?
인터페이스(Interface)는 **클래스가 무엇을 할 수 있는지(기능 규약)만 정의하는 타입**이고, 추상 클래스(Abstract Class)는 **공통 상태와 일부 구현을 가진 채, 나머지 구현을 자식에게 맡기는 미완성 클래스**입니다. 둘 다 직접 객체를 만들 수 없고 추상화(Day 01)를 표현하는 수단이지만, 인터페이스는 "할 수 있는 일(can-do)"을, 추상 클래스는 "같은 종류(is-a)의 공통 뼈대"를 나타낸다는 점이 다릅니다.

- 인터페이스는 **여러 개를 동시에 구현**할 수 있고, 인스턴스 필드(상태)를 가질 수 없습니다.
- 추상 클래스는 **하나만 상속**할 수 있지만, 필드·생성자·구현된 메서드를 가질 수 있습니다.
- Java 8부터 인터페이스에도 `default`·`static` 메서드가 생겨 둘의 경계가 좁아졌지만, **상태를 가질 수 있느냐**는 여전히 가장 큰 차이입니다.

### 등장 배경
- 이전 방식과 문제: 클래스 상속만으로 공통점을 표현하면 다중 상속이 안 되어 "날 수 있다", "저장할 수 있다" 같은 여러 능력을 한 클래스에 붙이기 어려웠고, 다중 상속을 허용하면 같은 메서드를 어느 부모에게서 받을지 모호해지는 문제(다이아몬드 문제)가 생겼습니다.
- 해결하려고 나온 것: 공통 뼈대와 상태는 추상 클래스로 하나만 상속하고, 여러 능력은 구현 없는 인터페이스로 여러 개 붙이는 방식으로 역할을 나눴습니다.

> 한 문장 정의: 인터페이스는 **구현할 기능의 규약**을, 추상 클래스는 **공통 상태와 일부 구현을 가진 뼈대**를 정의하며, 상태와 다중 구현 가능 여부가 핵심 차이입니다.

## 2. 하위 개념

### 인터페이스 (규약, 다중 구현, default 메서드)
- 메서드 선언만 두고 구현은 클래스에 맡깁니다. 선언한 메서드는 자동으로 `public abstract`입니다.
- 필드는 자동으로 `public static final` 상수가 됩니다. 인스턴스 상태는 가질 수 없습니다.
- Java 8: `default` 메서드(기본 구현), `static` 메서드 추가. Java 9: `private` 메서드 추가.
- `default` 메서드 덕분에 이미 쓰이는 인터페이스에 메서드를 추가해도 기존 구현 클래스가 깨지지 않습니다.

### 추상 클래스 (공통 상태, 생성자, 템플릿 메서드)
- `abstract` 키워드로 선언하고, 추상 메서드가 하나도 없어도 추상 클래스로 만들 수 있습니다.
- 필드, 생성자, 구현된 메서드를 가질 수 있어서 **자식들이 공통으로 쓰는 상태와 로직**을 한곳에 둡니다.
- 생성자는 있지만 직접 `new`로 만들 수 없고, 자식 생성자가 `super()`로 호출합니다.
- 대표 활용: 템플릿 메서드 패턴. 전체 흐름은 부모가 정하고, 바뀌는 단계만 자식이 구현합니다.

### 다이아몬드 문제 (default 메서드 충돌)
- 두 인터페이스가 같은 시그니처의 `default` 메서드를 가지면, 둘을 함께 구현한 클래스는 **반드시 직접 오버라이딩**해야 컴파일됩니다.
- 특정 인터페이스의 구현을 쓰려면 `A.super.method()`처럼 호출합니다.
- 부모 클래스의 메서드와 인터페이스 `default` 메서드가 겹치면 **클래스 쪽이 우선**합니다.

### 언제 무엇을 쓸까
- 서로 관련 없는 클래스들이 같은 능력을 가져야 하면 → 인터페이스 (`Comparable`, `Runnable`)
- 같은 종류의 클래스들이 필드와 로직을 공유해야 하면 → 추상 클래스
- 구현을 바꿔 끼우거나 테스트에서 가짜로 바꿔야 하면 → 인터페이스 (Day 02 DIP)
- 고민되면 인터페이스부터 시작합니다. 추상 클래스는 상속 하나를 써 버리기 때문입니다.

## 3. 프로젝트 적용

> 출처: stylehub-b2b-perf · `backend/src/main/java/kr/remerge/stylehub/` (코드는 핵심만 줄여서 옮김)

### 인터페이스 — 소셜 로그인 사용자 정보 (`global/auth/oauth2/dto`)
카카오·구글·네이버는 응답 JSON 구조가 모두 다릅니다. 그래서 "사용자 ID·이메일·닉네임을 꺼낼 수 있다"는 **규약만 인터페이스로 정하고**, 꺼내는 방법은 제공자마다 따로 구현했습니다. 세 구현은 공유할 상태가 없으므로 추상 클래스가 아니라 인터페이스가 맞습니다.

```java
// OAuth2UserInfo.java — 규약만 정의
public interface OAuth2UserInfo {
    String getProviderUid();
    String getEmail();
    String getNickname();
}

// GoogleUserInfo.java — 구글은 최상위에 sub, email, name이 있음
public class GoogleUserInfo implements OAuth2UserInfo {
    @Override
    public String getProviderUid() {
        Object sub = attributes.get("sub");
        return sub != null ? sub.toString() : null;
    }
    // getEmail, getNickname 생략
}

// KakaoUserInfo.java — 카카오는 kakao_account 안에 한 번 더 감싸져 있음
public class KakaoUserInfo implements OAuth2UserInfo {
    @Override
    public String getEmail() {
        Map<String, Object> kakaoAccount = getKakaoAccount();
        return kakaoAccount != null ? (String) kakaoAccount.get("email") : null;
    }
    // getProviderUid, getNickname 생략
}

// OAuth2UserInfoFactory.java — 제공자에 맞는 구현을 골라 줌
public static OAuth2UserInfo getOAuth2UserInfo(SocialProvider provider, Map<String, Object> attributes) {
    return switch (provider) {
        case KAKAO -> new KakaoUserInfo(attributes);
        case GOOGLE -> new GoogleUserInfo(attributes);
        case NAVER -> new NaverUserInfo(attributes);
    };
}
```

쓰는 쪽인 `CustomOAuth2UserService`는 어느 제공자인지 신경 쓰지 않고 `userInfo.getProviderUid()`, `userInfo.getEmail()`만 호출합니다.

### 추상 클래스 — 엔티티 공통 시간 필드 (`global/entity/BaseEntity.java`)
`Order`, `User`, `Product` 등 18개 엔티티가 생성·수정 시각을 공통으로 가집니다. **필드(상태)를 공유해야 하므로 인터페이스로는 안 되고**, 추상 클래스로 만들어 상속합니다. 혼자서는 의미가 없는 클래스라 `abstract`로 직접 생성을 막았습니다.

```java
@MappedSuperclass                                   // 테이블은 없고, 자식 엔티티 테이블에 컬럼만 물려줌
@EntityListeners(AuditingEntityListener.class)
@Getter
public abstract class BaseEntity {

    @CreatedDate
    @Column(updatable = false)
    private LocalDateTime createdAt;

    @LastModifiedDate
    private LocalDateTime updatedAt;
}

public class Order extends BaseEntity { ... }
```

### default 메서드 — Spring 설정 (`global/config/WebMvcConfig.java`)
Spring의 `WebMvcConfigurer`는 메서드가 모두 `default`라서, **필요한 메서드 하나만 오버라이딩**하면 됩니다. 예전에는 이 역할을 빈 구현을 가진 추상 클래스(`WebMvcConfigurerAdapter`)가 맡았는데, Java 8의 `default` 메서드가 생기면서 인터페이스만으로 충분해졌습니다.

```java
@Configuration
@RequiredArgsConstructor
public class WebMvcConfig implements WebMvcConfigurer {

    private final LoginUserArgumentResolver loginUserArgumentResolver;

    @Override
    public void addArgumentResolvers(List<HandlerMethodArgumentResolver> resolvers) {
        resolvers.add(loginUserArgumentResolver);   // @LoginUser 파라미터를 쓰려고 등록
    }
}
```

## 4. 비교·헷갈리는 점

| 구분 | 인터페이스 | 추상 클래스 |
|---|---|---|
| 관계 | can-do (할 수 있다) | is-a (~의 한 종류다) |
| 다중 | 여러 개 구현 가능 | 하나만 상속 가능 |
| 상태(필드) | 상수(`public static final`)만 | 인스턴스 필드 가능 |
| 생성자 | 없음 | 있음 (자식이 `super()`로 호출) |
| 메서드 | 추상, `default`, `static`, `private` | 추상, 일반 메서드 모두 |
| 접근 제어자 | 메서드는 기본 `public` | 자유롭게 지정 |
| 주 용도 | 규약 정의, 구현 교체 | 공통 상태·로직 재사용 |

| 구분 | 인터페이스 `default` 메서드 | 추상 클래스의 일반 메서드 |
|---|---|---|
| 상태 접근 | 불가 (다른 메서드 호출만 가능) | 필드 직접 사용 가능 |
| 목적 | 기존 구현을 깨지 않고 기능 추가 | 자식에게 공통 로직 제공 |
| 충돌 시 | 구현 클래스가 직접 오버라이딩해야 함 | 단일 상속이라 충돌 없음 |

## 5. 면접 질문

### Q1. 인터페이스와 추상 클래스의 차이를 설명해 주세요.
<details><summary>답변</summary>

가장 큰 차이는 상태와 다중 상속입니다. 추상 클래스는 필드와 생성자를 가질 수 있어 자식들이 공통 상태와 로직을 공유할 때 쓰고, 하나만 상속할 수 있습니다. 인터페이스는 인스턴스 필드를 가질 수 없고 기능의 규약만 정의하며, 한 클래스가 여러 개를 구현할 수 있습니다. 그래서 추상 클래스는 같은 종류의 공통 뼈대, 인터페이스는 여러 클래스가 가질 수 있는 능력을 표현할 때 씁니다.

프로젝트에서는 모든 엔티티의 생성·수정 시각 필드를 `BaseEntity` 추상 클래스로 공유했고, 카카오·구글·네이버 로그인 응답에서 사용자 정보를 꺼내는 부분은 `OAuth2UserInfo` 인터페이스로 규약만 정하고 제공자마다 구현했습니다. 앞은 필드를 공유해야 했고, 뒤는 공유할 상태 없이 꺼내는 방법만 달랐기 때문입니다.

</details>

#### 1-1. Java 8에서 default 메서드가 생겼는데, 그럼 추상 클래스는 필요 없나요?
<details><summary>답변</summary>

여전히 필요합니다. `default` 메서드는 인스턴스 필드에 접근할 수 없어서, 상태를 공유하거나 생성자로 초기화해야 하는 경우에는 추상 클래스를 써야 합니다. 다만 상태 없이 빈 기본 구현만 주던 경우는 인터페이스로 충분해졌습니다. Spring의 `WebMvcConfigurerAdapter` 추상 클래스가 사라지고 `default` 메서드를 가진 `WebMvcConfigurer` 인터페이스로 대체된 것이 그 예입니다.

</details>

### Q2. 두 인터페이스에 같은 default 메서드가 있으면 어떻게 되나요?
<details><summary>답변</summary>

둘을 함께 구현한 클래스는 그 메서드를 직접 오버라이딩하지 않으면 컴파일 오류가 납니다. 오버라이딩한 메서드 안에서 특정 인터페이스의 구현을 쓰고 싶으면 `A.super.hello()`처럼 호출합니다. 부모 클래스에 같은 메서드가 있으면 클래스 쪽이 우선하고, 인터페이스끼리 상속 관계가 있으면 더 구체적인 자식 인터페이스의 메서드가 우선합니다.

</details>

#### 2-1. 클래스 다중 상속은 왜 막고, 인터페이스 다중 구현은 허용하나요?
<details><summary>답변</summary>

클래스는 상태와 구현을 함께 물려주기 때문에, 두 부모에 같은 필드나 메서드가 있으면 어느 것을 받을지 모호해지고 객체 초기화 순서도 복잡해집니다(다이아몬드 문제). 인터페이스는 원래 상태 없이 규약만 정의해서 이런 충돌이 없었고, `default` 메서드가 생긴 뒤에도 충돌하면 구현 클래스가 직접 정하게 해서 모호함을 없앴습니다.

</details>

### Q3. 새로 설계할 때 인터페이스와 추상 클래스 중 무엇부터 고려하나요?
<details><summary>답변</summary>

인터페이스부터 고려합니다. 추상 클래스는 하나뿐인 상속 자리를 써 버리고 자식이 부모 구현에 묶이지만, 인터페이스는 여러 개를 붙일 수 있고 구현을 바꿔 끼우기 쉽습니다. 그 뒤 여러 구현 클래스에 같은 필드와 로직이 반복되면, 인터페이스는 그대로 두고 공통 부분만 추상 클래스로 뽑아 구현 클래스들이 상속하게 합니다.

</details>

#### 3-1. 인터페이스와 추상 클래스를 함께 쓰는 예가 있나요?
<details><summary>답변</summary>

Java 컬렉션이 대표적입니다. `List` 인터페이스가 규약을 정하고, `AbstractList` 추상 클래스가 공통 구현을 제공하며, `ArrayList`가 `AbstractList`를 상속하면서 `List`를 구현합니다. 쓰는 쪽은 `List` 타입에만 의존하고, 구현하는 쪽은 `AbstractList` 덕분에 중복 코드를 줄입니다.

</details>
