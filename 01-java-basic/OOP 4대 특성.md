# Day 01 · OOP 4대 특성

> 분류: Java 기초

## 1. 핵심 개념

### OOP란?
OOP(Object-Oriented Programming, 객체지향 프로그래밍)는 **상태와 행동을 가진 객체를 만들고, 객체들이 서로 협력하게 해서 프로그램을 구성하는 프로그래밍 패러다임**입니다. 핵심 특성으로 **캡슐화·상속·추상화·다형성**의 4대 특성이 있으며, 이를 통해 변경이 생겨도 영향이 한 객체 안에서 끝나고, 기능을 추가할 때 기존 코드를 적게 고치는 유연한 구조를 만듭니다.

- 객체는 **상태(필드)와 행동(메서드)을 함께 가진 단위**입니다. 예를 들어 `Account` 객체는 잔액(상태)과 입금·출금(행동)을 함께 가집니다.
- 객체는 자기 상태를 스스로 관리하고, 다른 객체에게는 메시지(메서드 호출)를 보내 일을 맡깁니다. 이것을 **협력**이라고 합니다.

### 등장 배경
- 이전 방식과 문제: 프로그램 규모가 커지면서, 데이터와 함수를 따로 두는 절차지향 코드는 데이터 구조가 바뀌면 그 데이터를 쓰는 함수를 모두 찾아 고쳐야 했고, 코드를 재사용하기도 어려웠습니다.
- 해결하려고 나온 것: 데이터와 그 데이터를 다루는 로직을 객체로 묶어 변경을 객체 안에 가두고, 객체를 부품처럼 재사용하려고 객체지향이 등장했습니다.

> 한 문장 정의: OOP 4대 특성은 **캡슐화·상속·추상화·다형성**으로, 객체지향이 변경에 강한 코드를 만들기 위해 쓰는 네 가지 핵심 성질입니다.

## 2. 하위 개념

