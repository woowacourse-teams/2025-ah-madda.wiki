## 1. 공통 요건

### 1.1 IntelliJ Code Style은 [우테코 스타일](https://github.com/woowacourse/woowacourse-docs/blob/main/styleguide/java/intellij-java-wooteco-style.xml)을 적용한다.

## 2. 선언 
### 2.1 클래스 

2.1.1 클래스 상수, 멤버 변수, Static 메서드, Instatnce 메서드순으로 선언한다.
```java
public class Example {

    private static final String SYSTEM_NAME = "Example";

    private static int count;

    private String name;

    public static int getCount() {
        return count;
    }

    public String getName() {
        return name;
    }
}
```

2.1.2 final은 기본적으로 붙이지 않는다. 필요한 경우에만 붙인다.
```java
public class Example {

    private final String id;  // 불변성을 보장해야 할 때만 final 사용

    private String name;  // 기본적으로 final 미사용

    public Example(String id, String name) {
        this.id = id;
        this.name = name;
    }
}
```

2.1.3 entity 클래스에는 equals, hashcode, toString을 기본적으로 선언하지 않는다. 필요한 경우에만 선언한다. 
```java
@Entity
public class Product {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long productId;

    private String name;

    // 필요 시 명확한 이유를 설명하고 equals, hashCode 작성
}
```

## 3. 개행 
### 3.1 공통

3.1.1 첫번째 필드는 개행을 추가한뒤 선언한다.
```java
@Getter
public class Example {

    private String name;

    private int age;
}
```

3.1.2 매개변수 시그니처가 120줄이 넘어갈 경우, 인자당 개행을 추가한다.
```java
public Example createExample(
        String arg1,
        String arg2,
        String arg3,
        String arg4,
        String arg5
) {
    return new Example();
}
```

3.1.3 어노테이션이 붙은 필드는 개행을 추가한다.
```java
@Entity
@Getter
public class Member extends BaseEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Embedded
    private Name name;

    @Embedded
    private Email email;

    @Column(nullable = false)
    private String password;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private Role role;
}
```

3.1.4 Interface의 메서드 선언마다 개행을 추가한다.
```java
public interface ReservationRepository extends JpaRepository<Reservation, Long> {
    
    Optional<Reservation> findReservationByDateAndTimeAndTheme(LocalDate date, ReservationTime time, Theme theme);

    boolean existsByTimeId(long timeId);

    boolean existsByThemeId(long themeId);
}
```

3.1.5 여러 줄에 걸쳐 메서드를 호출할 때, 마지막 인자에 개행을 추가한다.
```java
Command command = new Command(
    arg1,
    arg2
);
```

3.1.6 메서드 내부에서는 행동 단위 또는 의미가 바뀌는 지점에서 개행을 추가한다.
```java
void method() {
    User user = createUser();

    user.activate();

    return user;
}
```

### 3.2 Controller 

3.2.1 API Controller의 응답은 ResponseEntity만 사용한다.
```java
@PostMapping("/ping")
public ResponseEntity<String> ping() {
    return ResponseEntity.ok("pong");
}
```

### 3.3 stream 메서드는 점(.) 마다 개행한다.
```java
public List<ProductResponse> findAvailableProducts() {
    return productRepository.findAll()
            .stream()
            .filter(Product::isAvailable)
            .map(ProductResponse::from)
            .sorted(Comparator.comparing(ProductRespons
```  

### 3.4 Record 클래스 

3.4.1 파라미터에 어노테이션이 없는 경우 필드 사이에 개행을 두지 않는다.
```java
public record AvailableTimeResponse(
        long timeId, 
        LocalTime startAt, 
        boolean alreadyBooked
) {

}
```

3.4.2 파라미터에 어노테이션이 있는 경우 필드 사이에 개행 둔다.
```java
public record MemberReservationRequest(
        @NotNull(message = "예약 시간 id는 필수 값입니다.")
        @Positive
        Long memberId,

        @JsonFormat(shape = JsonFormat.Shape.STRING, pattern = "yyyy-MM-dd", timezone = "Asia/Seoul")
        @NotNull(message = "예약 날짜는 필수 값입니다.")
        LocalDate date,

        @NotNull(message = "예약 시간 id는 필수 값입니다.")
        @Positive
        Long timeId
) {

}
```

