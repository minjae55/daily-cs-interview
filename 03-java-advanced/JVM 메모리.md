# Day 05 · JVM 메모리

> 분류: Java 심화

## 1. 핵심 개념

### JVM 메모리란?
JVM 메모리(Runtime Data Area)는 **JVM이 프로그램을 실행하려고 OS에서 받아 와 용도별로 나눠 쓰는 메모리 공간**입니다. Day 04에서 클래스 로더가 클래스를 올린 곳도, `new`로 만든 객체가 사는 곳도, 메서드 호출 정보가 쌓이는 곳도 모두 이 안에 있습니다.

- **모든 스레드가 함께 쓰는 영역**: 힙(Heap), 메서드 영역(Metaspace)
- **스레드마다 따로 가지는 영역**: JVM 스택, PC 레지스터, 네이티브 메서드 스택
- 공유 영역에 있는 데이터는 여러 스레드가 동시에 건드릴 수 있어 동기화가 필요하고, 스레드별 영역은 그럴 필요가 없습니다.

```
┌──────────────────── 모든 스레드 공유 ────────────────────┐   ┌──────── 스레드마다 하나씩 ────────┐
│  힙 (Heap)                  │  메서드 영역 (Metaspace)   │   │  JVM 스택     (메서드 호출 프레임) │
│  객체, 배열, String Pool    │  클래스 정보, 메서드 코드  │   │  PC 레지스터  (지금 실행 중인 위치) │
│  ← GC 대상 (Day 16)         │  (힙 밖 네이티브 메모리)   │   │  네이티브 메서드 스택 (C 코드 호출) │
└─────────────────────────────┴────────────────────────────┘   └────────────────────────────────────┘
```

### 등장 배경
- 이전 방식과 문제: C/C++은 개발자가 `malloc`/`free`로 메모리를 직접 잡고 풀어야 해서, 해제를 잊으면 메모리 누수가, 해제한 메모리를 다시 쓰면 프로그램이 죽거나 보안 문제가 생겼습니다.
- 해결하려고 나온 것: JVM이 메모리를 영역별로 나눠 직접 관리하고, 객체가 사는 힙은 **더 이상 쓰지 않는 객체를 GC가 자동으로 정리**하게 했습니다. 개발자는 `new`만 하고 해제는 신경 쓰지 않습니다.

> 한 문장 정의: JVM 메모리는 **스레드가 공유하는 힙·메서드 영역**과 **스레드마다 따로 가지는 스택·PC 레지스터**로 나뉘며, 객체는 힙에, 메서드 호출 정보는 스택에, 클래스 정보는 메서드 영역에 저장됩니다.

## 2. 하위 개념

### 힙 (Heap)
- `new`로 만든 **객체와 배열**이 저장됩니다. 모든 스레드가 공유하고, GC가 관리하는 유일한 영역입니다.
- 객체가 대부분 금방 버려진다는 점을 이용해 세대로 나눕니다. 새 객체는 **Young 영역**(Eden → Survivor)에 만들어지고, 여러 번 GC에서 살아남으면 **Old 영역**으로 옮겨집니다. (자세한 동작은 Day 16 GC)
- Java 7부터 **String Pool**도 힙에 있어서, 안 쓰는 문자열 리터럴도 GC 대상이 됩니다.
- 공간이 부족하면 `OutOfMemoryError: Java heap space`가 납니다. 최대 크기는 `-Xmx`로 정하고, 정하지 않으면 보통 물리 메모리의 1/4입니다.

### JVM 스택 (Stack)
- 스레드마다 하나씩 만들어지고, **메서드를 호출할 때마다 스택 프레임이 하나 쌓이고 끝나면 사라집니다.**
- 프레임에는 **지역 변수**(매개변수 포함)와 계산 중간값이 들어갑니다. `int` 같은 기본형은 값 자체가, 객체는 **힙에 있는 객체를 가리키는 참조**만 들어갑니다.
- 다른 스레드가 접근할 수 없어서 **지역 변수는 그 자체로 스레드 안전**합니다. 다만 지역 변수가 가리키는 힙 객체를 공유하면 이야기가 달라집니다.
- 재귀가 너무 깊어 프레임이 넘치면 `StackOverflowError`가 납니다. 크기는 `-Xss`로 정하고 기본값은 보통 1MB입니다.

