
## 1. DB

### ✅ 장점
- 정규화 및 무결성 유지
  - 모든 주요 엔티티(Users, Study, Book, Question, Notice 등)가 분리되어 있어 정규화가 잘 이루어짐
    - `users`, `study`, `book`, `question` 등이 별도의 테이블로 구성됨
    - 중복 데이터 발생 가능성을 고려한 동시에 데이터의 무결성을 유지할 수 있도록 구성됨
  - `FOREIGN KEY`를 활용하여 관계를 명확하게 정의
    - `study.user_id` -> `user_id` (스터디 생성자는 반드시 유효한 사용자여야 함)
- 역할(Role) 및 상태(State) 관리 명시
  - `study_member` 테이블에서 `role(LEADER, MEMBER, WAITING)`을 관리하여 스터디 그룹 내 역할을 명확하게 구분
  - `user_answer.evaluation (EVALUATION_BEFORE, EVALUATION_DONE, EVALUATION_SOSO, EVALUATION_UNKNOWN)` 을 활용하여 사용자의 문제 평가 상태를 저장
- 확장성을 고려한 좋아요(Like) 및 댓글(Comment) 기능 분리
  - `notice_comment`, `question_comment`, `book_comment` 등으로 각각의 도메인에서 댓글을 관리
  - `*_comment_like` 테이블을 별도로 분리하여 좋아요(Like) 기능을 독립적으로 관리
    - 댓글이 많아져도 성능 저하 없이 확장 가능 (ex. `question_comment_like (quecomment_id, user_id)`
- 사용자 북마크 및 문제집 관리 기능
  - `bookmark` 테이블을 통해 사용자가 문제집을 북마크할 수 있도록 설계
  - `user_book`을 통해 사용자가 어떤 문제집을 보유하고 있는지 확인 가능(마이페이지에서 관리하도록 구현)

### ⚠️ 개선할 점 및 성능 최적화
- `ON DELETE CASCADE` 정책 적용 검토
  - 예를 들어 `users`를 삭제할 경우, 관련된 `bookmark`, `study_member`, `user_book`, `user_answer` 등의 데이터를 자동 삭제하는 정책이 필요
  - 이를 통해 데이터 정합성을 유지할 수 있음
  - 하지만 `ON DELETE CASCADE`를 과도하게 사용할 경우 부모 삭제 시 연쇄적으로 많은 데이터가 삭제될 위험이 있어 데이터 무결성을 유지하며 유연하게 처리할 수 있도록 `ON DELETE SET NULL`을 활용하는 것이 좋음

- `INDEX` 추가 검토
  - `book_id`, `question_id`, `study_id` 등 자주 조회되는 컬럼에 적절한 인덱스를 설정하면 성능을 향상 시킬 수 있음

<details>
<summary> index.sql </summary>

``` sql
CREATE INDEX idx_study_user ON study(user_id);
CREATE INDEX idx_book_user ON book(user_id);
CREATE INDEX idx_question_book ON question(book_id);    
```
</details>


- `ENUM` 대신 `CODE TABLE` 사용 고려
  - `ENUM`은 값이 고정되어 있기 때문에 새로운 카테고리를 추가하려면 DB 스키마의 변경이 필요함
  - 별도의 코드 테이블을 만들어 관리하면 확장성이 뛰어나고 유지보수가 용이함
  - 이후 `study` 테이블에서 `category`를 참조하도록 변경
<details>
<summary> category.sql </summary>

``` sql
CREATE TABLE category (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL UNIQUE
); 
```
</details>
<details>
<summary> edit.sql </summary>

``` sql
ALTER TABLE study ADD COLUMN category_id INT;
ALTER TABLE study ADD FOREIGN KEY (category_id) REFERENCES category(id);    
```
</details>

- `soft delete` 적용 고려
  - 현재 `is_deleted` 컬럼이 일부 테이블에만 존재함(`notice`, `notice_comment`, `bookmark`)
  - 일부 테이블에서만 `is_deleted` 컬럼을 사용할 경우 삭제 방식이 일관되지 않아 관리가 어려움
  - 모든 테이블에 `is_delted BOOLEAN DEFAULT FALSE`를 추가하고, DELETE 대신 UPDATE로 is_deleted 값을 변경하는 방식 사용
  - 데이터 삭제 시 `hard delete` 보다 `soft delete`를 사용하면 복구가 가능하고 데이터 무결성을 유지할 수 있음

<details>
<summary> example.sql </summary>

``` sql
UPDATE study SET is_deleted = TRUE WHERE id = 1;   
```
</details>

<br/>

## 2. Github 

### ✅ 장점
- Github Project 를 활용하여 Github의 Issue, Commit, Push, Pull Request 기능과 연동하여 프로젝트의 전반적인 관리 수행
- Github Action 을 활용한 Frontend, Backend 배포 자동화 구축
- Git 브랜치 전략을 사전에 수립하여 브랜치별 역할 분리 및 실시간 코드 관리
- 이슈 템플릿을 생성하여 이슈 발행 시 일관성 있는 내용을 작성할 수 있도록 구성
- 코드 리뷰를 통해 작성한 코드의 내용과 날짜를 팀원들과 공유

### ⚠️ 개선할 점
- 간혹 PR을 올릴 때 작업 단위별로 올리지 않고 작업한 내용을 한꺼번에 commit/push 하는 바람에 코드 리뷰에 많은 시간을 허비하는 경우가 발생
  - PR을 한꺼번에 올리게 되면 코드 리뷰할 때 확인해야 할 내용이 많아지기 때문에 질 좋은 코드 리뷰가 어려울 수 있음
  - 작은 단위로 나눠서 코드를 분석하고 수정하는 작업을 통해 문제와 오류를 더 빨리 찾아낼 수 있음
- 코드 리뷰가 마치 통과/미통과인 것처럼 인식되는 경우가 있었음
  - 코드 리뷰는 개발자가 개발을 잘할 수 있도록 서로의 문제점을 공유하며 효율적이고 유연한 코드를 작성하기 위한 과정임
  - 코드 리뷰가 단순히 개발 업무를 다 끝냈다는 식의 개념으로 인식이 되어서는 안 된다는 생각이 들었음
  - 코드 리뷰는 개발에 있어 생각의 폭을 넓히고 개발자 개인의 역량을 발전시키기 위한 목적으로 하는 것임을 인식해야 함

<br/>

## 3. Code(JPA, Redis, Java...)

### 1️⃣ StudyService 코드의 장점과 개선할 점
<details>
<summary> StudyServiceImpl.java </summary>

``` java
package com.dodream.study.service;

import com.dodream.common.enumtype.Category;
import com.dodream.common.exception.BaseException;
import com.dodream.common.exception.ErrorCode;
import com.dodream.study.domain.StudyRequest;
import com.dodream.study.domain.StudyResponse;
import com.dodream.study.domain.StudyUpdateRequest;
import com.dodream.study.domain.StudyUpdateResponse;
import com.dodream.study.entity.Study;
import com.dodream.study.entity.StudyMember;
import com.dodream.study.enumtype.RoleEnum;
import com.dodream.study.repository.StudyMemberRepository;
import com.dodream.study.repository.StudyRepository;
import com.dodream.user.entity.User;
import com.dodream.util.CustomPageImpl;
import java.time.LocalDateTime;
import java.util.Arrays;
import java.util.List;
import java.util.Optional;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.cache.annotation.Cacheable;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageImpl;
import org.springframework.data.domain.Pageable;
import org.springframework.data.domain.Sort;
import org.springframework.http.ResponseEntity;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
@Slf4j
@RequiredArgsConstructor
public class StudyServiceImpl implements StudyService {

    private final StudyRepository studyRepository;
    private final StudyMemberRepository studyMemberRepository;

    private String getStatusStudyMember(Long studyId, Long userId) {
        Optional<RoleEnum> role = studyMemberRepository.findRoleByStudyIdAndUserId(studyId, userId);
        return role.map(RoleEnum::getRole).orElse(null);
    }

    // 메인 페이지 스터디 조회 (12개씩) - 비회원 + 회원 포함
    @Override
    @Transactional(readOnly = true)
    public Page<StudyResponse> getStudyList(User loginedUser, Pageable pageable, String category) {
        List<String> roles = Arrays.asList(RoleEnum.ROLE_MEMBER.getRole(), RoleEnum.ROLE_LEADER.getRole());
        Page<StudyResponse> studyList;

        if (category != null) {
            // 카테고리별 조회
            try {
                studyList = studyRepository.findByStudyCategory(pageable, Category.valueOf(category), roles);
            } catch (IllegalArgumentException e) {
                throw new BaseException(ErrorCode.STUDY_CATEGORY_ERROR);
            }
        } else {
            studyList = studyRepository.findAllStudy(pageable);
        }

        if (loginedUser != null) {
            studyList.getContent().forEach(study ->
                study.setStatus(getStatusStudyMember(study.getId(), loginedUser.getId()))
            );
        }

        return new CustomPageImpl<>(studyList.getContent(), pageable, studyList.getTotalElements());
    }

    // 검색어 (제목 + 내용 or 작성자) 조회
    @Override
    @Transactional(readOnly = true)
    @Cacheable(value = "studySearch",
        key = "#keyword + '_' + (#loginedUser != null ? #loginedUser.id : 'guest')",
        unless = "#result.isEmpty()")
    public Page<StudyResponse> searchStudiesByKeyword(Pageable pageable, User loginedUser, String keyword) {
        try {
            List<String> roles = Arrays.asList(RoleEnum.ROLE_MEMBER.getRole(), RoleEnum.ROLE_LEADER.getRole());
            Page<StudyResponse> studyList =
                studyRepository.findStudiesByTitleDescriptionOrUsername(pageable, keyword, roles);

            // 로그인한 사용자가 있을 경우 role 조회 및 설정
            if (loginedUser != null) {
                studyList.getContent().forEach(study ->
                    study.setStatus(getStatusStudyMember(study.getId(), loginedUser.getId()))
                );
            }

            return new CustomPageImpl<>(studyList.getContent(), pageable, studyList.getTotalElements());
        } catch (IllegalArgumentException e) {
            throw new BaseException(ErrorCode.STUDY_SEARCH_NOT_FOUND);
        }
    }

    @Override
    @Transactional
    public StudyResponse addStudy(User user, StudyRequest studyRequest) {
        Study study = studyRequest.toEntity(user);
        Study savedStudy = studyRepository.save(study);

        StudyMember studyMember = StudyMember.builder()
            .user(user)
            .study(savedStudy)
            .role(RoleEnum.ROLE_LEADER)
            .joinDate(LocalDateTime.now())
            .build();

        studyMemberRepository.save(studyMember);

        return StudyResponse.builder()
            .id(savedStudy.getId())
            .userId(savedStudy.getUser().getId())
            .title(savedStudy.getTitle())
            .username(user.getUsername())
            .description(savedStudy.getDescription())
            .userCount(0L)
            .createdAt(savedStudy.getCreatedAt())
            .updatedAt(savedStudy.getUpdatedAt())
            .category(Category.valueOf(savedStudy.getCategory().name()))
            .build();
    }

    @Override
    @Transactional
    public void deleteStudy(User user, Long id) {
        Study study = getStudy(id);
        checkUserRole(study.getId(), user);

        studyRepository.delete(study);
    }

    private Study getStudy(Long id) {
        return studyRepository.findById(id)
            .orElseThrow(() -> new BaseException(ErrorCode.STUDY_NOT_FOUND));
    }

    @Override
    @Transactional
    public StudyUpdateResponse updateStudy(User user, Long id,
        StudyUpdateRequest studyUpdateRequest) {
        Study study = getStudy(id);
        checkUserRole(study.getId(), user);
        study.updateStudy(studyUpdateRequest.getTitle(), studyUpdateRequest.getDescription());

        return StudyUpdateResponse.builder()
            .id(study.getId())
            .title(study.getTitle())
            .description(study.getDescription())
            .build();
    }

    // 내가 참여중인 스터디 조회 (스터디 제목, 유저명, 스터디 참가 인원수)
    // StudyMemberRepository를 통해 ROLE_MEMBER 또는 ROLE_LEADER에 해당하는 스터디 조회
    @Override
    @Transactional(readOnly = true)
    public Page<StudyResponse> getMyStudyList(Pageable pageable, User user) {
        Page<StudyResponse> myStudyList = studyMemberRepository.findByUserAndRoleIn(pageable, user,
            List.of(RoleEnum.ROLE_MEMBER, RoleEnum.ROLE_LEADER));

        List<StudyResponse> studyResponse = myStudyList.stream()
            .map(study -> StudyResponse.builder()
                .id(study.getId())
                .userId(study.getUserId())
                .title(study.getTitle())
                .category(study.getCategory())
                .description(study.getDescription())
                .username(study.getUsername())
                .userCount(study.getUserCount())
                .profileImage(study.getProfileImage())
                .updatedAt(study.getUpdatedAt())
                .createdAt(study.getCreatedAt())
                .build())
            .toList();

        return new CustomPageImpl<>(studyResponse, pageable, myStudyList.getTotalElements());
    }

    // 인기 스터디 조회
    @Override
    @Transactional(readOnly = true)
    @Cacheable(value = "popularStudyList")
    public Page<StudyResponse> getPopularStudyList(Pageable pageable, User loginedUser, Long userCount) {
        List<String> roles = Arrays.asList(RoleEnum.ROLE_MEMBER.getRole(), RoleEnum.ROLE_LEADER.getRole());
        Page<StudyResponse> studyList = studyRepository.findAllStudyWithMemberCount(pageable, roles);

        // 로그인한 사용자가 있을 경우 role 조회 및 설정
        if (loginedUser != null) {
            studyList.getContent().forEach(study ->
                study.setStatus(getStatusStudyMember(study.getId(), loginedUser.getId()))
            );
        }

        return new CustomPageImpl<>(studyList.getContent(), pageable, studyList.getTotalElements());
    }

    @Override
    @Transactional(readOnly = true)
    public StudyResponse findStudy(Long id, User user) {
        Study study = studyRepository.findById(id)
            .orElseThrow(() -> new BaseException(ErrorCode.STUDY_NOT_FOUND));

        StudyMember studyMember = studyMemberRepository.findByStudyAndUser(study, user)
            .orElseThrow(() -> new BaseException(ErrorCode.STUDY_MEMBER_NOT_FOUND));

        if (studyMember.getRole() != RoleEnum.ROLE_MEMBER && studyMember.getRole() != RoleEnum.ROLE_LEADER) {
            throw new BaseException(ErrorCode.ACCESS_DENIED);
        }

        return StudyResponse.builder()
            .id(study.getId())
            .title(study.getTitle())
            .userId(study.getUser().getId())
            .username(study.getUser() != null ? study.getUser().getUsername() : null)
            .profileImage(study.getUser() != null ? study.getUser().getProfileImage() : null)
            .description((study.getDescription()))
            .category(study.getCategory())
            .updatedAt(study.getUpdatedAt())
            .createdAt(study.getCreatedAt())
            .userCount(study.getStudyMembers().stream().count())
            .build();
    }

    @Override
    @Transactional(readOnly = true)
    public String existStudy(Long id, User user) {
        return studyMemberRepository.findRoleByStudyIdAndUser(id, user).orElse(null);
    }

    private void checkUserRole(Long study, User user) {
        Optional<RoleEnum> role =
            studyMemberRepository.findRoleByStudyIdAndUserId(study, user.getId());

        // 권한이 ROLE_LEADER 일 때 수정, 삭제 가능!
        if (role.isEmpty() || role.get() != RoleEnum.ROLE_LEADER) {
            throw new BaseException(ErrorCode.ACCESS_DENIED);
        }
    }
}
    
```
</details>

**✅ 장점**
- `@Transactional`, `@Cacheable` 등의 어노테이션을 사용하여 코드의 역할을 명확하게 구분
- `Optional`을 활용하여 null 처리를 안전하게 수행
- `StudyResponse`, `StudyUpdateResponse` 등의 DTO를 활용하여 응답 데이터를 일관되게 관리
- @Cacheable을 사용하여 자주 조회되는 데이터를 캐싱하여 성능 개선
- 커스텀 페이지 구현 `CustomPageImpl<>`을 활용하여 응답 데이터를 일관된 형태로 반환

**⚠️ 개선할 점**
- `checkUserRole()` 예외 메시지 개선
  - 현재 `ACCESS_DENIED` 예외만 발생시키는데, 더 구체적인 메시지를 제공하면 디버깅이 용이함
  - 예: `해당 스터디의 리더만 수정/삭제할 수 있습니다.`
<details>
<summary> example.java </summary>

``` java
private void checkUserRole(Long study, User user) {
    Optional<RoleEnum> role =
        studyMemberRepository.findRoleByStudyIdAndUserId(study, user.getId());

    if (role.isEmpty() || role.get() != RoleEnum.ROLE_LEADER) {
        throw new BaseException(ErrorCode.ACCESS_DENIED);
    }
}    
```
</details>

- @Cacheable 키 값 통일
  - `loginedUser`를 `logingedUser.getId()`로 저장 시 일관적인 키 관리가 가능
<details>
<summary> example.java </summary>

``` java
@Cacheable(value = "studySearch", key = "#keyword + '_' + (#loginedUser != null ? #loginedUser.id : 'guest')")    
```
</details>

<br/>

### 2️⃣ StudyRepository 코드의 장점과 개선할 점
<details>
<summary> StudyRepository.java </summary>

``` java
package com.dodream.study.repository;

import com.dodream.common.enumtype.Category;
import com.dodream.study.domain.StudyResponse;
import com.dodream.study.entity.Study;
import java.util.List;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;

@Repository
public interface StudyRepository extends JpaRepository<Study, Long> {
    Study findByCategory(Category category);

    List<Study> findByTitleContainsOrDescriptionContainsOrderByTitleAsc(
        String titleKeyword, String descriptionKeyword);

    /* 스터디 카테고리별로 검색 */
    @Query("SELECT new com.dodream.study.domain.StudyResponse(s.id, s.user.id, s.title, s.user.username, s.user.profileImage, "
        + "s.description, s.category, null, s.updatedAt, s.createdAt, "
        + "(SELECT COUNT(sm) FROM StudyMember sm WHERE sm.study.id = s.id and sm.role IN :roles)) "
        + "FROM Study s "
        + "WHERE (:category IS NULL OR s.category = :category) ")
    Page<StudyResponse> findByStudyCategory(Pageable pageable, @Param("category") Category category, @Param("roles") List<String> roles);

    /* 스터디 키워드(제목 + 내용 or 사용자) 로 검색 */
    @Query("SELECT new com.dodream.study.domain.StudyResponse(s.id, s.user.id, s.title, s.user.username, s.user.profileImage, "
        + "s.description, s.category, null, s.updatedAt, s.createdAt,"
        + "(SELECT COUNT(sm) FROM StudyMember sm WHERE sm.study.id = s.id and sm.role IN :roles)) "
        + "FROM Study s "
        + "WHERE LOWER(s.title) LIKE LOWER(CONCAT('%', :keyword, '%')) "
        + "OR LOWER(s.description) LIKE LOWER(CONCAT('%', :keyword, '%')) "
        + "OR LOWER(s.user.username) LIKE LOWER(CONCAT('%', :keyword, '%'))")
    Page<StudyResponse> findStudiesByTitleDescriptionOrUsername(Pageable pageable, @Param("keyword") String keyword, @Param("roles") List<String> roles);

    /* 스터디 전체 조회 */
    @Query("SELECT new com.dodream.study.domain.StudyResponse(s.id, s.user.id, s.title, s.user.username, s.user.profileImage, "
        + "s.description, s.category, null, s.updatedAt, s.createdAt, "
        + "(SELECT COUNT(sm) FROM StudyMember sm WHERE sm.study.id = s.id)) FROM Study s")
    Page<StudyResponse> findAllStudy(Pageable pageable);

    /* 인기 스터디 조회 */
    @Query("SELECT new com.dodream.study.domain.StudyResponse(s.id, s.user.id, s.title, s.user.username, s.user.profileImage, "
        + "s.description, s.category, null, s.updatedAt, s.createdAt as update, "
        + "(SELECT COUNT(sm) FROM StudyMember sm WHERE sm.study.id = s.id and sm.role IN :roles) as count ) FROM Study s "
        + "ORDER BY count DESC, update DESC ")
    Page<StudyResponse> findAllStudyWithMemberCount(Pageable pageable, @Param("roles") List<String> roles);
}    
```
</details>

**✅ 장점**
- JPQL을 활용한 최적화된 쿼리 작성
  - `StudyResponse` DTO를 직접 조회하는 방식을 사용하여 엔티티 전체를 조회하지 않고 필요한 데이터만 가져오는 방식으로 최적화
  - 서브쿼리를 활용하여 `StudyMember`테이블에서 특정 역할을 가진 멤버 수를 바로 조회하여 추가적인 연산을 줄임
- 검색 기능의 확장성
  - `findStudiesByTitleDescriptionOrUsername()`메서드를 통해 `title`, `description`, `username`을 동시에 검색할 수 있어 유저의 검색 편의성 고려
  - LOWER() 함수 사용하여 대소문자 구분하지 않고 검색 가능하도록 처리
- 카테고리 및 인기 스터디 정렬
  - `findByStudyCategory()`, `findAllStudyWithMemberCount()`에서 정렬 기준을 설정하여 유의미한 데이터(스터디 가입자 수 기준 인기 스터디)를 조회할 수 있음
- 가독성 및 유지보수성 고려
  - `@Query` 어노테이션 활용하여 데이터 조회 로직을 명확하게 표현
  - `@Param`을 활용하여 파라미터를 명확히 지정하여 가독성 높임

**⚠️ 개선할 점**
- 서브쿼리 성능 문제
  - `StudyMember` 테이블을 조회하는 서브쿼리 가 여러 번 실행될 가능성이 높아, 성능 저하를 초래할 수 있음
    - `SELECT COUNT(sm) FROM StudyMember sm WHERE sm.study.id = s.id`
  - `JOIN FETCH` 또는 `LEFT JOIN`을 사용하여 StudyMember 테이블을 한 번의 조인으로 가져오는 방식 고려
<details>
<summary> solution.java </summary>

``` java
@Query("SELECT s, COUNT(sm) FROM Study s "
     + "LEFT JOIN StudyMember sm ON sm.study = s AND sm.role IN :roles "
     + "GROUP BY s")
Page<StudyResponse> findAllStudyWithMemberCountOptimized(Pageable pageable, @Param("roles") List<String> roles);
    
```
</details>  

- 동적 쿼리 적용 고려
  - 현재 `category` 검색과 키워드 검색 시 `@Query`를 사용하지만, 특정 조건이 없을 때에도 SQL이 실행됨
  - `QueryDSL`을 사용하여 동적 쿼리를 적용하면 조건에 따라 더 유연한 검색이 가능함 (추후 조건에 부합한 조회 기능 개발시 QueryDSL 활용 고려)

<br/>

### 3️⃣ StudyController 코드의 장점과 개선할 점
<details>
<summary> StudyController.java </summary>

``` java
package com.dodream.study.controller;

import com.dodream.study.domain.NoticeRequest;
import com.dodream.study.domain.StudyMemberResponse;
import com.dodream.study.domain.StudyRequest;
import com.dodream.study.domain.StudyResponse;
import com.dodream.study.domain.StudyUpdateRequest;
import com.dodream.study.domain.StudyUpdateResponse;
import com.dodream.study.entity.StudyMember;
import com.dodream.study.service.StudyService;
import com.dodream.user.entity.User;
import java.util.List;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.domain.Sort;
import org.springframework.data.domain.Sort.Direction;
import org.springframework.data.web.PageableDefault;
import org.springframework.http.ResponseEntity;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.web.bind.annotation.DeleteMapping;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PatchMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequiredArgsConstructor
@RequestMapping("/api/study")
public class StudyController {

    private final StudyService studyService;

    // 스터디 전체 조회 (최신순 조회 + 카테고리별 전체 조회)
    @GetMapping("")
    public ResponseEntity<Page<StudyResponse>> getStudyList(
        @PageableDefault(page = 0, size = 12, sort = "createdAt",
            direction = Sort.Direction.DESC) Pageable pageable,
        @AuthenticationPrincipal User user,
        @RequestParam(value = "category", required = false) String category) {
        Page<StudyResponse> response = studyService.getStudyList(user, pageable, category);
        return ResponseEntity.ok(response);
    }

    // 인기 스터디 조회
    @GetMapping("/popular")
    public ResponseEntity<Page<StudyResponse>> getPopularStudyList(
        @PageableDefault(page = 0, size = 4, sort = "createdAt",
            direction = Sort.Direction.DESC) Pageable pageable,
        @AuthenticationPrincipal User user,
        @RequestParam(value = "sortByUserCount", required = false) Long userCount) {
        Page<StudyResponse> response = studyService.getPopularStudyList(pageable, user, userCount);
        return ResponseEntity.ok(response);
    }

    // 스터디 검색 조회 - updatedAt으로 DoDream에 수정
    @GetMapping("/search")
    public ResponseEntity<Page<StudyResponse>> searchStudies(
        @PageableDefault(page = 0, size = 12, sort = "updatedAt",
            direction = Sort.Direction.DESC) Pageable pageable,
        @AuthenticationPrincipal User user,
        @RequestParam(value = "keyword", required = false) String keyword) {
        Page<StudyResponse> response = studyService.searchStudiesByKeyword(pageable, user, keyword);
        return ResponseEntity.ok(response);
    }

    // 내가 참여중인 스터디 조회 (나의 스터디 멤버 상태가 Member or Leader 인 경우)
    @GetMapping("/my")
    public ResponseEntity<Page<StudyResponse>> getMyStudy(
        @PageableDefault(page = 0, size = 5, sort = "joinDate",
            direction = Direction.DESC) Pageable pageable, @AuthenticationPrincipal User user) {
        Page<StudyResponse> response = studyService.getMyStudyList(pageable, user);
        return ResponseEntity.ok(response);
    }

    // 스터디 생성
    @PostMapping("")
    public ResponseEntity<StudyResponse> createStudy(@AuthenticationPrincipal User user,
        @RequestBody StudyRequest studyRequest) {
//        studyRequest.setUsername(user.getUsername());
        StudyResponse studyResponse = studyService.addStudy(user, studyRequest);
        return ResponseEntity.ok(studyResponse);
    }

    // 스터디 개별 조회
    @GetMapping("/{id}")
    public ResponseEntity<StudyResponse> getStudyById(@PathVariable("id") Long id,
        @AuthenticationPrincipal User user) {
        StudyResponse study = studyService.findStudy(id, user);
        return ResponseEntity.ok(study);
    }

    // 스터디 참여 여부
    @GetMapping("/participate/{id}")
    public ResponseEntity<String> getStudyParticipate(@PathVariable("id") Long id,
        @AuthenticationPrincipal User user) {
        return ResponseEntity.ok(studyService.existStudy(id, user));
    }


    // 스터디 삭제
    @DeleteMapping("/{id}")
    public ResponseEntity<StudyResponse> deleteStudy(@AuthenticationPrincipal User user,
        @PathVariable("id") Long id) {
        studyService.deleteStudy(user, id);
        return ResponseEntity.noContent().build();
    }

    // 스터디 수정
    @PatchMapping("/{id}")
    public ResponseEntity<StudyUpdateResponse> updateStudy(@AuthenticationPrincipal User user,
        @PathVariable("id") Long id, @RequestBody StudyUpdateRequest studyUpdateRequest) {
        StudyUpdateResponse updateResponse = studyService.updateStudy(user, id ,studyUpdateRequest);
        return ResponseEntity.ok(updateResponse);
    }

}
    
```
</details>

**✅ 장점**
- 도메인과 역할 구분
  - `/api/study` 경로에 대해 스터디 관련 CRUD 및 조회 기능 제공에 대한 컨트롤러로, 목적을 분명하게 정의함
  - RESTful API 원칙을 따르고 있으며, HTTP 메서드를 적절하게 활용
- Spring Security를 활용한 인증 처리
  - `@AuthenticationPrincipal User user`를 통해 현재 로그인한 사용자의 정보를 컨트롤러에서 직접 받아옴
  - 서비스 계층에서 사용자의 권한을 확인하여 적절한 요청을 수행하도록 설계
- 페이징(Pageable) 처리
  - `@PageableDefault`를 활용하여 기본 페이지 크기, 정렬 기준 지정
  - `Page<StudyResponse>`를 반환하도록 설계하여 대량의 데이터를 효율적으로 처리하도록 설계


**⚠️ 개선할 점**
- `@RequestParam(value = "category", required = false)`의 데이터 타입 명확화
  - 현재 `category`가 String 타입으로 처리되고 있는데, 실제 `Category` Enum을 사용하는 경우 변환이 필요
  - `@RequestParam Category category`형태로 변경하고, 예외 발생 시 적절한 에러 핸들링을 추가하는 것이 좋을 것으로 판단

<br/>

### 4️⃣ Study Entity의 설명 및 개선할 점
<details>
<summary> Study.java </summary>

``` java
package com.dodream.study.entity;

import com.dodream.common.enumtype.Category;
import com.dodream.user.entity.User;
import com.fasterxml.jackson.databind.annotation.JsonDeserialize;
import com.fasterxml.jackson.databind.annotation.JsonSerialize;
import com.fasterxml.jackson.datatype.jsr310.deser.LocalDateTimeDeserializer;
import com.fasterxml.jackson.datatype.jsr310.ser.LocalDateTimeSerializer;
import jakarta.persistence.CascadeType;
import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.EntityListeners;
import jakarta.persistence.EnumType;
import jakarta.persistence.Enumerated;
import jakarta.persistence.FetchType;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.JoinColumn;
import jakarta.persistence.ManyToOne;
import jakarta.persistence.OneToMany;
import jakarta.persistence.Table;
import java.time.LocalDateTime;
import java.util.List;
import lombok.AccessLevel;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Getter;
import lombok.NoArgsConstructor;
import lombok.Setter;
import org.hibernate.annotations.DynamicUpdate;
import org.springframework.data.annotation.CreatedDate;
import org.springframework.data.annotation.LastModifiedDate;
import org.springframework.data.jpa.domain.support.AuditingEntityListener;

@Entity
@Table(name = "study")
@EntityListeners(AuditingEntityListener.class)
@AllArgsConstructor(access = AccessLevel.PROTECTED)
@NoArgsConstructor(access = AccessLevel.PROTECTED)
@Getter
@Setter
@Builder
public class Study {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(updatable = false)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "user_id", nullable = false)
    private User user;

    @Column(nullable = false)
    private String title;

    @Column(nullable = false)
    @Enumerated(EnumType.STRING)
    @Builder.Default
    private Category category = Category.CATEGORY_ETC;

    @Column(nullable = false)
    private String description;

    @CreatedDate
    @JsonSerialize(using = LocalDateTimeSerializer.class)
    @JsonDeserialize(using = LocalDateTimeDeserializer.class)
    @Column(name = "created_at")
    private LocalDateTime createdAt;

    @LastModifiedDate
    @Column(name = "updated_at")
    private LocalDateTime updatedAt;

    @OneToMany(mappedBy = "study", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<Notice> notices;

    @OneToMany(mappedBy = "study", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<StudyMember> studyMembers;

    @OneToMany(mappedBy = "study", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<StudyUserAnswer> studyUserAnswers;

    public void updateStudy(String title, String description) {
        this.title = title;
        this.description = description;
    }
}    
```
</details>

**✅ 장점**
- `@EntityListeners(AuditingEntityListener.class)` -> 자동 생성일(createdAt)과 수정일(updatedAt) 관리
- `@AllArgsConstructor(access = AccessLevel.PROTECTED)`, `@NoArgsConstructor(access = AccessLevel.PROTECTED)`
  - 객체 생성을 제한하여 `Builder`패턴을 통해서만 객체 생성 유도
- `@ManyToOne(fetch = FetchType.LAZY)`
  - 지연 로딩(LAZY) 사용: 스터디 객체 조회 시 `user`를 즉시 가져오지 않고 필요할 때 가져옴 -> 성능 최적화
- `@JoinColumn(name = "user_id", nullable = false)`
  - 외래 키(FK)인 `user_id`를 생성
  - 스터디 생성자는 반드시 존재하므로 `nullable = false` 설정
- `@JsonSerialize`, `@JsonDeserialize`
  - Jackson을 사용하여 LocalDateTime을 JSON 직렬화/역직렬화 가능하도록 설정
- 연관관계 설정(@OneToMany, cascade, orphanRemoval)
  - `@OnetoMany(mappedBy = "study")`
     - `mappedBy = "study"` -> 연관관계의 주인은 `Notice`엔티티의 `study`필드
     - 즉, `Notice`엔티티가 `Study`를 참조하며 외래 키(`study_id`)를 가짐
  - `cascade = CascadeType.ALL`
     - 부모(`Study`)엔티티가 변경될 때 자식(`Notice`)엔티티도 함께 변경됨
     - `Study`가 삭제되면 관련된 `Notice`들도 자동 삭제됨
  - `orphanRemoval = true`
     - 부모(`Study`)에서 `Notice`를 삭제하면 DB에서도 삭제됨
     - `study.getNotices().remove(notice)` 하면 DB에서도 삭제됨

**⚠️ 개선할 점**
- 현재 `category`필드는 `@Column(nullable = false)`이 없어서 DB에 NULL이 들어갈 수 있음
  - `category`필드의 `@Column`설정 추가
<details>
<summary> Study.java </summary>
@Column(nullable = false)
@Enumerated(EnumType.STRING)
@Builder.Default
private Category category = Category.CATEGORY_ETC;
``` java
    
```
</details>

- `fetch = FetchType.LAZY`추가 (`@OneToMany`)
  - `@OneToMany`는 기본적으로 즉시 로딩(EAGER)이므로 불필요한 쿼리 실행을 방지하려면 `fetch = FetchType.LAZY`를 명시하는 것이 좋음
<details>
<summary> Study.java </summary>

``` java
@OneToMany(mappedBy = "study", fetch = FetchType.LAZY, cascade = CascadeType.ALL, orphanRemoval = true)    
```
</details>
- 프로젝트에서는 Study 엔티티에만 `@AllArgsConstructor(access = AccessLevel.PROTECTED`), `@NoArgsConstructor(access = AccessLevel.PROTECTED)`를 적용했는데 다른 엔티티에도 AccessLevel을 잘 활용하여 적용하면서 진행을 했어야 함. 이 부분에 대하여 앞으로 엔티티 개발 시 숙지할 것(아래 그림 참고)

