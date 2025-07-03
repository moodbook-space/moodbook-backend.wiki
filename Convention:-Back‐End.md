
## 코드 작성

- 최소한의 기능단위로 테스트 코드 작성하기
- 최소한의 기능단위로 커밋 메세지 작성하기

## 개발 절차 (예시)
```
github issue 생성하기 
→ feature/login branch 생성 
→ 로그인 기능 코드 추가 
→ add, commit
→ feature/login push 
→ pr 생성 
→ 코드 리뷰, 충돌 검사 
→ dev로 merge
→ feature/login 삭제
```

## 코드 스타일

[인텔리제이 코딩 컨벤션 설정](https://055055.tistory.com/97)

## 엔티티 작성 규칙

- 생성자 주입 + 빌더 패턴
- getter 사용가능
- setter 가급적 사용 금지 → setter 필요시 메서드 새로 생성하기
- 메서드명 set… 금지!
- Entity에는 @Data 어노테이션 사용하지 않기, DTO에는 사용해도 괜찮음
  - 참고링크: https://medium.com/mo-zza/data-%EC%96%B4%EB%85%B8%ED%85%8C%EC%9D%B4%EC%85%98-%EC%82%AC%EC%9A%A9%ED%95%B4%EC%95%BC-%EB%90%98%EB%82%98-34d04fb23fea


## 패키지 Naming (예시)

- config
- controller
- dto
- entity
- repository
- service
- enum
- util