### 메서드 영역 (Metaspace)
- 클래스 로더가 읽은 **클래스 정보**(이름, 부모, 필드·메서드 정보, 바이트코드, 런타임 상수 풀)가 저장됩니다. 모든 스레드가 공유합니다.
- Java 7까지는 힙 안의 크기가 고정된 **PermGen**에 있었고, 클래스를 많이 올리면 `OutOfMemoryError: PermGen space`가 자주 났습니다.
- Java 8부터 힙 밖의 네이티브 메모리를 쓰는 **Metaspace**로 바뀌어 필요한 만큼 늘어납니다. 대신 상한이 기본으로 없으니 `-XX:MaxMetaspaceSize`로 제한할 수 있습니다.
- `static` 변수의 **값은 Java 8부터 힙**(클래스의 `Class` 객체 쪽)에 있습니다. Metaspace에는 "이런 static 필드가 있다"는 클래스 정보만 남습니다.

### PC 레지스터, 네이티브 메서드 스택
- **PC 레지스터**: 스레드마다 지금 실행 중인 바이트코드 명령의 위치를 기억합니다. 컨텍스트 스위칭 후 다시 이어서 실행할 수 있는 이유입니다.
- **네이티브 메서드 스택**: Java가 아닌 C/C++ 코드(JNI)를 호출할 때 쓰는 스택입니다.

## 3. 프로젝트 적용

> 아래 코드는 이 문서를 쓰면서 JDK 21로 직접 실행해 확인한 결과입니다. `(예시)`

### 어떤 값이 어디에 저장되나 `(예시)`

```java
public class OrderService {
    private static int orderCount = 0;          // 값은 힙(Class 객체), 필드 정보는 Metaspace

    public Order create(long userId) {          // userId(기본형 값)는 스택 프레임
        Order order = new Order(userId);        // 변수 order(참조)는 스택, Order 객체는 힙
        orderCount++;                           // 여러 스레드가 같은 값을 공유 → 동기화 필요 (Day 17)
        return order;                           // 메서드가 끝나면 프레임은 사라지고, 객체는 참조가 남아 있으면 힙에 계속 남음
    }
}
```

### 두 가지 OutOfMemory를 직접 내 보기 `(예시)`

```java
static int depth = 0;
static void recurse() { depth++; recurse(); }           // 끝나지 않는 재귀 → 스택 프레임이 계속 쌓임

List<byte[]> list = new ArrayList<>();
while (true) list.add(new byte[1024 * 1024]);           // 1MB 배열을 계속 보관 → GC가 지울 수 없음
```

```
$ java -Xss512k Mem stack
StackOverflowError at depth 7842
$ java -Xss2m Mem stack
StackOverflowError at depth 48157           ← 스택 크기를 늘리면 더 깊이 호출 가능

$ java -Xmx32m Mem heap
Exception in thread "main" java.lang.OutOfMemoryError: Java heap space

$ java -XX:+PrintFlagsFinal -version | grep -E "MaxHeapSize|ThreadStackSize|MaxMetaspaceSize"
   size_t MaxHeapSize       = 3586129920    ← 물리 메모리 15GB의 약 1/4
   size_t MaxMetaspaceSize  = 18446744073709551615   ← 사실상 무제한
     intx ThreadStackSize   = 1024          ← 1MB
```

- 스레드가 많은 서버(예: Tomcat 스레드 200개)는 스택만으로도 약 200MB를 씁니다. 그래서 컨테이너 메모리 한도를 정할 때 **힙 + Metaspace + 스레드 스택**을 함께 계산해야 합니다.
- Docker에서는 `-Xmx`를 숫자로 박기보다 `-XX:MaxRAMPercentage=75.0`처럼 컨테이너 메모리 대비 비율로 힙을 정하는 경우가 많습니다.

## 4. 비교·헷갈리는 점

| 구분 | 힙 (Heap) | 스택 (Stack) |
|---|---|---|
| 저장하는 것 | 객체, 배열 | 지역 변수, 매개변수, 객체 참조 |
| 공유 | 모든 스레드가 공유 | 스레드마다 따로 |
| 수명 | 참조가 없어지면 GC가 정리 | 메서드가 끝나면 바로 사라짐 |
| 크기 설정 | `-Xmx`, `-Xms` | `-Xss` |
| 부족할 때 | `OutOfMemoryError: Java heap space` | `StackOverflowError` |
| 동기화 | 필요할 수 있음 | 필요 없음 |

| 구분 | PermGen (~Java 7) | Metaspace (Java 8~) |
|---|---|---|
| 위치 | 힙 안 | 힙 밖 (네이티브 메모리) |
| 크기 | 고정 (`-XX:MaxPermSize`) | 필요한 만큼 늘어남 (`-XX:MaxMetaspaceSize`로 제한) |
| 부족할 때 | `OutOfMemoryError: PermGen space` | `OutOfMemoryError: Metaspace` |

## 5. 면접 질문