|엔티티 코드 참고|
|:---:|
|<img width="600" alt="image" src="https://github.com/user-attachments/assets/9c70b025-87e3-4f8f-9135-11cf4d913e17" />|

<br/>

### 5️⃣ N + 1 문제 해결 + COUNT 서브 쿼리 최적화 이슈
<details>
<summary> StudyMemberRepository.java </summary>

``` java
package com.dodream.study.repository;

import com.dodream.study.domain.StudyResponse;
import com.dodream.study.entity.Study;
import com.dodream.study.entity.StudyMember;
import com.dodream.study.enumtype.RoleEnum;
import com.dodream.user.entity.User;
import java.util.List;
import java.util.Optional;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.http.ResponseEntity;
import org.springframework.stereotype.Repository;

@Repository
public interface StudyMemberRepository extends JpaRepository<StudyMember, Long> {
    @Query("SELECT sm FROM StudyMember sm JOIN FETCH sm.user WHERE sm.study.id = :studyId AND sm.role = :role")
    Page<StudyMember> findByStudyMemberId(@Param("studyId") Long studyId, @Param("role") RoleEnum role, Pageable pageable);
    @Query("SELECT sm.role FROM StudyMember sm WHERE sm.study.id = :studyId AND sm.user.id = :userId")
    Optional<RoleEnum> findRoleByStudyIdAndUserId(@Param("studyId") Long studyId, @Param("userId") Long userId);

    @Query("SELECT new com.dodream.study.domain.StudyResponse(s.id, s.title, s.user.username, "
        + "s.user.profileImage, s.description, s.category, " +
        "(SELECT COUNT(sm2) FROM StudyMember sm2 WHERE sm2.study.id = s.id), s.updatedAt, s.createdAt) " +
        "FROM StudyMember sm " +
        "JOIN sm.study s " +
        "WHERE sm.user = :user " +
        "AND sm.role IN :roles")
    Page<StudyResponse> findByUserAndRoleIn(Pageable pageable, @Param("user") User user, @Param("roles") List<RoleEnum> roles);

    Optional<StudyMember> findByUserIdAndStudyId(Long userId, Long studyId);

    @Query("SELECT sm FROM StudyMember sm WHERE sm.study.id = :studyId AND sm.role = 'ROLE_LEADER'")
    Optional<StudyMember> findLeaderByStudyId(@Param("studyId") Long studyId);

    Optional<StudyMember> findByStudyAndUser(Study study, User user);

    @Query("SELECT sm.role FROM StudyMember sm WHERE sm.study.id = :id AND sm.user = :user")
    Optional<String> findRoleByStudyIdAndUser(@Param("id") Long id, @Param("user") User user);

}    
```
</details>