### 캡슐화 (정보 은닉, 접근 제어자)
- 객체의 상태(필드)를 숨기고, 공개한 메서드로만 상태를 바꾸게 합니다.
- 목적: 객체가 자기 규칙(예: 잔액은 음수가 될 수 없다)을 스스로 지키게 합니다.
- 접근 제어자: `private`(클래스 안) < default(같은 패키지) < `protected`(같은 패키지 + 자식) < `public`
- getter/setter를 모두 열어 두면 캡슐화라고 보기 어렵습니다. 데이터를 꺼내 묻지 말고 객체에게 일을 시킵니다(Tell, Don't Ask).

### 상속 (is-a 관계, 오버라이딩, 상속의 단점)
- 부모 클래스의 필드·메서드를 자식이 물려받아 재사용하고 확장합니다. Java 클래스는 단일 상속만 됩니다.
- **is-a 관계**일 때만 씁니다 (`Dog is an Animal`).
- 단점: 자식이 부모의 내부 구현에 묶입니다(강한 결합). 부모를 고치면 자식이 깨질 수 있습니다.
- 그래서 "상속보다 **합성**(Composition, 컴포지션)"을 권합니다. 다른 객체를 필드로 갖고 일을 맡기는(위임) 방식이며, has-a 관계입니다.

### 추상화 (공통 개념 추출)
- 여러 대상에서 공통된 핵심만 뽑아내고, 세부 구현은 감춥니다.
- Java에서는 인터페이스와 추상 클래스로 표현합니다 (Day 03).
- 쓰는 쪽은 "무엇을 하는가"만 알면 되고, "어떻게 하는가"는 몰라도 됩니다.

### 다형성 (오버로딩 vs 오버라이딩, 업캐스팅, 동적 바인딩)
- 같은 타입으로 같은 메서드를 호출해도 **실제 객체에 따라 다르게 동작**하는 성질입니다.
- 업캐스팅: 부모 타입 변수로 자식 객체를 가리킵니다 (`Animal a = new Dog();`).
- 동적 바인딩: 실행할 메서드를 컴파일 시점이 아니라 **실행 시점의 실제 객체**로 정합니다.
- 덕분에 새 구현을 추가해도 그것을 쓰는 코드는 바꾸지 않아도 됩니다. OCP로 이어집니다 (Day 02).

## 3. 프로젝트 적용

> 출처: stylehub-b2b-perf · `backend/src/main/java/kr/remerge/stylehub/domain/` (코드는 핵심만 줄여서 옮김)

### 추상화·다형성 — 결제 게이트웨이 (`tosspayment/client`)
결제 서비스는 토스 API를 직접 부르지 않고 `PaymentGateway` 인터페이스에만 의존합니다. 평소에는 `TossPaymentsClient`가, 부하 테스트(`loadtest` 프로필)에서는 `StubTossPaymentsClient`가 주입되어 **서비스 코드는 그대로 두고 구현만 바뀝니다.**

```java
// PaymentGateway.java — 추상화: 결제 대행사의 공통 기능만 정의
public interface PaymentGateway {
    ConfirmOutcome confirm(PaymentConfirmRequest request);
    PaymentResult retrieve(String paymentKey);
    PaymentResult cancel(String paymentKey, PaymentCancelRequest request);
}

// TossPaymentsClient.java — 실제 토스 API를 호출하는 구현
@Component
public class TossPaymentsClient implements PaymentGateway { ... }

// StubTossPaymentsClient.java — 부하 테스트에서만 쓰는 가짜 구현
@Component
@Primary
@Profile("loadtest")
public class StubTossPaymentsClient implements PaymentGateway {
    @Override
    public PaymentResult cancel(String paymentKey, PaymentCancelRequest request) {
        return result(paymentKey, null, null, PaymentStatus.CANCELED);
    }
    // confirm, retrieve 생략
}

```

쓰는 쪽인 `PaymentCancelService`는 어떤 구현이 들어오는지 모른 채 `paymentGateway.cancel()`만 호출합니다. 실제로 어떤 `cancel()`이 실행될지는 실행 시점에 주입된 객체가 정합니다(동적 바인딩).

```java
// PaymentCancelService.java — 쓰는 쪽은 인터페이스만 앎 (합성 + 다형성)
@Service
@RequiredArgsConstructor
public class PaymentCancelService {

    private final TossPaymentRepository paymentRepository;
    private final PaymentGateway paymentGateway;     // 구현체가 아니라 인터페이스에 의존

    @Transactional
    public PaymentCancelResponse cancelCardPayment(String paymentKey, String cancelReason) {
        TossPayments payment = paymentRepository.findById(paymentKey)
                .orElseThrow(() -> new BusinessException(ErrorCode.PAYMENT_NOT_FOUND));

        payment.validateCancelable();               // 취소 가능 여부는 결제 객체가 스스로 판단 (캡슐화)

        PaymentResult result = paymentGateway.cancel(   // 평소엔 토스, 부하 테스트엔 스텁이 실행됨 (다형성)
                payment.getTossPaymentId(), new PaymentCancelRequest(cancelReason));

        if (result == null || result.status() != PaymentStatus.CANCELED) {
            throw new BusinessException(ErrorCode.PAYMENT_CANCEL_FAILED);
        }

        payment.cancel(cancelReason);               // 상태 변경도 메서드로만 (캡슐화)
        return new PaymentCancelResponse(/* 생략 */);
    }
}
```

### 캡슐화 — 주문 취소 (`order/entity/Order.java`)
`Order`에는 setter가 없고, 상태는 `cancel()` 같은 메서드로만 바뀝니다. "결제 대기 주문만 취소할 수 있다"는 규칙을 **객체가 스스로 지킵니다.**

```java
@Entity
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class Order {

    private OrderStatus status;
    // 다른 필드 생략

    public void cancel(User canceledBy, String reason) {
        if (this.status != OrderStatus.PENDING) {
            throw new IllegalStateException("결제 대기 주문만 바로 취소할 수 있습니다.");
        }
        this.status = OrderStatus.CANCELED;
        this.canceledByUser = canceledBy;
        this.canceledReason = reason.trim();
        this.canceledAt = LocalDateTime.now();
    }
}
```

## 4. 비교·헷갈리는 점

| 구분 | 오버로딩 (Overloading) | 오버라이딩 (Overriding) |
|---|---|---|
| 뜻 | 같은 이름, 다른 매개변수 | 부모 메서드를 자식이 다시 정의 |
| 결정 시점 | 컴파일 시점 (정적 바인딩) | 실행 시점 (동적 바인딩) |
| 조건 | 매개변수 개수·타입이 다름 (반환형만 다르면 안 됨) | 시그니처가 같고, 접근 범위는 같거나 더 넓게 |

| 구분 | 상속 (Inheritance) | 합성 (Composition) |
|---|---|---|
| 관계 | is-a | has-a |
| 결합 | 부모 구현에 강하게 묶임 | 인터페이스에만 의존, 느슨함 |
| 바꾸는 시점 | 컴파일 시점에 고정 | 실행 중에 구현을 바꿀 수 있음 |

| 구분 | 추상화 | 캡슐화 |
|---|---|---|
| 초점 | 무엇을 **보여 줄지** (공통 개념) | 무엇을 **숨길지** (내부 상태) |
| 수단 | 인터페이스, 추상 클래스 | 접근 제어자, 메서드로만 상태 변경 |

## 5. 면접 질문

### Q1. OOP의 4대 특성을 예시와 함께 설명해 주세요.
<details><summary>답변</summary>

캡슐화는 객체의 상태를 숨기고 메서드로만 바꾸게 해서, 객체가 스스로 규칙을 지키게 하는 것입니다. 상속은 is-a 관계에서 부모의 기능을 물려받아 재사용하는 것이고, 추상화는 공통 개념만 뽑아 인터페이스로 정의하는 것입니다. 다형성은 같은 인터페이스로 호출해도 실제 객체에 따라 다르게 동작하는 것입니다.

실제로 프로젝트에서는 결제 대행사 연동을 `PaymentGateway` 인터페이스로 추상화했습니다. 결제 취소 서비스는 이 인터페이스에만 의존하고, 평소에는 토스 API를 호출하는 구현이, 부하 테스트 때는 `@Profile`로 가짜 구현이 주입됩니다. 그래서 외부 결제 API 없이 부하 테스트를 할 때도 서비스 코드는 한 줄도 바꾸지 않았습니다. 주문 엔티티도 setter 없이 `cancel()` 메서드 안에서 "결제 대기 주문만 취소" 규칙을 검사하도록 캡슐화했습니다.

</details>

#### 1-1. 다형성에서 실행할 메서드는 언제, 어떻게 정해지나요?
<details><summary>답변</summary>

컴파일러는 변수의 선언 타입을 보고 호출할 수 있는 메서드인지만 확인합니다. 실제로 어떤 구현을 실행할지는 실행 시점에 객체의 실제 클래스를 기준으로 정합니다(동적 바인딩). 오버라이딩되지 않는 `static`·`private` 메서드는 컴파일 시점에 정해집니다.

</details>

### Q2. 상속과 합성(컴포지션) 중 무엇을 선호하나요?
<details><summary>답변</summary>

합성을 선호합니다. 상속은 자식이 부모의 구현에 강하게 묶여서, 부모를 바꾸면 자식까지 영향을 받습니다. 관계도 컴파일 시점에 고정됩니다. 합성은 다른 객체를 필드로 갖고 일을 맡기는 방식이라 인터페이스에만 의존하므로 결합이 느슨하고, 실행 중에 구현을 바꿀 수도 있습니다.

</details>

#### 2-1. 그럼 상속은 언제 써도 되나요?
<details><summary>답변</summary>

진짜 is-a 관계이고, 부모 클래스가 확장을 염두에 두고 설계된 경우입니다. 예를 들어 프레임워크가 확장용으로 제공하는 추상 클래스를 상속해 일부 단계만 구현하는 경우(템플릿 메서드 패턴)가 있습니다.

</details>

### Q3. getter/setter를 모두 만들면 캡슐화가 깨지나요?
<details><summary>답변</summary>

깨질 수 있습니다. setter가 열려 있으면 밖에서 규칙 없이 상태를 바꿀 수 있어서 객체가 자기 규칙을 지킬 수 없습니다. `account.setBalance(account.getBalance() - 1000)` 대신 `account.withdraw(1000)`처럼 메서드 안에서 잔액을 검사하게 해야 합니다.

</details>

#### 3-1. getter는 괜찮나요?
<details><summary>답변</summary>

값 타입을 돌려주는 getter는 괜찮지만, 가변 컬렉션을 그대로 돌려주면 밖에서 내부를 바꿀 수 있습니다. 이때는 복사본이나 불변 컬렉션(`List.copyOf` 등)을 돌려줍니다 (Day 05 불변 객체).

</details>