### Q1. JVM 메모리 구조를 설명해 주세요.
<details><summary>답변</summary>

JVM 메모리는 모든 스레드가 공유하는 영역과 스레드마다 따로 가지는 영역으로 나뉩니다. 공유 영역에는 `new`로 만든 객체와 배열이 저장되고 GC가 관리하는 힙, 그리고 클래스 로더가 읽은 클래스 정보가 저장되는 메서드 영역(Java 8부터 Metaspace)이 있습니다. 스레드별 영역에는 메서드를 호출할 때마다 지역 변수와 매개변수를 담은 프레임이 쌓이는 JVM 스택, 지금 실행 중인 명령 위치를 기억하는 PC 레지스터, 네이티브 코드를 호출할 때 쓰는 네이티브 메서드 스택이 있습니다.

</details>

#### 1-1. static 변수는 어디에 저장되나요?
<details><summary>답변</summary>

Java 8부터 static 변수의 값은 힙에 있는 그 클래스의 `Class` 객체 쪽에 저장되고, Metaspace에는 어떤 static 필드가 있는지에 대한 클래스 정보만 남습니다. Java 7까지는 PermGen에 있었습니다. 어디에 있든 모든 스레드가 공유하기 때문에, 여러 스레드가 static 변수를 수정하면 동기화가 필요합니다.

</details>

### Q2. 힙과 스택의 차이는 무엇인가요?
<details><summary>답변</summary>

힙은 객체와 배열이 저장되는 곳으로 모든 스레드가 공유하고, 참조가 없어진 객체는 GC가 정리합니다. 스택은 스레드마다 따로 있고 메서드 호출마다 프레임이 쌓여 지역 변수, 매개변수, 객체 참조가 저장되며, 메서드가 끝나면 바로 사라집니다. 예를 들어 `Order order = new Order()`에서 변수 `order`는 스택에, `Order` 객체는 힙에 있습니다. 스택은 다른 스레드가 접근할 수 없어 지역 변수는 스레드 안전하지만, 힙 객체는 공유되므로 동기화가 필요할 수 있습니다.

</details>

#### 2-1. `StackOverflowError`와 `OutOfMemoryError`는 각각 언제 나나요?
<details><summary>답변</summary>

`StackOverflowError`는 한 스레드의 스택이 넘칠 때 납니다. 주로 종료 조건이 없는 재귀처럼 메서드 호출이 너무 깊어질 때 생기고, `-Xss`로 스택 크기를 조절할 수 있습니다. `OutOfMemoryError`는 힙이나 Metaspace에 더 이상 공간이 없을 때 납니다. GC를 해도 지울 수 없는 객체가 계속 쌓이는 경우, 예를 들어 static 컬렉션에 데이터를 넣고 지우지 않는 메모리 누수에서 자주 생깁니다. 직접 실행해 보면 `-Xss512k`에서 약 7,800번 재귀 후 `StackOverflowError`가, `-Xmx32m`에서 1MB 배열을 계속 보관하면 `OutOfMemoryError: Java heap space`가 납니다.

</details>

### Q3. Java 8에서 PermGen이 Metaspace로 바뀐 이유는 무엇인가요?
<details><summary>답변</summary>

PermGen은 힙 안에 크기가 고정된 영역이라, 클래스를 많이 올리는 애플리케이션(Spring처럼 프록시 클래스를 많이 만드는 경우)이나 재배포를 반복하는 서버에서 `OutOfMemoryError: PermGen space`가 자주 났고, 적절한 크기를 미리 정하기도 어려웠습니다. Metaspace는 힙 밖의 네이티브 메모리를 쓰고 필요한 만큼 자동으로 늘어나서 이 문제를 줄였습니다. 대신 기본 상한이 없으므로, 클래스 로더 누수가 있으면 서버 메모리를 계속 먹을 수 있어 `-XX:MaxMetaspaceSize`로 제한하기도 합니다.

</details>

#### 3-1. 컨테이너에서 JVM 메모리를 설정할 때 주의할 점은 무엇인가요?
<details><summary>답변</summary>

컨테이너 메모리 한도를 힙 크기와 같게 잡으면 안 됩니다. JVM은 힙 외에도 Metaspace, 스레드마다의 스택, JIT 코드 캐시, GC가 쓰는 메모리를 따로 쓰기 때문에, 힙을 한도만큼 잡으면 전체 사용량이 한도를 넘어 컨테이너가 OOM Killer에 종료됩니다. 그래서 `-XX:MaxRAMPercentage=75.0`처럼 컨테이너 메모리의 일부만 힙으로 쓰게 하고 나머지는 힙 밖 메모리를 위해 남겨 둡니다.

</details>