- `JOIN FETCH sm.user`를 사용하여 `StudyMember`조회 시 `User`엔티티를 한 번의 쿼리로 가져오므로 N+1 문제를 해결함
```java
@Query("SELECT sm FROM StudyMember sm JOIN FETCH sm.user WHERE sm.study.id = :studyId AND sm.role = :role")
Page<StudyMember> findByStudyMemberId(@Param("studyId") Long studyId, @Param("role") RoleEnum role, Pageable pageable);
```

- 현재 `(SELECT COUNT(sm2) FROM StudyMember sm2 WHERE sm2.study.id = s.id)`는 각 Study마다 추가 쿼리 발생시킴
  - 이를 해결하기 위해 LEFT JOIN + GROUP BY 활용하여 한 번의 쿼리로 가져올 수 있도록 작업
```java
@Query("SELECT new com.dodream.study.domain.StudyResponse(s.id, s.title, u.username, " +
       "u.profileImage, s.description, s.category, COUNT(sm), s.updatedAt, s.createdAt) " +
       "FROM StudyMember sm " +
       "JOIN sm.study s " +
       "JOIN s.user u " +
       "LEFT JOIN StudyMember sm2 ON sm2.study = s " +
       "WHERE sm.user = :user " +
       "AND sm.role IN :roles " +
       "GROUP BY s.id, u.username, u.profileImage, s.description, s.category, s.updatedAt, s.createdAt")
Page<StudyResponse> findByUserAndRoleIn(Pageable pageable, @Param("user") User user, @Param("roles") List<RoleEnum> roles);
```

