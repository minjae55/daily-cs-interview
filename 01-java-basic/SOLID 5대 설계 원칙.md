# Day 02 · SOLID 5대 설계 원칙

> 분류: Java 기초

## 1. 핵심 개념

### SOLID란?
SOLID는 **객체지향 설계에서 변경에 강하고 이해하기 쉬운 구조를 만들기 위한 다섯 가지 설계 원칙**의 앞 글자를 모은 이름입니다. 다섯 원칙은 **SRP(단일 책임)·OCP(개방-폐쇄)·LSP(리스코프 치환)·ISP(인터페이스 분리)·DIP(의존 역전)**이며, OOP 4대 특성(Day 01)을 "어떻게 써야 좋은 설계가 되는가"에 대한 기준입니다.

- 공통 목표는 **변경이 생겼을 때 고칠 곳을 줄이는 것**입니다. 한 군데를 고쳤는데 여러 곳이 깨지는 구조를 피합니다.
- 다섯 원칙은 따로 노는 규칙이 아니라 서로 이어져 있습니다. 예를 들어 DIP로 인터페이스에 의존하면 OCP를 지키기 쉬워지고, 그 구현들이 LSP를 지켜야 바꿔 끼워도 안전합니다.

### 등장 배경
- 이전 방식과 문제: 객체지향 언어를 써도 클래스 하나에 기능을 몰아 넣거나 구체 클래스에 직접 의존하면, 기능 하나를 바꿀 때 관련 없는 코드까지 고쳐야 하고 테스트도 어려웠습니다.
- 해결하려고 나온 것: 경험적으로 좋다고 알려진 객체지향 설계 원칙들을 다섯 가지로 묶어, 설계가 잘됐는지 판단하는 공통 기준으로 쓰게 되었습니다.

> 한 문장 정의: SOLID는 **SRP·OCP·LSP·ISP·DIP**의 다섯 원칙으로, 변경이 생겨도 고칠 곳이 적은 객체지향 구조를 만들기 위한 설계 기준입니다.

## 2. 하위 개념

### SRP (Single Responsibility Principle, 단일 책임 원칙)
- 클래스는 **하나의 책임**만 가져야 합니다. 여기서 책임은 "변경되는 이유"입니다.
- 클래스를 바꿔야 하는 이유가 두 가지 이상이면 나눌 대상입니다. 예: 주문 계산 로직과 이메일 발송 로직이 한 클래스에 있으면, 메일 문구만 바꿔도 주문 클래스를 고쳐야 합니다.
- 너무 잘게 쪼개면 클래스만 많아지고 흐름을 따라가기 어려워집니다. "함께 바뀌는 것은 함께 둔다"가 기준입니다.

### OCP (Open-Closed Principle, 개방-폐쇄 원칙)
- **확장에는 열려 있고, 변경에는 닫혀 있어야** 합니다. 기능을 추가할 때 기존 코드를 고치지 않고 새 코드를 더하는 방식입니다.
- 핵심 수단은 추상화와 다형성입니다. 인터페이스를 두고 새 구현 클래스를 추가합니다.
- `if (type == A) ... else if (type == B)` 분기가 기능을 추가할 때마다 늘어난다면 OCP를 어기고 있다는 신호입니다.

### LSP (Liskov Substitution Principle, 리스코프 치환 원칙)
- **자식 타입은 부모 타입 자리에 넣어도 프로그램이 올바르게 동작해야** 합니다.
- 컴파일이 되는 것만으로는 부족합니다. 부모가 약속한 동작(규약)을 자식도 지켜야 합니다.
- 대표 예: `Rectangle`을 상속한 `Square`가 `setWidth()`를 호출할 때 높이까지 바꾸면, 직사각형을 기대한 코드가 깨집니다.
- 자식이 부모 메서드를 오버라이딩해서 예외만 던지거나 아무것도 안 하면 LSP 위반을 의심합니다.

