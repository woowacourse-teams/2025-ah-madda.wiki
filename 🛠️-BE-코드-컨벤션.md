## 1. 공통 요건

### 1.1 IntelliJ Code Style은 [우테코 스타일](https://github.com/woowacourse/woowacourse-docs/blob/main/styleguide/java/intellij-java-wooteco-style.xml)을 적용한다.

## 2. 선언 
### 2.1 클래스 

2.1.1 클래스 상수, 멤버 변수, Static 메서드, Instatnce 메서드순으로 선언한다.

2.1.2 final은 기본적으로 붙이지 않는다. 필요한 경우에만 붙인다.

2.1.3 entity 클래스에는 equals, hashcode, toString을 기본적으로 선언하지 않는다. 필요한 경우에만 선언한다. 

## 3. 개행 
### 3.1 공통

3.1.1 첫번째 필드는 개행을 추가한뒤 선언한다.

3.1.2 매개변수 시그니처가 120줄이 넘어갈 경우, 인자당 개행을 추가한다.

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

3.1.5 여러 줄에 걸친 생성자 또는 메서드 호출 시, 닫는 괄호 )는 마지막 인자 다음 줄에 단독으로 배치한다.
```java
Command command = new Command(
    arg1,
    arg2
);
```

3.1.6 메서드 내부에서는 행동 단위나 의미(컨텍스트)가 바뀌는 지점에서 개행을 통해 코드를 시각적으로 구분한다.
```java
void method() {
    User user = createUser();

    user.activate();

    return user;
}
```

### 3.2 Controller 

3.2.1 API Controller의 응답을 생성할떄는 ResponseEnity만 사용한다. 

3.2.2 ResponseEntity에서 메서드 체이닝 마다 개행을 추가한다.
```java
@PostMapping("/logout")
public ResponseEntity<Void> logout(HttpServletResponse response) {
    responseHandler.expire(response);
    return ResponseEntity
               .ok()
               .build();
}
```

3.3.3 매개변수의 어노테이션은 한줄로 한다. 
```java
    @PostMapping("/signup")
    public ResponseEntity<MemberResponse> signUp(
            @RequestBody @Valid SignUpRequest signUpRequest,
            @RequestBody @Valid SignUpRequest signUp
    ) {

    }
```

### 3.3 stream 메서드는 점(.) 마다 개행한다.
```java
    public List<MyReservationInfo> findMyReservations(Member member) {
	      List<MemberReservation> memberReservation = memberReservationRepository.findByMemberId(member.getId());
        return memberReservation.stream()
                .map(this::add)
                .toList();
    }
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

4.1.2 when & then이 같이 있는 경우 // when // then 으로 주석을 작성한다. 

### 4.2 @DisplayName을 쓰지 않고 메서드명을 한글로 작성한다.

4.2.1 띄어쓰기가 필요한 경우에는 언더바(_)를 사용하여 단어를 구분한다.

4.2.2 메서드 이름은 명령형 어조로 작성한다.

4.2.3 예외를 검증하는 테스트의 경우, ~_예외가_발생한다 형식으로 메서드 이름을 작성한다.

### 4.3 assertAll 대신 assertSoftly를 사용한다.

## 5. 주석

### 5.1 주석은 필요시에만 작성한다.
```java
    /**
     * need some help
     * @param reservationTimeCreate
     * @return ReservationTimeResponse
     */
    @Transactional
    public ReservationTimeResponse create(ReservationTimeCreate reservationTimeCreate) {
        LocalTime time = reservationTimeCreate.startAt();
        if (reservationTimeRepository.existsByStartAt(time)) {
            throw new BadRequestException(ErrorType.DUPLICATED_RESERVATION_TIME_ERROR);
        }

        ReservationTime reservationTime = new ReservationTime(time);
        return ReservationTimeResponse.from(reservationTimeRepository.save(reservationTime));
    }
```

### 5.2 함수 주석은 사유-param-return 순으로 작성한다.

### 5.3 한 줄 주석은 주석이 필요한 코드 위에 작성한다.
```java
    /**
     * need some help
     * @param reservationTimeCreate
     * @return
     */
    @Transactional
    public ReservationTimeResponse create(ReservationTimeCreate reservationTimeCreate) {
        LocalTime time = reservationTimeCreate.startAt();
        if (reservationTimeRepository.existsByStartAt(time)) {
            throw new BadRequestException(ErrorType.DUPLICATED_RESERVATION_TIME_ERROR);
        }
        // 도와줘 냥인 제발...
        ReservationTime reservationTime = new ReservationTime(time); 
        return ReservationTimeResponse.from(reservationTimeRepository.save(reservationTime));
    }
```

## 6. DTO 컨벤션

### 6.1 DTO 클래스 이름은 XXXRequest, XXXResponse 형식으로 작성한다.
### 6.2 요청 DTO에서는 **@NotNull, @NotBlank**만 사용해 유효성 검증을 수행한다.
### 6.3 DTO는 **record**를 이용해 생성한다.

## 7. 도메인 컨벤션 

### 7.1 도메인에서도 null 검증을 진행한다.

## 8. DB 컨벤션

### 8.1 테이블

8.1.1 테이블명은 집합명사(collective noun) 사용을 권장한다.

8.1.2 복수형 사용은 허용하지만, 가급적 단수형을 사용한다. 예) staff, employee

8.1.3 tbl_과 같은 접두사는 사용하지 않는다.

### 8.2 컬럼

8.2.1 항상 단수형을 사용한다.

8.2.2 **기본 키(PK)**로 id 단독 사용은 지양한다.

8.2.3 항상 소문자로 작성한다.

8.2.4 의미 전달이 어려운 경우 등 고유명사에 한해 예외를 허용한다.

<p align="right"><i>Version 1.0</i></p>