<br/>

### 6️⃣ CustomPageImpl 코드 개선할 점
<details>
<summary> CustomPageImpl.java </summary>

``` java
package com.dodream.util;

import com.fasterxml.jackson.annotation.JsonCreator;
import com.fasterxml.jackson.annotation.JsonIgnoreProperties;
import com.fasterxml.jackson.annotation.JsonProperty;
import java.util.List;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageImpl;
import org.springframework.data.domain.PageRequest;
import org.springframework.data.domain.Pageable;

@JsonIgnoreProperties(ignoreUnknown = true, value = {"pageable"})
public class CustomPageImpl<T> extends PageImpl<T> {

    @JsonCreator(mode = JsonCreator.Mode.PROPERTIES)
    public CustomPageImpl(@JsonProperty("content") List<T> content,
        @JsonProperty("number") int page,
        @JsonProperty("size") int size,
        @JsonProperty("totalElements") long totalElements) {

        super(content, PageRequest.of(page, size), totalElements);
    }

    public CustomPageImpl(Page<T> page) {
        super(page.getContent(), page.getPageable(), page.getTotalElements());
    }

    public CustomPageImpl(List<T> content, Pageable pageable, Long total) {
        super(content, pageable, total);
    }
}   
```
</details>

- `@JsonIgnoreProperties(ignoreUnknown = true, value = {"pageable"})`를 사용하여 `pageable`을 무시한 점은 적절한 접근 방식임
- 하지만, 역직렬화 시 `PageRequest.of(page, size)`를 사용하므로, 원래의 `Sort`정보가 손실될 가능성이 있음
- `sort`정보도 JSON에서 받을 수 있도록 수정

```java
import org.springframework.data.domain.Sort;

@JsonCreator(mode = JsonCreator.Mode.PROPERTIES)
public CustomPageImpl(@JsonProperty("content") List<T> content,
                      @JsonProperty("number") int page,
                      @JsonProperty("size") int size,
                      @JsonProperty("totalElements") long totalElements,
                      @JsonProperty("sort") Sort sort) {

    super(content, PageRequest.of(page, size, sort), totalElements);
}
```

<br/>

### 7️⃣ Study의 searchStudiesByKeyword 코드 리뷰

```java
    @Override
    @Transactional(readOnly = true)
    @Cacheable(value = "studySearch",
        key = "#keyword + '_' + (#loginedUser != null ? #loginedUser.id : 'guest')",
        unless = "#result.isEmpty()")
    public Page<StudyResponse> searchStudiesByKeyword(Pageable pageable, User loginedUser, String keyword) {
        try {
            List<String> roles = Arrays.asList(RoleEnum.ROLE_MEMBER.getRole(), RoleEnum.ROLE_LEADER.getRole());
            Page<StudyResponse> studyList =
                studyRepository.findStudiesByTitleDescriptionOrUsername(pageable, keyword, roles);

            // 로그인한 사용자가 있을 경우 role 조회 및 설정
            if (loginedUser != null) {
                studyList.getContent().forEach(study ->
                    study.setStatus(getStatusStudyMember(study.getId(), loginedUser.getId()))
                );
            }

            return new CustomPageImpl<>(studyList.getContent(), pageable, studyList.getTotalElements());
        } catch (IllegalArgumentException e) {
            throw new BaseException(ErrorCode.STUDY_SEARCH_NOT_FOUND);
        }
    }
```
- 해당 코드에서는 `studyRepository.findStudiesByTitleDescriptionOrUsername()`가 이미 `Page<StudyResponse>`를 반환하지만, 다시 `CustomPageImpl<>`로 감싸는 경우가 있음
  - 불필요한 `PageImpl<T>`생성 시 성능이 저하됨
  - 하지만 현재는 캐싱 시 직렬화 문제를 해결하기 위한 목적이었기 때문에 위와 같이 작성
- `role`관련 `List<String>`사용 개선
  - 불변 리스트를 사용할 경우 `List.of()`를 사용하면 더 좋음
```java
List<String> roles = List.of(RoleEnum.ROLE_MEMBER.getRole(), RoleEnum.ROLE_LEADER.getRole());
```

<br/>

### 8️⃣ 프로필 이미지 저장/수정 위한 AWS S3 관련 코드 리뷰
<details>
<summary> awss3-sample.java </summary>

``` java
package com.dodream.util;

import lombok.Data;
import org.springframework.stereotype.Component;

@Data
@Component
public class AwsS3Info {

    private String uuidString;
    private String profileName;
    public AwsS3Info() {
    }
}

package com.dodream.common.config;

import com.amazonaws.auth.AWSStaticCredentialsProvider;
import com.amazonaws.auth.BasicAWSCredentials;
import com.amazonaws.services.s3.AmazonS3Client;
import com.amazonaws.services.s3.AmazonS3ClientBuilder;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class AwsS3Config {

    @Value("${cloud.aws.credentials.access-key}")
    private String accessKey;

    @Value("${cloud.aws.credentials.secret-key}")
    private String secretKey;

    @Value("${cloud.aws.region.static}")
    private String region;

    @Bean
    public AmazonS3Client amazonS3Client() {
        BasicAWSCredentials awsCredentials = new BasicAWSCredentials(accessKey, secretKey);
        return (AmazonS3Client) AmazonS3ClientBuilder
            .standard()
            .withRegion(region)
            .withCredentials(new AWSStaticCredentialsProvider(awsCredentials))
            .build();
    }

}

package com.dodream.mypage.service;

import com.amazonaws.services.s3.AmazonS3;
import com.amazonaws.services.s3.model.PutObjectRequest;
import com.dodream.book.domain.BookResponse;
import com.dodream.book.entity.Book;
import com.dodream.book.entity.UserAnswer;
import com.dodream.book.repository.BookRepository;
import com.dodream.book.repository.BookmarkRepository;
import com.dodream.book.repository.UserAnswerRepository;
import com.dodream.common.exception.BaseException;
import com.dodream.common.exception.ErrorCode;
import com.dodream.mypage.domain.GetUserAnswerResponse;
import com.dodream.mypage.domain.UserInfoResponse;
import com.dodream.user.entity.User;
import com.dodream.user.repository.UserRepository;
import com.dodream.util.AwsS3Info;
import java.io.File;
import java.io.FileOutputStream;
import java.io.IOException;
import java.util.List;
import java.util.Optional;
import java.util.UUID;
import java.util.stream.Collectors;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.cache.annotation.Cacheable;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageImpl;
import org.springframework.data.domain.Pageable;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.web.multipart.MultipartFile;

@Service
@Slf4j
@RequiredArgsConstructor
public class MyPageServiceImpl implements MyPageService {

    private final UserRepository userRepository;
    private final BookmarkRepository bookmarkRepository;

    private final AmazonS3 amazonS3;
    private final BookRepository bookRepository;
    private final UserAnswerRepository userAnswerRepository;

    private static final AwsS3Info awsS3Info = new AwsS3Info();

    @Value("${cloud.aws.s3.bucket}")
    private String bucket;

    // 사용자 정보 가져오기 (userName , profileImage , userBooks)
    @Override
    @Transactional(readOnly = true)
    @Cacheable(value = "getUserInfo", key = "#userId")
    public UserInfoResponse getUserInfo(Long userId) {
        User user = userRepository.findById(userId)
            .orElseThrow(() -> new BaseException(ErrorCode.USER_NOT_FOUND));

        return UserInfoResponse.toProfileDTO(user);
    }

    // 사용자의 문제집 목록 조회
    @Override
    @Transactional(readOnly = true)
    public Page<BookResponse> getUserBooks(Long userId, Pageable pageable) {
        Page<Book> userBooksPage = bookRepository.findByUserIdAndSecretFalseOrderByCreatedAtDesc(userId, pageable);

        List<BookResponse> bookResponses = userBooksPage.getContent().stream()
            .map(this::convertToBookResponse)
            .collect(Collectors.toList());
        return new PageImpl<>(bookResponses, pageable, userBooksPage.getTotalElements());
    }

    private BookResponse convertToBookResponse(Book book) {
        return BookResponse.builder()
            .id(book.getId())
            .title(book.getTitle())
            .username(book.getUser() != null ? book.getUser().getUsername() : null)
            .userId(book.getUser().getId())
            .bookmarkCount(bookmarkRepository.countByBookAndIsDeletedFalse(book))
            .category(book.getCategory().name())
            .createdAt(book.getCreatedAt())
            .userProfile(book.getUser().getProfileImage())
            .build();
    }

    public String upload(MultipartFile multipartFile, String dirName) throws IOException {
        File uploadFile = convert(multipartFile)
            .orElseThrow(() -> new IllegalArgumentException("MultipartFile -> File 전환 실패"));
        return uploadFile(uploadFile, dirName);
    }

    private String uploadFile(File uploadFile, String dirName) {
        String fileName = dirName + "/" + UUID.randomUUID() + uploadFile.getName();
        String uploadImageUrl = putS3(uploadFile, fileName);
        String uuidString = fileName.split("/")[1].substring(0, 36);   // uuid 길이는 고정
        String profileName = uploadFile.getName();

        awsS3Info.setUuidString(uuidString);
        awsS3Info.setProfileName(profileName);

        removeNewFile(uploadFile);  // 로컬에 생성된 File 삭제 (MultipartFile -> File 전환 하며 로컬에 파일 생성됨)
        return uploadImageUrl;      // 업로드된 파일의 S3 URL 주소 반환
    }

    private String getUploadFile(MultipartFile file) throws IOException {
        String uploadImage = upload(file, "profile-image");

        return uploadImage.split("/")[0] + "//"
            + uploadImage.split("/")[2] + "/"
            + uploadImage.split("/")[3] + "/"
            + awsS3Info.getUuidString()
            + awsS3Info.getProfileName();
    }

    private void removeNewFile(File targetFile) {
        if (targetFile.delete()) {
            log.info("파일 삭제가 완료되었습니다.");
        } else {
            log.info("파일 삭제가 실패되었습니다.");
        }
    }

    private String putS3(File uploadFile, String fileName) {
        amazonS3.putObject(new PutObjectRequest(bucket, fileName, uploadFile));
        log.info("S3에 파일 업로드 완료: Bucket={}, FileName={}", bucket, fileName);
        return amazonS3.getUrl(bucket, fileName).toString();
    }

    private Optional<File> convert(MultipartFile file) throws IOException {
        if (file == null || file.isEmpty()) {
            log.error("MultipartFile is null or empty");
            return Optional.empty();
        }

        File convertFile = new File(System.getProperty("java.io.tmpdir") +
            System.getProperty("file.separator") + file.getOriginalFilename());

        if (!convertFile.createNewFile()) {
            log.error("Failed to create new file for conversion: " + convertFile.getAbsolutePath());
            return Optional.empty();
        }

        try (FileOutputStream fos = new FileOutputStream(convertFile)) {
            fos.write(file.getBytes());
            return Optional.of(convertFile);
        } catch (IOException e) {
            log.error("Error writing bytes to file: " + e.getMessage(), e);
            return Optional.empty();
        }
    }

    // 사용자 프로필 수정
    @Override
    @Transactional
    public UserInfoResponse updateUserProfile(String newUserName, MultipartFile file)
        throws IOException {
        User loginuser = getAuthenticatedUser();
        Long loginUserId = loginuser.getId();

        User user = userRepository.findById(loginUserId)
            .orElseThrow(() -> new BaseException(ErrorCode.USER_NOT_FOUND));

        // 기존 이미지, 기존 유저명
        String existingProfileImage = user.getProfileImage();
        String currentName = user.getUsername();

        if (file != null && newUserName != null) {                    // 업로드 파일 + 새로운 유저명
            updateUserNameAndUserProfileImage(newUserName, file, existingProfileImage, user);
        } else if (file == null && newUserName != null) {            // 빈 파일 + 새로운 유저명
            user.updateProfile(newUserName, existingProfileImage);
        } else if (file != null) {                                   // 업로드 파일 + 기존 유저명
            updateUserNameAndUserProfileImage(currentName, file, existingProfileImage, user);
        }

        return UserInfoResponse.toProfileDTO(user);
    }

    private User getAuthenticatedUser() {
        Object principal = SecurityContextHolder.getContext().getAuthentication().getPrincipal();
        if (principal instanceof User) {
            return (User) principal;
        }
        throw new BaseException(ErrorCode.AUTHENTICATION_FAILED);
    }

    @Override
    @Transactional(readOnly = true)
    public List<GetUserAnswerResponse> getUserIdAnswers(Long userId) {
        // 사용자 답변 조회
        List<UserAnswer> userAnswers = userAnswerRepository.findByUserIdOrderByCreatedAtDesc(userId);

        // 비어 있는 경우 예외 처리
        if (userAnswers.isEmpty()) {
            throw new BaseException(ErrorCode.USER_ANSWER_NOT_FOUND);
        }

        // 변환 및 반환
        return userAnswers.stream()
            .map(this::convertToGetUserAnswerResponse)
            .collect(Collectors.toList());
    }

    private GetUserAnswerResponse convertToGetUserAnswerResponse(UserAnswer userAnswer) {
        return GetUserAnswerResponse.builder()
            .createdAt(userAnswer.getCreatedAt())
            .build();
    }

    private void updateUserNameAndUserProfileImage(String newUserName, MultipartFile file,
        String existingProfileImage, User user) throws IOException {
        if (!existingProfileImage.isEmpty()) {
            String deleteFilename = existingProfileImage.split("/")[3]
                + "/" + existingProfileImage.split("/")[4];
            deleteImageFromS3(deleteFilename);
        }
        String newProfileImage = getUploadFile(file);
        user.updateProfile(newUserName, newProfileImage);
    }

    private void deleteImageFromS3(String fileName) {
        try {
            amazonS3.deleteObject(bucket, fileName);
            log.info("파일 삭제가 완료되었습니다: {}", fileName);
        } catch (Exception e) {
            log.error("파일 삭제에 실패했습니다: {}", fileName, e);
            throw new BaseException(ErrorCode.FILE_DELETE_FAILED);
        }
    }

}   
```
</details>