### ISP (Interface Segregation Principle, 인터페이스 분리 원칙)
- 클라이언트는 **자기가 쓰지 않는 메서드에 의존하지 않아야** 합니다.
- 큰 인터페이스 하나보다, 쓰는 쪽에 맞춘 작은 인터페이스 여러 개가 낫습니다.
- 인터페이스가 너무 크면 구현 클래스가 필요 없는 메서드까지 빈 구현으로 채워야 하고, 이것이 LSP 위반으로 이어지기도 합니다.

### DIP (Dependency Inversion Principle, 의존 역전 원칙)
- **구체 클래스가 아니라 추상화(인터페이스)에 의존해야** 합니다. 상위 정책 코드와 하위 구현 코드가 모두 인터페이스를 바라봅니다.
- "역전"은 원래 상위 모듈이 하위 모듈에 의존하던 방향이, 하위 모듈이 상위 모듈이 정한 인터페이스를 구현하는 방향으로 바뀐다는 뜻입니다.
- Spring의 DI(의존성 주입)는 DIP를 지키기 쉽게 도와주는 도구입니다. DI를 쓴다고 DIP가 저절로 지켜지는 것은 아닙니다. 구체 클래스를 주입받으면 DI는 했지만 DIP는 아닙니다.

## 3. 프로젝트 적용

> 출처: stylehub-b2b-perf · `backend/src/main/java/kr/remerge/stylehub/` (코드는 핵심만 줄여서 옮김)

### SRP — 결제 승인 흐름 나누기 (`domain/tosspayment/`)
결제 승인을 한 클래스에 모두 넣지 않고, **바뀌는 이유별로** 나눴습니다. DB 기록 방식이 바뀌면 `PaymentRecorder`만, 장애 대응 정책(서킷 브레이커·벌크헤드)이 바뀌면 `PaymentConfirmGuard`만 고칩니다.

| 클래스 | 책임 (바뀌는 이유) |
|---|---|
| `TossPaymentService` | 승인 흐름 결정: 결과별로 완료·중단·보류 |
| `PaymentRecorder` | 결제 기록 저장: `prepare`·`complete`·`abort`, 각각 `@Transactional` |
| `PaymentConfirmGuard` | 외부 호출 보호: `CircuitBreaker`·`Bulkhead`로 감싸서 `PaymentGateway` 호출 |

```java
// TossPaymentService.java — 흐름만 결정하고, 기록과 외부 호출은 맡김
@Service
@RequiredArgsConstructor
public class TossPaymentService {

    private final PaymentRecorder paymentRecorder;
    private final PaymentConfirmGuard paymentConfirmGuard;

    public PaymentResponse confirmPayment(Integer userId, PaymentConfirmRequest request) {
        PaymentAttempt attempt = paymentRecorder.prepare(userId, request);
        if (attempt.isAlreadyProcessed()) {
            return attempt.processedResponse();
        }

        ConfirmOutcome outcome = paymentConfirmGuard.confirm(request);
        return switch (outcome.type()) {
            case APPROVED -> paymentRecorder.complete(request.paymentKey(), outcome.result());
            case REJECTED -> {
                paymentRecorder.abort(request.paymentKey());
                throw new BusinessException(ErrorCode.PAYMENT_CONFIRM_FAILED);
            }
            // NOT_ATTEMPTED, UNKNOWN 생략
        };
    }
}
```

### OCP·DIP — 결제 게이트웨이 인터페이스 (`tosspayment/client`)
`PaymentConfirmGuard`·`PaymentCancelService`·`PaymentRecoveryService`·`TossWebhookService`·`DepositExpiryService`가 모두 구체 클래스가 아니라 `PaymentGateway` 인터페이스에 의존합니다(DIP). 그래서 부하 테스트용 `StubTossPaymentsClient`를 **새 클래스로 추가만 하고, 기존 서비스 코드는 고치지 않았습니다**(OCP).

```java
public interface PaymentGateway {
    ConfirmOutcome confirm(PaymentConfirmRequest request);
    PaymentResult retrieve(String paymentKey);
    PaymentResult cancel(String paymentKey, PaymentCancelRequest request);
}

@Component
public class TossPaymentsClient implements PaymentGateway { ... }       // 실제 토스 API

@Component @Primary @Profile("loadtest")
public class StubTossPaymentsClient implements PaymentGateway { ... }   // 부하 테스트용

// 쓰는 쪽 — 인터페이스만 앎
private final PaymentGateway paymentGateway;
```