## Test 코드

### 4.1 Test 코드는 given, when, then 양식으로 작성한다.

4.1.1 ’ // ‘이후에 스페이스를 한번 사용한다.
```java
@Test
void 회원_생성_성공() {
    // given
    Member member = new Member("name");

    // when
    memberRepository.save(member);

    // then
    assertThat(member.getId()).isNotNull();
}
```

4.1.2 when과 then이 같이 있는 경우 // when // then 으로 주석을 작성한다. 
```java
@Test
void 없는_회원_조회시_예외가_발생한다() {
    // when // then
    assertThatThrownBy(() -> memberService.findById(-1L))
            .isInstanceOf(MemberNotFoundException.class);
}

```

### 4.2 @DisplayName을 쓰지 않고 메서드명을 한글로 작성한다.

4.2.1 띄어쓰기가 필요한 경우에는 언더바(_)를 사용하여 단어를 구분한다.
```java
@Test
void 회원_정보를_수정한다() {
    ...
}
```

4.2.2 메서드 이름은 명령형 어조로 작성한다.
```java
@Test
void 회원을_삭제한다() {
    ...
}
```

4.2.3 예외를 검증하는 테스트의 경우, ~_예외가_발생한다 형식으로 메서드 이름을 작성한다.
```java
@Test
void 존재하지_않는_상품이면_예외가_발생한다() {
    ...
}
```

### 4.3 여러번의 검증이 필요할 경우, assertSoftly를 사용한다.
```java
@Test
void 여러_필드를_검증한다() {
    SoftAssertions.assertSoftly(softly -> {
        softly.assertThat("abc").startsWith("a");
        softly.assertThat(10).isGreaterThan(5);
    });
}
```

## 5. 주석

### 5.1 주석은 필요시에만 작성한다.

### 5.2 함수 주석은 사유-param-return 순으로 작성한다.
```java
/**
 * 상품을 조회한다.
 *
 * @param id 조회할 상품의 ID
 * @return 조회된 상품
 */
public Product findProduct(Long id) {
    ...
}
```

### 5.3 한 줄 주석은 코드 위에 작성한다.
```java
// 이름 검증
if (name == null || name.isBlank()) {
    throw new IllegalArgumentException("이름은 필수입니다.");
}
```

## 6. DTO 컨벤션

### 6.1 DTO 클래스 이름은 XXXRequest, XXXResponse 형식으로 작성한다.
```java
public record ProductCreateRequest(
        @NotBlank String name,
        @NotNull Integer price
) {
}

```

### 6.2 요청 DTO에서는 **@NotNull, @NotBlank**만 사용해 유효성 검증을 수행한다.
```java
public record MemberUpdateRequest(
        @NotBlank String name,
        @NotBlank String email
) {
}

```

### 6.3 DTO는 record로 생성한다.
```java
public record ProductResponse(
        long productId,
        String name,
        int price
) {
}
```

## 7. DB 컨벤션

### 7.1 테이블

7.1.1 테이블명은 집합명사(collective noun) 사용을 권장한다.

예시) members, reservations

7.1.2 복수형 사용은 허용하지만, 가급적 단수형을 사용한다.

예시) staff, employee

7.1.3 tbl_과 같은 접두사는 사용하지 않는다.

예시) ❌ tbl_member → ✅ member

### 7.2 컬럼

7.2.1 항상 단수형을 사용한다.
```sql
CREATE TABLE member (
    member_id BIGINT PRIMARY KEY,
    name VARCHAR(255)
);
```

7.2.2 기본 키 이름을 단순히 id로 사용하지 않는다.
```sql
CREATE TABLE reservation (
    reservation_id BIGINT PRIMARY KEY,
    member_id BIGINT
);
```

7.2.3 항상 소문자로 작성한다.
```sql
CREATE TABLE reservation (
    reservation_id BIGINT PRIMARY KEY,
    date DATE
);
```

7.2.4 의미 전달이 어려운 경우 등 고유명사에 한해 예외를 허용한다.
```sql
CREATE TABLE kakao_user (
    kakao_user_id BIGINT PRIMARY KEY,
    kakao_id VARCHAR(255),
    nickname VARCHAR(255)
);
```

<p align="right"><i>Version 1.1</i></p>