- `AwsS3Info`사용 방식 개선 필요
  - `AwsS3Info`는 `@Component`로 관리되지만, `MyPageServiceImpl`내에서 `static final`로 인스턴스를 생성하고 있음
  - 이는 스프링 빈 관리 원칙을 위반하는 것이며 싱글톤 객체의 상태 관리의 문제를 초래할 수 있음
- `AwsS3Info`의 싱글톤 빈 문제
  - `@Component`어노테이션으로 인해 **싱글톤 빈**으로 관리됨
  - 즉, 애플리케이션이 실행될 때 한 번만 생성되고, 모든 곳에서 같은 객체를 공유하게 됨  

```java
@Component
@Data
public class AwsS3Info {
    private String uuidString;
    private String profileName;
}
```

- `MyPageServiceImpl`에서 정적 필드로 선언
  - AwsS3Info는 이미 스프링 빈으로 관리되는데, `new AwsS3Info()`로 직접 **객체를 생성**하고 있음
  - **이로 인해 싱글톤 빈이 아닌 새로운 인스턴스가 만들어짐**
  - 정적 필드(`static final`)로 선언했기 때문에 모든 요청이 같은 객체를 공유하게 됨
    - 만약 여러 사용자가 동시에 파일을 업로드하면, **데이터가 섞일 위험**이 있음!!
  - 이번 이슈를 통해 `static final`과 스프링 빈에 대한 개념을 숙지하게 됨
    - 결국 제대로 알고 사용해야 위험 상황을 미연에 방지할 수 있음

```java
private static final AwsS3Info awsS3Info = new AwsS3Info();
```

---
**🔥 발생할 수 있는 문제**
- 스레드 안정성(Thread Safety) 문제
  - `AwsS3Info`의 `uuidString`과 `profileName`이 정적 필드로 공유됨 -> 다수의 사용자가 동시에 파일을 업로드할 경우 **데이터가 덮어씌워질 위험**이 있음

```markdown
예제 시나리오:
사용자 A가 파일을 업로드하고 uuidString = "A123"가 됨.
사용자 B가 파일을 업로드하면서 uuidString = "B456"로 변경됨.
사용자 A가 프로필 이미지를 가져오려는데, B456이 적용됨 (데이터가 뒤섞임).
```

**✅ 해결 방법**
- `AwsS3Info`를 직접 생성하지 않고 DI(의존성 주입) 사용하기

```java
@RequiredArgsConstructor
@Service
@Slf4j
public class MyPageServiceImpl implements MyPageService {

    private final AwsS3Info awsS3Info;  // DI(의존성 주입)

    private final AmazonS3 amazonS3;
    private final UserRepository userRepository;
    private final BookmarkRepository bookmarkRepository;
    private final BookRepository bookRepository;
    private final UserAnswerRepository userAnswerRepository;

    @Value("${cloud.aws.s3.bucket}")
    private String bucket;

    private String uploadFile(File uploadFile, String dirName) {
        String fileName = dirName + "/" + UUID.randomUUID() + uploadFile.getName();
        String uploadImageUrl = putS3(uploadFile, fileName);

        // 싱글톤 빈의 상태를 변경하지 않도록 지역 변수 활용
        String uuidString = fileName.split("/")[1].substring(0, 36);
        String profileName = uploadFile.getName();

        // AwsS3Info의 상태 변경 없이 사용
        return uploadImageUrl;
    }
}
```

- `AwsS3Info`를 싱글톤 빈으로 유지하지만, 상태 변경을 피하기
  - 더 이상 `uuidString`과 `profileName`을 필드로 저장하지 않고, 메서드 호출로만 값을 가져오도록 수정 -> 상태 변경 문제 해결

```java
@Component
public class AwsS3Info {
    public String getUuidFromFileName(String fileName) {
        return fileName.split("/")[1].substring(0, 36);
    }
    
    public String getProfileName(String fileName) {
        return fileName;
    }
}
```

---

- `uploadFile()`에서 UUID 생성 방식 문제
  - 현재 `fileName`을 생성할 때 `uploadFile.getName()`을 사용하고 있음
  - `uploadFile.getName()`은 **원본 파일 이름**을 포함하므로, 파일명이 **중복될 가능성**이 있음
  - UUID만 사용하여 유일한 파일명을 생성하는 것이 안전함
<details>
<summary> 개선 코드 </summary>

``` java
private String uploadFile(File uploadFile, String dirName) {
    String uuid = UUID.randomUUID().toString();
    String fileName = String.format("%s/%s.%s", dirName, uuid, getFileExtension(uploadFile.getName()));
    String uploadImageUrl = putS3(uploadFile, fileName);

    awsS3Info.setUuidString(uuid);
    awsS3Info.setProfileName(uploadFile.getName());

    removeNewFile(uploadFile);
    return uploadImageUrl;
}

private String getFileExtension(String fileName) {
    return fileName.substring(fileName.lastIndexOf(".") + 1);
}   
```
</details>

- `getUploadFile()`의 URL 파싱 방식 개선 필요
  - `uploadImage.split("/")`방식은 URL 구조가 바뀌면 깨질 수 있음
  - `awsS3Info.getUuidString()`을 문자열 이어붙이기 방식으로 적용하여 가독성이 떨어짐
  - 원래 이 메서드는 한글 파일이 AWS S3에 제대로 저장되지 않아 수정한 로직인데 정작 코드의 질이나 구현 방식은 클린하지 않았음  

```java
private String getUploadFile(MultipartFile file) throws IOException {
    String uploadImage = upload(file, "profile-image");
    return uploadImage.split("/")[0] + "//"
        + uploadImage.split("/")[2] + "/"
        + uploadImage.split("/")[3] + "/"
        + awsS3Info.getUuidString()
        + awsS3Info.getProfileName();
}
```

<details>
<summary> 개선 코드 </summary>

``` java
private String getUploadFile(MultipartFile file) throws IOException {
    return upload(file, "profile-image");
}   
```
</details>

- `convert()`메서드 개선
  - `file.getOriginalFilename()`을 사용하여 파일명을 직접 저장 -> 파일명 충돌 가능성 있음
  - 임시 파일 생성 시 `Files.createTempFile()`를 사용하면 자동 삭제 가능
  - `convert()`가 실패했을 때 명확한 예외 처리가 필요

```java
private Optional<File> convert(MultipartFile file) throws IOException {
    if (file == null || file.isEmpty()) {
        log.error("MultipartFile is null or empty");
        return Optional.empty();
    }

    File convertFile = new File(System.getProperty("java.io.tmpdir") +
        System.getProperty("file.separator") + file.getOriginalFilename());

    if (!convertFile.createNewFile()) {
        log.error("Failed to create new file for conversion: " + convertFile.getAbsolutePath());
        return Optional.empty();
    }

    try (FileOutputStream fos = new FileOutputStream(convertFile)) {
        fos.write(file.getBytes());
        return Optional.of(convertFile);
    } catch (IOException e) {
        log.error("Error writing bytes to file: " + e.getMessage(), e);
        return Optional.empty();
    }
}
```

<details>
<summary> 개선 코드 </summary>

``` java
private File convert(MultipartFile file) throws IOException {
    if (file == null || file.isEmpty()) {
        throw new IllegalArgumentException("파일이 비어있습니다.");
    }

    File tempFile = Files.createTempFile("upload_", "." + getFileExtension(file.getOriginalFilename())).toFile();
    try (FileOutputStream fos = new FileOutputStream(tempFile)) {
        fos.write(file.getBytes());
    }
    return tempFile;
}   
```
</details>


- `updateUserProfile()`에서 기존 프로필 이미지 삭제 로직 개선
  - `existingProfileImage.split("/")`방식이 취약함 -> URL 형시깅 변경될 경우 문제 발생
  - S3 객체 키를 안전하게 추출하는 로직 구성 필요

```java
private void updateUserNameAndUserProfileImage(String newUserName, MultipartFile file,
    String existingProfileImage, User user) throws IOException {
    if (!existingProfileImage.isEmpty()) {
        String deleteFilename = existingProfileImage.split("/")[3] + "/" + existingProfileImage.split("/")[4];
        deleteImageFromS3(deleteFilename);
    }
    String newProfileImage = getUploadFile(file);
    user.updateProfile(newUserName, newProfileImage);
}
```


<details>
<summary> 개선 코드 </summary>