### 비교 — 인터페이스 없이 상속으로 바꿔 끼운 경우 (`global/common/service`, `domain/deliveryTracker`)
SMS 발송과 배송 조회는 인터페이스 없이 **구체 클래스를 상속해서** 데모용 가짜 구현을 만들었습니다. 동작은 하지만, 가짜 구현이 부모 생성자에 묶여서 의미 없는 값(`"demo"`, `null`)을 넘겨야 합니다. 부모 생성자가 외부 API 클라이언트를 초기화하도록 바뀌면 가짜 구현도 함께 영향을 받습니다.

```java
// SmsService.java — 구체 클래스. 생성자에서 CoolSMS 클라이언트를 초기화
@Service
public class SmsService {
    public SmsService(@Value("${coolsms.api.key}") String apiKey,
                      @Value("${coolsms.api.secret}") String apiSecret) {
        this.messageService = NurigoApp.INSTANCE.initialize(apiKey, apiSecret, "https://api.coolsms.co.kr");
    }
    public boolean sendSms(String phone, String messageContent) { ... }
}

// StubSmsService.java — 상속으로 바꿔 끼움. 부모 생성자를 불러야 해서 "demo" 값을 넘김
@Service @Primary @Profile("demo")
public class StubSmsService extends SmsService {
    public StubSmsService() {
        super("demo", "demo");
    }
    @Override
    public boolean sendSms(String phone, String messageContent) {
        return true;
    }
}

// StubDeliveryTrackerClient.java — 같은 방식. RestTemplate 자리에 null을 넘김
@Component @Primary @Profile("demo")
public class StubDeliveryTrackerClient extends DeliveryTrackerClient {
    public StubDeliveryTrackerClient() {
        super(null);
    }
}
```

개선한다면 `PaymentGateway`처럼 `SmsSender` 같은 인터페이스를 두고, 실제 구현과 가짜 구현이 각각 그 인터페이스를 구현하게 합니다. 그러면 가짜 구현이 부모 생성자에 묶이지 않고, `AuthService`도 인터페이스에만 의존하게 됩니다(DIP).

## 4. 비교·헷갈리는 점

| 원칙 | 한 줄 요약 | 어겼다는 신호 |
|---|---|---|
| SRP | 변경 이유는 하나 | 관련 없는 수정인데 같은 클래스를 계속 고침 |
| OCP | 추가는 새 코드로 | 기능 추가 때마다 `if`/`switch` 분기가 늘어남 |
| LSP | 자식은 부모 자리에 그대로 | 오버라이딩한 메서드가 예외만 던지거나 비어 있음 |
| ISP | 쓰는 것만 의존 | 구현 클래스에 빈 메서드가 많음 |
| DIP | 인터페이스에 의존 | `new 구체클래스()`나 구체 타입 필드가 상위 코드에 있음 |

| 구분 | DIP (의존 역전 원칙) | DI (의존성 주입) | IoC (제어의 역전) |
|---|---|---|---|
| 정체 | 설계 원칙 | 객체를 밖에서 넣어 주는 기법 | 객체 생성·흐름 제어를 프레임워크가 맡는 개념 |
| 질문 | 무엇에 의존할까? (추상화) | 의존 객체를 누가 넣어 줄까? | 누가 흐름을 제어할까? |
| 관계 | DI로 지키기 쉬워짐 | IoC를 구현하는 방법 중 하나 | 가장 넓은 개념 (Day 44) |

| 구분 | SRP | ISP |
|---|---|---|
| 대상 | 클래스 | 인터페이스 |
| 기준 | 변경되는 이유 | 쓰는 쪽(클라이언트)이 필요한 기능 |

## 5. 면접 질문

### Q1. SOLID 원칙을 설명하고, 직접 적용해 본 경험을 말해 주세요.
<details><summary>답변</summary>