``` java
private void updateUserNameAndUserProfileImage(String newUserName, MultipartFile file,
    String existingProfileImage, User user) throws IOException {
    if (existingProfileImage != null && !existingProfileImage.isEmpty()) {
        String deleteFilename = extractS3KeyFromUrl(existingProfileImage);
        deleteImageFromS3(deleteFilename);
    }
    String newProfileImage = getUploadFile(file);
    user.updateProfile(newUserName, newProfileImage);
}

private String extractS3KeyFromUrl(String imageUrl) {
    return imageUrl.substring(imageUrl.indexOf(bucket) + bucket.length() + 1);
}   
```
</details>

<br/>

### 9️⃣ 소셜 로그인 + JWT
<details>
<summary> Controller </summary>

``` java
package com.dodream.user.controller;

import com.dodream.user.domain.AuthEnum;
import com.dodream.user.domain.LoginResponse;
import com.dodream.user.entity.User;
import com.dodream.user.service.UserService;
import com.dodream.util.TokenUtils;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import java.util.Map;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.apache.coyote.Response;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.server.ResponseStatusException;

@Slf4j
@RestController
@RequestMapping("/api")
@RequiredArgsConstructor
public class UserController {

    private final UserService userService;
    private final TokenUtils tokenUtils;

    @PostMapping("/oauth/{provider}")
    public ResponseEntity<?> oAuthUserCheck(@RequestParam("code") final String code,
        @PathVariable("provider") final String provider, HttpServletResponse res) {
        log.info("들어온 코드 값 > {}, {}", code, provider);
        AuthEnum auth = AuthEnum.fromString(provider);
        log.info(auth.toString());
        User user = userService.oAuthUser(code, auth);
        String accessToken = userService.login(user, res);
        LoginResponse loginResponse = LoginResponse
                .builder()
                .accessToken(accessToken)
                .build();
        return ResponseEntity.ok(loginResponse);
    }

    // token 재발급
    @PostMapping("/refresh-token")
    public ResponseEntity<LoginResponse> getRefreshToken(HttpServletResponse response, HttpServletRequest request) {
        // token 요청
        Map<String, String> newTokenMap = userService.refreshToken(request);

        // token 재발급 불가인 경우 401 error
        if (newTokenMap == null) {
            return ResponseEntity.status(HttpStatus.UNAUTHORIZED).body(null);
        }

        // refresh token 재발급
        tokenUtils.setRefreshTokenCookie(response, newTokenMap.get("refreshToken"));

        return ResponseEntity.ok(LoginResponse.builder().accessToken(newTokenMap.get("accessToken")).build());
    }

}   
```
</details>

<details>
<summary> Service </summary>

``` java
package com.dodream.user.service;

import com.dodream.security.JwtProvider;
import com.dodream.user.domain.AuthEnum;
import com.dodream.user.entity.User;
import com.dodream.user.repository.UserRepository;
import com.dodream.util.OAuth2Properties;
import com.dodream.util.TokenUtils;
import com.fasterxml.jackson.databind.JsonNode;
import jakarta.servlet.http.Cookie;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import jakarta.transaction.Transactional;
import java.net.URLDecoder;
import java.nio.charset.StandardCharsets;
import java.util.Map;
import java.util.Optional;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.cache.annotation.Cacheable;
import org.springframework.http.HttpEntity;
import org.springframework.http.HttpHeaders;
import org.springframework.http.HttpMethod;
import org.springframework.http.HttpStatus;
import org.springframework.http.MediaType;
import org.springframework.http.ResponseEntity;
import org.springframework.stereotype.Service;
import org.springframework.util.LinkedMultiValueMap;
import org.springframework.util.MultiValueMap;
import org.springframework.web.client.RestTemplate;
import org.springframework.web.server.ResponseStatusException;

@Slf4j
@Service
@RequiredArgsConstructor
public class UserServiceImpl implements UserService {

    private final UserRepository userRepository;
    private final OAuth2Properties oAuth2Properties;
    private final TokenUtils tokenUtils;
    private final JwtProvider jwtProvider;

    @Override
    public User oAuthUser(String code, AuthEnum provider) {
        // 1. code를 통해 provider에서 제공하는 accessToken 가져온다.
        String providedAccessToken = getAccessToken(code, provider);

        // 2. provider에서 제공하는 accessToken으로 oAuthUserInfo를 추출한다.
        JsonNode oAuthUserNode = generateOAuthUserNode(providedAccessToken, provider);
        return getOAuthUserInfo(oAuthUserNode, provider);
    }

    @Override
    @Transactional
    public String login(User user, HttpServletResponse res) {
        userRepository.save(user);
        Map<String, String> tokenMap = tokenUtils.generateToken(user);

        // DB에 기록(refresh)
        user.setRefreshToken(tokenMap.get("refreshToken"));

        // HEADER에 추가(refresh)
        tokenUtils.setRefreshTokenCookie(res, tokenMap.get("refreshToken"));

        // BODY에 추가(access)
        return tokenMap.get("accessToken");
    }

    // Refresh token을 쿠키에서 가져오는 메소드
    private String getRefreshTokenFromCookies(HttpServletRequest request) {
        Cookie[] cookies = request.getCookies();
        if(cookies != null) {
            for(Cookie cookie : cookies) {
                if (cookie.getName().equals("refreshToken")) {
                    return cookie.getValue();
                }
            }
        }
        return null;
    }

    // refresh token 재발급
    @Override
    public Map<String, String> refreshToken(HttpServletRequest request) {
        String refreshToken = getRefreshTokenFromCookies(request);
        log.info("리프레시 토큰: {}", refreshToken);

        // 만약 토큰이 유효하지 않으면 null 반환
        if (refreshToken == null || !jwtProvider.validateToken(refreshToken)) {
            return null;
        }

        // 유효한 토큰에서 id 추출
        String userId = jwtProvider.getUserIdByToken(refreshToken);
        log.info("추출한 username : {}", userId);

        // 사용자 조회 후 refreshToken 비교
        User user = userRepository.findById(Long.valueOf(userId)).orElse(null);
        if (user == null || !user.getRefreshToken().equals(refreshToken)) {
            return null;
        }

        // 새로운 토큰 생성 후 저장
        Map<String, String> tokenMap = tokenUtils.generateToken(user);
        user.setRefreshToken(tokenMap.get("refreshToken"));
        userRepository.save(user);

        return tokenMap;
    }


    public String getAccessToken(String code, AuthEnum provider) {
        // 설정 가져오기
        OAuth2Properties.Client client = oAuth2Properties.getClients().get(provider.getAuth());

        log.info(client.getClientId());
        log.info(client.getClientSecret());
        log.info(client.getRedirectUri());

        // 1. code를 통해 google에서 제공하는 accessToken 가져온다.
        String decodedCode = URLDecoder.decode(code, StandardCharsets.UTF_8);

        HttpHeaders headers = new HttpHeaders();
        headers.setContentType(MediaType.APPLICATION_FORM_URLENCODED);
        headers.setBasicAuth(client.getClientId(), client.getClientSecret());

        MultiValueMap<String, String> params = new LinkedMultiValueMap<String, String>();
        params.add("client_id", client.getClientId());
        params.add("client_secret", client.getClientSecret());
        params.add("code", decodedCode);
        params.add("grant_type", "authorization_code");
        params.add("redirect_uri", client.getRedirectUri());

        RestTemplate rt = new RestTemplate();
        HttpEntity<MultiValueMap<String, String>> requestEntity = new HttpEntity<>(params, headers);
        ResponseEntity<Map> responseEntity = rt.postForEntity(client.getTokenUri(), requestEntity,
            Map.class);

        if (!responseEntity.getStatusCode().is2xxSuccessful() || responseEntity.getBody() == null) {
            throw new ResponseStatusException(HttpStatus.NOT_FOUND, "사용자 정보를 가져올 수 없음");
        }

        return (String) responseEntity.getBody().get("access_token");
    }

    private JsonNode generateOAuthUserNode(String accessToken, AuthEnum provider) {
        // 설정 가져오기
        OAuth2Properties.Client client = oAuth2Properties.getClients().get(provider.getAuth());

        HttpHeaders headers = new HttpHeaders();
        headers.add("Authorization", "Bearer " + accessToken);

        RestTemplate rt = new RestTemplate();
        ResponseEntity<JsonNode> responseEntity = rt.exchange(client.getUserInfoRequestUri(),
            HttpMethod.GET, new HttpEntity<>(headers), JsonNode.class);

        if (!responseEntity.getStatusCode().is2xxSuccessful() || responseEntity.getBody() == null) {
            throw new ResponseStatusException(HttpStatus.NOT_FOUND, "사용자 정보를 가져올 수 없음");
        }

        return responseEntity.getBody();
    }

    private User getOAuthUserInfo(JsonNode oAuthUserNode, AuthEnum provider) {
        String providerId = null;
        String username = null;
        String profileImage = null;

        System.out.println(oAuthUserNode);

        if (provider.equals(AuthEnum.NAVER)) {
            providerId = oAuthUserNode.get("response").get("id").asText();
            username = oAuthUserNode.get("response").get("name").asText();
            profileImage = oAuthUserNode.get("response").get("profile_image").asText();
        } else if (provider.equals(AuthEnum.KAKAO)) {
            providerId = oAuthUserNode.get("id").asText();
            username = oAuthUserNode.get("properties").get("nickname").asText();
            profileImage = oAuthUserNode.get("properties").get("profile_image").asText();
        } else if (provider.equals(AuthEnum.GOOGLE)) {
            providerId = oAuthUserNode.get("sub").asText();
            username = oAuthUserNode.get("name").asText();
            profileImage = oAuthUserNode.get("picture").asText();
        }

        Optional<User> optionalUser = userRepository.findByProviderId(providerId);

        if (optionalUser.isEmpty()) {
            long num = 1L;
            String new_username = username;

            // Check if the username already exists and iterate until a unique one is found
            while (userRepository.findByUsername(new_username).isPresent()) {
                new_username = username + num;
                num++;
            }
            return User.builder()
                .providerId(providerId)
                .provider(provider.getAuth())
                .profileImage(profileImage)
                .username(new_username)
                .build();
        } else {
            return optionalUser.get();
        }
    }
}   
```
</details>

<details>
<summary> JwtProvider </summary>

``` java
package com.dodream.security;

import com.dodream.common.exception.BaseException;
import com.dodream.common.exception.ErrorCode;
import com.dodream.user.entity.User;
import com.dodream.user.repository.UserRepository;
import io.jsonwebtoken.Claims;
import io.jsonwebtoken.Jwts;
import io.jsonwebtoken.security.Keys;
import java.util.Date;
import javax.crypto.SecretKey;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.Authentication;
import org.springframework.stereotype.Service;

@Slf4j
@Service
@RequiredArgsConstructor
public class JwtProvider {

    private final UserRepository userRepository;

    // JWT 관련 설정 정보 객체 주입
    private final JwtProperties jwtProperties;

    // JWT Access 토큰 생성 메소드
    public String generateAccessToken(User user) {
        log.info("[generateAccessToken] 액세스 토큰을 생성합니다.");
        Date now = new Date();
        Date expiredDate = new Date(now.getTime() + jwtProperties.getAccessDuration());
        return makeToken(user, expiredDate);
    }

    // JWT Refresh 토큰 생성 메소드
    public String generateRefreshToken(User user) {
        log.info("[generateRefreshToken] 리프레시 토큰을 생성합니다.");
        Date now = new Date();
        Date expiredDate = new Date(now.getTime() + jwtProperties.getRefreshDuration());
        return makeToken(user, expiredDate);
    }

    // 토큰 생성 공통 메소드 (실제로 JWT 토큰 생성)
    private String makeToken(User user, Date expiredDate) {
        String token = Jwts.builder()
            .header().add("typ", "JWT") // JWT 타입을 명시
            .and()
            .issuer(jwtProperties.getIssuer()) // 발행자 정보 설정
            .issuedAt(new Date()) // 발행일시 설정
            .expiration(expiredDate) // 만료 시간 설정
            .subject(String.valueOf(user.getId())) // 토큰의 주제(Subject) 설정 - 사용자 id
            .signWith(getSecretKey(), Jwts.SIG.HS256) // 비밀키와 해시 알고리즘 사용하여 토큰 설명값 설정
            .compact(); // 토큰 정보들을 최종적으로 압축해서 문자열로 반환
        log.info("[makeToken] 완성된 토큰 : {}", token);
        return token;
    }

    // 비밀키 만드는 메소드
    private SecretKey getSecretKey() {
        return Keys.hmacShaKeyFor(jwtProperties.getSecretKey().getBytes());
    }

    // 토큰이 유효한지 검증 메소드
    public boolean validateToken(String token) {
        log.info("[validateToken] 토큰 검증을 시작합니다.");
        try {
            Jwts.parser()
                .verifyWith(getSecretKey()) // 비밀키로 서명 검증
                .build()
                .parseSignedClaims(token); // 서명된 클레임을 파싱..
            log.info("토큰 검증 통과");
            return true;
        } catch (Exception e) {
            log.info("토큰 검증 실패");
            return false;
        }
    }

    // 토큰에서 정보(Claim) 추출 메소드
    private Claims getClaims(String token) {
        return Jwts.parser()
            .verifyWith(getSecretKey()) // 비밀키로 서명 검증
            .build()
            .parseSignedClaims(token) // 서명된 클레임을 파싱..
            .getPayload(); // 파싱된 클레임에서 페이로드(실제 클레임)를 반환
    }

    // 토큰에서 인증 정보 반환하는 메소드
    public Authentication getAuthenticationByToken(String token) {
        log.info("[getAuthenticationByToken] 토큰 인증 정보 조회");
        String userId = getUserIdByToken(token);
        User user = userRepository.findById(Long.valueOf(userId)).get();
        return new UsernamePasswordAuthenticationToken(
            user, token, user.getAuthorities()
        );
    }

    // 토큰에서 사용자 id만 추출하는 메소드
    public String getUserIdByToken(String token) {
        log.info("[getUserIdByToken] 토큰 기반 회원 식별 정보 추출");
        Claims claims = getClaims(token);
        return claims.get("sub", String.class);
    }

}   
```
</details>

<details>
<summary> JwtProperties.java </summary>

``` java
package com.dodream.security;

import lombok.Getter;
import lombok.Setter;
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.stereotype.Component;

@Getter
@Setter
@Component
@ConfigurationProperties("jwt")     // application.yml에 설정한 jwt.issuer, jwt.secret_key,...이 매핑
public class JwtProperties {
    private String issuer;
    private String secretKey;
    private int accessDuration;
    private int refreshDuration;
}   
```
</details>

<details>
<summary> JwtAuthenticationFilter.java </summary>

``` java
package com.dodream.security;

import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import java.io.IOException;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.security.core.Authentication;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.web.filter.OncePerRequestFilter;

@Slf4j
@RequiredArgsConstructor
public class JwtAuthenticationFilter extends OncePerRequestFilter {

    private final JwtProvider jwtProvider;
    private final static String HEADER_AUTHORIZATION = "Authorization";
    private final static String TOKEN_PREFIX = "Bearer ";

    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain)
        throws ServletException, IOException {
        String header = request.getHeader(HEADER_AUTHORIZATION);
        String token = getAccessToken(header);
        if (token != null && jwtProvider.validateToken(token)) {
            // 유효한 토큰인 경우
            Authentication authentication = jwtProvider.getAuthenticationByToken(token);
            SecurityContextHolder.getContext().setAuthentication(authentication);
        }
        // 그 다음 요청 처리 체인을 이어서 진행
        filterChain.doFilter(request, response);
    }

    private String getAccessToken(String header) {
        log.info("[getAccessToken] 토큰 값 추출, {}", header);
        if (header != null && header.startsWith(TOKEN_PREFIX)) {
            return header.substring(TOKEN_PREFIX.length());
        }
        return null;
    }
}   
```
</details>

**✅ 장점**
- 잘 구조화된 코드
  - 서비스 계층, 보안 계층, 컨트롤러 계층 분리하여 유지보수성 향상
  - 코드 가독성 좋음
- OAuth 및 JWT 기반 인증 흐름 구현
  - OAuth 인증 과정을 처리하는 메서드(oAuthUser, getAccessToken)가 구조적으로 잘 정리되어 있음
  - JWT 토큰을 이용한 사용자 인증, 리프레시 토큰을 이용한 갱신 로직(refreshToken)이 명확하게 구현
- 리프레시 토큰의 보안 처리
  - 리프레시 토큰을 쿠키에 저장하는 방식(`setRefreshTokenCookie`)을 사용하여 보안성을 높이고 있음
- 예외 처리
  - `ResponseStatusException`을 활용하여 예외 발생 시 HTTP 상태 코드와 함께 적절한 메시지 반환


**⚠️ 개선할 점**
- 토큰 검증 및 예외 처리 강화
  - `JwtProvider.validateToken(String token)` 메서드에서 예외 발생 시 단순히 `false`를 반환하는데, 어떤 예외가 발생했는지 로깅이 필요해보임
  - 예를 들어, 만료된 토큰과 위변조된 토큰을 구별하여 적절한 응답을 줄 수 있는 개선이 필요
- User 저장 로직 개선
  - login 메서드에서 `userRepository.save(user);`를 호출하는데, 기존 사용자가 있는 경우에도 저장하는 방식이라 불필요한 업데이트가 발생할 가능성이 있음.
  - 기존 사용자인 경우 저장하지 않도록 로직 개선 필요.
- JWT 필터의 성능 개선
  - `JwtAuthenticationFilter`에서 매 요청마다 토큰을 검증하는데, Redis 같은 캐시를 활용하여 성능 최적화 고려
  - Redis를 활용하여 refreshToken을 관리하는 로직을 구성을 하지 못한 아쉬움이 있음

<br/>

### 1️⃣0️⃣ Spring Batch
<details>
<summary> NotificationBatchConfig.java </summary>

``` java
 package com.dodream.job.notification;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.batch.core.Job;
import org.springframework.batch.core.Step;
import org.springframework.batch.core.configuration.annotation.JobScope;
import org.springframework.batch.core.explore.JobExplorer;
import org.springframework.batch.core.job.builder.JobBuilder;
import org.springframework.batch.core.launch.JobLauncher;
import org.springframework.batch.core.repository.JobRepository;
import org.springframework.batch.core.step.builder.StepBuilder;
import org.springframework.boot.autoconfigure.batch.BatchProperties;
import org.springframework.boot.autoconfigure.batch.JobLauncherApplicationRunner;
import org.springframework.boot.autoconfigure.condition.ConditionalOnMissingBean;
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.boot.context.properties.EnableConfigurationProperties;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.transaction.PlatformTransactionManager;
import org.springframework.util.StringUtils;

@Slf4j
@Configuration
@RequiredArgsConstructor
@EnableConfigurationProperties(BatchProperties.class)           // Spring Batch 관련 속성 활성화
public class NotificationBatchConfig {

    private final DeleteNotificationTasklet deleteNotificationTasklet;

    /*
    jobLauncherApplicationRunner 메서드
    역할: Spring Batch에서 작업 실행 시 초기화 및 실행을 담당하는 객체를 생성한다.
    조건
    @ConditionalOnMissingBean: 동일한 타입의 Bean이 없을 때만 생성된다.
    @ConditionalOnProperty: spring.batch.job.enabled 속성이 true이거나 없을 경우 활성화된다.
     */

    @Bean
    @ConditionalOnMissingBean
    @ConditionalOnProperty(prefix = "spring.batch.job", name = "enabled", havingValue = "true", matchIfMissing = true)
    public JobLauncherApplicationRunner jobLauncherApplicationRunner(JobLauncher jobLauncher,
        JobExplorer jobExplorer, JobRepository jobRepository, BatchProperties properties) {
        JobLauncherApplicationRunner runner = new JobLauncherApplicationRunner(jobLauncher, jobExplorer, jobRepository);
        String jobNames = properties.getJob().getName();
        if (StringUtils.hasText(jobNames)) {
            runner.setJobName(jobNames);
        }
        log.info("jobLauncherApplicationRunner 실행");
        return runner;
    }

    /*
    메서드 이름: "deleteNotificationStep"
    실행 로직: deleteNotificationTasklet
    트랜잭션 관리: PlatformTransactionManager로 처리
    옵션: allowStartIfComplete(true)를 통해 작업이 완료된 상태에서도 다시 실행 가능하도록 설정.
     */

    @Bean
    public Job deleteNotificationJob(JobRepository jobRepository, PlatformTransactionManager transactionManager) {
        return new JobBuilder("deleteNotificationJob", jobRepository)
            .start(deleteNotificationStep(jobRepository, transactionManager))
            .build();
    }

    @Bean
    @JobScope
    public Step deleteNotificationStep(JobRepository jobRepository, PlatformTransactionManager transactionManager) {
        return new StepBuilder("deleteNotificationStep", jobRepository)
            .tasklet(deleteNotificationTasklet, transactionManager)
            .allowStartIfComplete(true)
            .build();
    }
}
```
</details>

<details>
<summary> DeleteNotificationTasklet.java </summary>

``` java
package com.dodream.job.notification;

import com.dodream.notifications.entity.Notifications;
import com.dodream.notifications.repository.NotificationRepository;
import java.time.LocalDateTime;
import java.util.List;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.batch.core.StepContribution;
import org.springframework.batch.core.configuration.annotation.StepScope;
import org.springframework.batch.core.scope.context.ChunkContext;
import org.springframework.batch.core.step.tasklet.Tasklet;
import org.springframework.batch.repeat.RepeatStatus;
import org.springframework.stereotype.Component;

@Slf4j
@Component
@StepScope
@RequiredArgsConstructor
public class DeleteNotificationTasklet implements Tasklet {

    private final NotificationRepository notificationRepository;
    @Override
    public RepeatStatus execute(StepContribution contribution, ChunkContext chunkContext) {
        log.info("start deleting notifications : {}", LocalDateTime.now());
        List<Notifications> notificationsList = notificationRepository.findAllByCreatedAtBefore(LocalDateTime.now().minusDays(1));
        notificationRepository.deleteAll(notificationsList);
        return RepeatStatus.FINISHED;
    }

}
   
```
</details>

<details>
<summary> DeleteNotificationScheduler.java </summary>

``` java
package com.dodream.job.scheduler;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.batch.core.Job;
import org.springframework.batch.core.JobParameters;
import org.springframework.batch.core.JobParametersInvalidException;
import org.springframework.batch.core.launch.JobLauncher;
import org.springframework.batch.core.repository.JobExecutionAlreadyRunningException;
import org.springframework.batch.core.repository.JobInstanceAlreadyCompleteException;
import org.springframework.batch.core.repository.JobRestartException;
import org.springframework.scheduling.annotation.Async;
import org.springframework.scheduling.annotation.Scheduled;
import org.springframework.stereotype.Component;

@RequiredArgsConstructor
@Slf4j
@Component
public class DeleteNotificationScheduler {

    private final JobLauncher jobLauncher;
    private final Job job;

    /*
    1. 스케쥴링 및 비동기 실행 사용하여 배치 작업 실행
    2. @Async(value = "asyncNotificationExecutor") - 작업 비동기로 실행
    3. 매일 자정에 실행
     */
    @Async(value = "asyncNotificationExecutor")
    @Scheduled(cron = "0 0 0 */1 * *", zone = "Asia/Seoul")
    public void runDeleteNotificationJob() throws JobInstanceAlreadyCompleteException,
        JobExecutionAlreadyRunningException, JobParametersInvalidException, JobRestartException {
        System.out.println("runDeleteNotificationJob");
        jobLauncher.run(job, new JobParameters());
    }

}   
```
</details>

- **DelteNotificationTasklet**
  - `notificationRepository.findAllByCreatedAtBefore(LocalDateTime.now().minusDays(1))`
     - 대량 데이터 삭제 시, `findAll`을 먼저 수행하면 메모리 과부하 위험이 있음
     - `deleteAllByCreatedAtBefore`같은 직접 삭제하는 쿼리를 활용하는 것이 효율적임
     - 개선: `@Modifying @Query`를 사용하여 직접 DB에서 삭제 처리하는 방식으로 변경
  - 트랜잭션 관리
     - `Tasklet`내부에서는 명시적인 트랜잭션이 없기 때문에, 대량 삭제 시 롤백이 필요한 경우 `@Transactional`을 활용하는 것이 좋음
  - `findAll -> deleteAll` 방식 대신, 단일 쿼리로 삭제하기 때문에 성능이 개선됨  

<details>
<summary> 개선 코드 </summary>