SRP는 클래스가 바뀌는 이유를 하나로 두는 것이고, OCP는 기존 코드를 고치지 않고 새 코드를 추가해 기능을 넓히는 것입니다. LSP는 자식 타입이 부모 타입 자리에서 그대로 동작해야 한다는 것이고, ISP는 쓰지 않는 메서드에 의존하지 않도록 인터페이스를 작게 나누는 것입니다. DIP는 구체 클래스가 아니라 인터페이스에 의존하는 것입니다.

프로젝트에서는 결제 승인 흐름을 SRP에 맞게 나눴습니다. 흐름을 정하는 서비스, 결제 기록을 트랜잭션 단위로 저장하는 `PaymentRecorder`, 외부 결제 API 호출을 서킷 브레이커로 감싸는 `PaymentConfirmGuard`로 나눠서, 장애 대응 정책을 바꿀 때 기록 로직은 건드리지 않았습니다. 또 결제 대행사 호출은 `PaymentGateway` 인터페이스로 추상화해서, 다섯 개 서비스가 이 인터페이스에만 의존합니다. 덕분에 부하 테스트용 가짜 구현을 클래스 하나 추가로 붙일 수 있었습니다.

</details>

#### 1-1. 반대로 원칙을 지키지 못한 부분은 없었나요?
<details><summary>답변</summary>

SMS 발송과 배송 조회는 인터페이스 없이 구체 클래스를 상속해서 데모용 가짜 구현을 만들었습니다. 그래서 가짜 구현이 부모 생성자를 불러야 했고, 쓰지도 않는 API 키 자리에 `"demo"`나 `null`을 넘겼습니다. 부모가 바뀌면 가짜 구현도 영향을 받는 구조라, 결제처럼 인터페이스를 두고 각 구현이 그것을 구현하게 바꾸는 것이 낫다고 봅니다.

</details>

### Q2. OCP를 지키려면 어떻게 해야 하나요?
<details><summary>답변</summary>

자주 바뀌거나 늘어날 부분을 인터페이스로 추상화하고, 쓰는 쪽은 그 인터페이스에만 의존하게 합니다. 새 기능이 필요하면 새 구현 클래스를 추가하고, 어떤 구현을 쓸지는 Spring 설정이나 DI로 정합니다. 그러면 기존 코드는 고치지 않고 확장할 수 있습니다. 결제 수단마다 `if`로 분기하는 대신 결제 수단별 구현 클래스를 두는 전략 패턴이 대표적인 예입니다.

</details>

#### 2-1. 모든 곳에 인터페이스를 만들어야 하나요?
<details><summary>답변</summary>

아닙니다. 구현이 하나뿐이고 바뀔 가능성이 낮은 곳까지 인터페이스를 만들면 파일만 늘고 코드를 따라가기 어려워집니다. 외부 API 연동처럼 구현이 바뀌거나 테스트에서 가짜로 바꿔야 하는 곳, 구현이 실제로 여러 개인 곳에 먼저 적용합니다. 필요해진 시점에 추출해도 늦지 않습니다.

</details>

### Q3. LSP를 위반하는 예시를 들어 주세요.
<details><summary>답변</summary>

`Rectangle`을 상속한 `Square`가 대표적입니다. 정사각형은 가로와 세로가 같아야 해서 `setWidth()`를 호출하면 높이도 같이 바꿉니다. 그러면 "가로를 5, 세로를 4로 설정하면 넓이는 20"이라고 기대한 코드가 정사각형을 넣었을 때 25를 얻어 깨집니다. 문법상으로는 is-a처럼 보여도, 부모의 동작 규약을 지키지 못하면 LSP 위반입니다.

</details>

#### 3-1. 그럼 LSP 위반은 어떻게 해결하나요?
<details><summary>답변</summary>

상속 관계를 끊는 것이 우선입니다. `Rectangle`과 `Square`를 서로 상속하지 않게 하고, 넓이 계산처럼 정말 공통인 기능만 `Shape` 인터페이스로 묶습니다. 또는 객체를 불변으로 만들어 setter 자체를 없애면 규약이 깨질 일이 줄어듭니다. 상속보다 합성을 쓰는 것도 같은 맥락입니다 (Day 01).

</details>