``` java
@Component
@StepScope
@RequiredArgsConstructor
public class DeleteNotificationTasklet implements Tasklet {

    private final NotificationRepository notificationRepository;

    @Override
    public RepeatStatus execute(StepContribution contribution, ChunkContext chunkContext) {
        log.info("start deleting notifications at {}", LocalDateTime.now());
        
        int deletedCount = notificationRepository.deleteByCreatedAtBefore(LocalDateTime.now().minusDays(1));
        log.info("Deleted {} notifications", deletedCount);

        return RepeatStatus.FINISHED;
    }
}   
```
</details>

<details>
<summary> NotificationRepository.java </summary>

``` java
public interface NotificationRepository extends JpaRepository<Notifications, Long> {
    ...
    @Modifying
    @Transactional
    @Query("DELETE FROM Notifications n WHERE n.createdAt < :timestamp")
    int deleteByCreatedAtBefore(@Param("timestamp") LocalDateTime timestamp);
    ...
}   
```
</details>

- **NotificationBatchConfig**
  - 옵션 추가 `incrementer(new RunIdIncrementer())`를 활용하여 동일한 Job이 여러 번 실행될 수 있도록 설정

<details>
<summary> 개선 코드 </summary>

``` java
@Bean
public Job deleteNotificationJob(JobRepository jobRepository, PlatformTransactionManager transactionManager) {
    return new JobBuilder("deleteNotificationJob", jobRepository)
        .incrementer(new RunIdIncrementer()) // 동일 Job 실행 가능하게 설정
        .start(deleteNotificationStep(jobRepository, transactionManager))
        .build();
}   
```
</details>

- **DeleteNotificationScheduler**
  - `JobParameters`에 `timeStamp` 추가하여 Job 재실행 가능하도록 설정

<details>
<summary> 개선 코드 </summary>

``` java
@Async(value = "asyncNotificationExecutor")
@Scheduled(cron = "0 0 0 */1 * *", zone = "Asia/Seoul")
public void runDeleteNotificationJob() throws JobInstanceAlreadyCompleteException, 
    JobExecutionAlreadyRunningException, JobParametersInvalidException, JobRestartException {

    JobParameters jobParameters = new JobParametersBuilder()
        .addLong("timestamp", System.currentTimeMillis())
        .toJobParameters();

    log.info("Starting DeleteNotificationJob at {}", LocalDateTime.now());
    jobLauncher.run(job, jobParameters);
}   
```
</details>

<br/>

### 1️⃣1️⃣ Test Code
<details>
<summary> 공지사항(Notice) 서비스 테스트 코드의 일부내용 </summary>

``` java
    // @DisplayName("공지사항 내용 업데이트")
    @DisplayName("스터디 파트의 공지사항 내용에 대한 업데이트 확인 과정입니다.")
    @Test
    public void testUpdateNotice() {
        // given (사전 준비)
        UpdateNoticeRequest request = new UpdateNoticeRequest();
        request.setContent("공지사항 업데이트");
        request.setDeleted(false);

        // when (테스트 진행할 행위)
        when(noticeRepository.findById(notice.getId())).thenReturn(Optional.of(notice));
        when(studyMemberRepository.findRoleByStudyIdAndUserId(study.getId(), user.getId())).thenReturn(Optional.of(RoleEnum.ROLE_LEADER));

        UpdateNoticeResponse response = noticeService.updateNotice(notice.getId(), request, user);

        // then (행위에 대한 결과 검증)
        assertThat(response.getContent()).isEqualTo("공지사항 업데이트");
        verify(noticeRepository, times(1)).findById(notice.getId());
    }
```
</details>

**✅ 장점**
- `@Transactional`, `@Cacheable` 등의 어노테이션을 사용하여 코드의 역할을 명확하게 구분

**⚠️ 개선할 점**
- 테스트 코드 작성 시 @DisplayName의 내용을 좀 더 상세하게 작성하지 못함
  - "공지사항 내용 업데이트" -> "스터디 파트의 공지사항 내용에 대한 업데이트 확인 과정입니다."


<details>
<summary> NoticeServiceTest.java </summary>

``` java
package com.dodream.study.service;

import static org.assertj.core.api.Assertions.assertThat;
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.times;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;

import com.dodream.common.enumtype.Category;
import com.dodream.common.exception.BaseException;
import com.dodream.common.exception.ErrorCode;
import com.dodream.study.domain.NoticeRequest;
import com.dodream.study.domain.NoticeResponse;
import com.dodream.study.domain.UpdateNoticeRequest;
import com.dodream.study.domain.UpdateNoticeResponse;
import com.dodream.study.entity.Notice;
import com.dodream.study.entity.Study;
import com.dodream.study.enumtype.RoleEnum;
import com.dodream.study.repository.NoticeRepository;
import com.dodream.study.repository.StudyMemberRepository;
import com.dodream.study.repository.StudyRepository;
import com.dodream.user.entity.User;
import java.util.Optional;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

@ExtendWith(MockitoExtension.class)
class NoticeServiceTest {

    @InjectMocks
    private NoticeServiceImpl noticeService;

    @Mock
    private NoticeRepository noticeRepository;

    @Mock
    private StudyRepository studyRepository;

    @Mock
    private StudyMemberRepository studyMemberRepository;

    private User user;
    private Study study;
    private Notice notice;

    @BeforeEach
    void setUp() {
        user = User.builder()
            .id(1L)
            .username("testUser")
            .provider("provider1")
            .providerId("1")
            .build();

        study = Study.builder()
            .id(1L)
            .title("Test Study")
            .user(user)
            .category(Category.CATEGORY_ETC)
            .description("Study Description")
            .build();

        notice = Notice.builder()
            .id(1L)
            .study(study)
            .content("테스트 공지사항")
            .build();

    }

    @DisplayName("공지사항 추가")
    @Test
    public void testCreateNotice() {
        // given (사전 준비)
        NoticeRequest request = NoticeRequest.builder()
            .content("새로운 공지사항")
            .isDeleted(false)
            .build();

        // when (테스트 진행할 행위)
        when(studyRepository.findById(study.getId())).thenReturn(Optional.of(study));
        when(noticeRepository.findDeletedEmptyContentNoticeByStudyId(study.getId())).thenReturn(Optional.empty());
        when(studyMemberRepository.findRoleByStudyIdAndUserId(study.getId(), user.getId())).thenReturn(Optional.of(
            RoleEnum.ROLE_LEADER));
        when(noticeRepository.save(any(Notice.class))).thenReturn(notice);

        NoticeResponse response = noticeService.createNotice(study.getId(), request, user);

        // then (행위에 대한 결과 검증)
        assertThat(response.getContent()).isEqualTo("테스트 공지사항");
        verify(noticeRepository).save(any(Notice.class));
    }

    @DisplayName("공지사항 추가 시 예외 발생 - 스터디를 찾지 못하는 경우")
    @Test
    public void createNoticeWhenNotFoundStudy() {
        // given (사전 준비)
        NoticeRequest request = NoticeRequest.builder()
            .content("New Notice Content")
            .isDeleted(false).build();

        // when (테스트 진행할 행위)
        when(studyRepository.findById(study.getId())).thenReturn(Optional.empty());

        BaseException exception = assertThrows(BaseException.class, () -> {
            noticeService.createNotice(study.getId(), request, user);
        });

        // then (행위에 대한 결과 검증)
        assertThat(exception.getErrorCode()).isEqualTo(ErrorCode.STUDY_NOT_FOUND);

    }

    @DisplayName("공지사항 내용 업데이트")
    @Test
    public void testUpdateNotice() {
        // given (사전 준비)
        UpdateNoticeRequest request = new UpdateNoticeRequest();
        request.setContent("공지사항 업데이트");
        request.setDeleted(false);

        // when (테스트 진행할 행위)
        when(noticeRepository.findById(notice.getId())).thenReturn(Optional.of(notice));
        when(studyMemberRepository.findRoleByStudyIdAndUserId(study.getId(), user.getId())).thenReturn(Optional.of(RoleEnum.ROLE_LEADER));

        UpdateNoticeResponse response = noticeService.updateNotice(notice.getId(), request, user);

        // then (행위에 대한 결과 검증)
        assertThat(response.getContent()).isEqualTo("공지사항 업데이트");
        verify(noticeRepository, times(1)).findById(notice.getId());
    }

    @DisplayName("공지사항 업데이트 시 예외 발생 - 공지사항 찾지 못하는 경우")
    @Test
    public void updateNoticeWhenNotFoundNotice() {
        // given (사전 준비)
        UpdateNoticeRequest request = new UpdateNoticeRequest();
        request.setContent("공지사항 업데이트");
        request.setDeleted(false);

        // when (테스트 진행할 행위)
        when(noticeRepository.findById(notice.getId())).thenReturn(Optional.empty());

        BaseException exception = assertThrows(BaseException.class, () -> {
            noticeService.updateNotice(notice.getId(), request, user);
        });

        // then (행위에 대한 결과 검증)
        assertThat(exception.getErrorCode()).isEqualTo(ErrorCode.NOTICE_NOT_FOUND);
    }

    @DisplayName("공지사항 삭제")
    @Test
    public void testDeleteNotice() {
        // when (테스트 진행할 행위)
        // then (행위에 대한 결과 검증)
        when(noticeRepository.findById(notice.getId())).thenReturn(Optional.of(notice));
        when(studyMemberRepository.findRoleByStudyIdAndUserId(study.getId(), user.getId())).thenReturn(Optional.of(RoleEnum.ROLE_LEADER));

        UpdateNoticeResponse response = noticeService.deleteNotice(study.getId(), notice.getId(), user);

        assertThat(response.isDeleted()).isTrue();
        verify(noticeRepository, times(1)).findById(notice.getId());
    }

    @DisplayName("공지사항 조회")
    @Test
    public void testGetNotice() {
        // when (테스트 진행할 행위)
        // then (행위에 대한 결과 검증)
        when(noticeRepository.findByStudyIdAndNoticeId(study.getId(), notice.getId())).thenReturn(Optional.of(notice));

        NoticeResponse response = noticeService.getNoticeByStudyId(study.getId(), user);

        assertThat(response.getContent()).isEqualTo("테스트 공지사항");
        verify(noticeRepository, times(1)).findByStudyIdAndNoticeId(study.getId(), notice.getId());
    }

    @DisplayName("공지사항 조회 시 예외 발생 - 공지사항 찾지 못하는 경우")
    @Test
    public void testGetNoticeWhenNotFoundNotice() {
        // when (테스트 진행할 행위)
        // then (행위에 대한 결과 검증)
        when(noticeRepository.findByStudyIdAndNoticeId(study.getId(), notice.getId())).thenReturn(Optional.empty());

        BaseException exception = assertThrows(BaseException.class, () -> {
            noticeService.getNoticeByStudyId(study.getId(), user);
        });

        assertThat(exception.getErrorCode()).isEqualTo(ErrorCode.NOTICE_NOT_FOUND);
    }

}   
```
</details>

**✅ 장점**
- Given-When-Then 패턴 사용하여 테스트를 구조적으로 구성
- `Mockito`를 활용하여 `when().thenReturn()`을 통해 예상되는 동작을 미리 정의
- `verify()`를 사용하여 메서드 호출 여부를 확인
- `assertThrows(BaseException.class, () -> { ... })`를 사용하여 예외 발생 여부 검증
- `ErrorCode`를 활용하여 발생한 예외가 정확한지 검증


**⚠️ 개선할 점**
- `testCreateNotice()`테스트에서 assertThat(response.getContent()).isEqualTo("테스트 공지사항");는 예상된 값과 실제 저장된 값이 다를 수 있음
- 저장된 값이 `noticeRepository.save(any(Notice.class))`에서 반환된 객체인지 확인 필요
- 더 정확한 검증을 위해서는 `response.getContent()`가 `request.getContent()`와 같은지 확인하는 것이 좋음
  - 생성된 값과 반환된 값이 같은지 확인하는 것이 더 정확한 테스트 결과를 얻을 수 있음

```java
assertThat(response.getContent()).isEqualTo(request.getContent());
```

- 테스트 메서드 네이밍 일관성 유지
  - 일부 테스트 메서드는 `testCreateNotice()`, `testUpdateNotice()`처럼 `test`접두사를 사용하고 있는데 일부는 `createNoticeWhenNotFoundStudy()`처럼 `test`를 생략
  - 일관된 네이밍 스타일을 유지하면 가독성이 향상됨
  - 예를 들어 `shouldCreateNoticeSuccessfully()`, `shouldThrowExceptionWhenStudyNotFound()`등의 네이밍을 사용하면 좋을 듯


