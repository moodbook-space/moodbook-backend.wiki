# DoDream 주요 기능에 대한 코드 정리

## 📌 Login

### ✔️ 소셜 로그인
- Google, Kakao, Naver 소셜 로그인을 할 수 있도록 구현
- 로그인 성공 시 accessToken, refreshToken이 생성되며 및 메인 페이지로 이동

### 💻 code
<details>
<summary> UserController.java </summary>

```java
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
<summary> UserRepository.java </summary>

```java
package com.dodream.user.repository;

import com.dodream.user.entity.User;
import java.util.Optional;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

@Repository
public interface UserRepository extends JpaRepository<User, Long> {
    Optional<User> findByUsername(String username);
    Optional<User> findByProviderId(String providerId);

}
```
</details>

<details>
<summary> UserServiceImpl.java </summary>

```java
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



<br/>

## 📌 Main

### ✔️ 메인 화면
- 인기 문제집, 인기 스터디를 북마크, 인원수 기준대로 조회 가능하도록 구현하였습니다.
- 문제집 제목 + 스터디 제목으로 검색할 수 있도록 구현하였습니다.


### 💻 code

<details>
<summary> MainController.java </summary>

``` java
package com.dodream.main.controller;

import com.dodream.main.domain.SearchResponse;
import com.dodream.main.service.SearchService;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.web.PageableDefault;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api/search")
@RequiredArgsConstructor
public class MainController {
    private final SearchService searchService;

    // 문제집 제목 + 스터디 제목 으로 검색
    @GetMapping("")
    public ResponseEntity<Page<SearchResponse>> getSearchResult(
        @PageableDefault(page = 0, size = 12) Pageable pageable,
        @RequestParam(value = "keyword") String keyword) {
        Page<SearchResponse> searchResults = searchService.searchByKeyword(keyword, pageable);
        return ResponseEntity.ok(searchResults);
    }
}
```
</details>

<details>
<summary> MainRepository.java </summary>

``` java
package com.dodream.main.repository;

import com.dodream.book.entity.Book;
import com.dodream.study.entity.Study;
import com.dodream.study.enumtype.RoleEnum;
import java.util.List;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;

@Repository
public interface MainRepository extends JpaRepository<Book, Long> {
    @Query("SELECT b FROM Book b WHERE b.title LIKE %:keyword% AND b.secret = false")
    Page<Book> findBooksByTitle(@Param("keyword") String keyword, Pageable pageable);

    @Query("SELECT s FROM Study s WHERE s.title LIKE %:keyword%")
    Page<Study> findStudiesByTitle(@Param("keyword") String keyword,
        Pageable pageable);

    @Query("SELECT COUNT(sm) " +
        "FROM StudyMember sm " +
        "WHERE sm.study.id = :studyId " +
        "AND sm.role IN :roles")
    Long countStudyMembersByRole(@Param("studyId") Long studyId,
        @Param("roles") List<RoleEnum> roles);
}
```
</details>

<details>
<summary> SearchServiceImpl.java </summary>

``` java
package com.dodream.main.service;

import com.dodream.book.domain.BookResponse;
import com.dodream.book.entity.Book;
import com.dodream.book.repository.BookmarkRepository;
import com.dodream.main.domain.SearchResponse;
import com.dodream.main.repository.MainRepository;
import com.dodream.study.domain.StudyResponse;
import com.dodream.study.entity.Study;
import com.dodream.study.enumtype.RoleEnum;
import com.dodream.user.entity.User;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageImpl;
import org.springframework.data.domain.Pageable;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
@RequiredArgsConstructor
public class SearchServiceImpl implements SearchService {
    private final MainRepository mainRepository;
    private final BookmarkRepository bookmarkRepository;

    @Override
    @Transactional(readOnly = true)
    public Page<SearchResponse> searchByKeyword(String keyword, Pageable pageable) {
        // 문제집 검색
        Page<Book> bookPage = mainRepository.findBooksByTitle(keyword, pageable);

        // 스터디 검색
        Page<Study> studyPage = mainRepository.findStudiesByTitle(keyword, pageable);

        // 결과를 결합
        List<SearchResponse> combinedResults = new ArrayList<>();

        // 문제집 결과 추가
        bookPage.getContent().forEach(book -> {
            // 문제집 작성자 정보
            User bookUser = book.getUser();

            boolean isBookmarked = (bookUser != null) && bookmarkRepository.existsByUserIdAndBookIdAndIsDeletedFalse(bookUser.getId(), book.getId());

            BookResponse bookResponse = BookResponse.builder()
                .id(book.getId())
                .title(book.getTitle())
                .userId(book.getUser() != null ? book.getUser().getId() : null)
                .username(book.getUser() != null ? book.getUser().getUsername() : null)
                .userProfile(book.getUser() != null ? book.getUser().getProfileImage() : null)
                .bookmarkCount(bookmarkRepository.countByBookAndIsDeletedFalse(book))
                .category(book.getCategory().name())
                .createdAt(book.getCreatedAt())
                .isBookmarked(isBookmarked) // 북마크 여부 추가
                .build();
            combinedResults.add(new SearchResponse(bookResponse));
        });

        // 스터디 결과 추가
        studyPage.getContent().forEach(study -> {
            // 멤버 권한 구분
            List<RoleEnum> rolesToCount = Arrays.asList(RoleEnum.ROLE_LEADER, RoleEnum.ROLE_MEMBER);
            Long userCount = mainRepository.countStudyMembersByRole(study.getId(), rolesToCount);

            // 스터디 작성자 정보
            StudyResponse studyResponse = StudyResponse.builder()
                .id(study.getId())
                .title(study.getTitle())
                .userId(study.getUser() != null ? study.getUser().getId() : null)
                .username(study.getUser() != null ? study.getUser().getUsername() : null)
                .profileImage(study.getUser() != null ? study.getUser().getProfileImage() : null)
                .userCount(userCount)
                .category(study.getCategory())
                .createdAt(study.getCreatedAt())
                .build();
            combinedResults.add(new SearchResponse(studyResponse));
        });

        // 반환할 Page 생성
        return new PageImpl<>(combinedResults, pageable, bookPage.getTotalElements() + studyPage.getTotalElements());
    }
}
```
</details>

<br/>

## 📌 Book

### ✔️ 문제집, 문제 관련 기능
- 문제집 CRUD + 문제 CRUD
- 문제집에 문제 추가 (내 문제집이 있는/없는 경우)
- 문제집 댓글 CRUD + 실시간 댓글 알림
- 문제집 북마크 적용/해제
- 문제집 댓글 좋아요/취소
- 문제 CRUD
- 문제 풀기
- 문제 풀고 난 이후 평가하기
- 내가 푼 문제를 스터디에 추가하기


### 💻 문제집 code
- 문제집 CRUD, 문제집 메인 화면

<details>
<summary> BookController.java </summary>

``` java
package com.dodream.book.controller;

import com.dodream.book.domain.BookRequest;
import com.dodream.book.domain.BookResponse;
import com.dodream.book.domain.BookUpdateRequest;
import com.dodream.book.domain.BookUpdateResponse;
import com.dodream.book.service.BookService;
import com.dodream.user.entity.User;
import java.util.List;
import java.util.Optional;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.domain.Sort;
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
@RequestMapping("/api/books")
@RequiredArgsConstructor
public class BookController {
    private final BookService bookService;

    // 문제집 전체/카테고리별 조회
    @GetMapping("")
    public ResponseEntity<Page<BookResponse>> getAllBooks(
        @PageableDefault(page = 0, size = 12, sort = "createdAt",
            direction = Sort.Direction.DESC) Pageable pageable,
        @RequestParam(value = "category", required = false) String category,
        @RequestParam(value = "sortBybookmarks", defaultValue = "false") boolean sortByBookmarks,
        @AuthenticationPrincipal User user) {
        Page<BookResponse> bookList = bookService.getBooks(category, pageable, sortByBookmarks, user);
        return ResponseEntity.ok(bookList);
    }

    // 인기 문제집 조회 (북마크 많은 순으로 4개)
    @GetMapping("/popular")
    public ResponseEntity<Page<BookResponse>> getPopularBooks(@AuthenticationPrincipal User user) {
        Page<BookResponse> popularBookList = bookService.getPopularBooks(user);
        return ResponseEntity.ok(popularBookList);
    }

    // 문제집 개별 조회
    @GetMapping("/{id}")
    public ResponseEntity<BookResponse> getBookById(@PathVariable("id") Long id,
        @AuthenticationPrincipal User user) {
        BookResponse book = bookService.getBook(id, user);
        return ResponseEntity.ok(book);
    }

    // 문제집 제목/카테고리 수정
    @PatchMapping("/{id}")
    public ResponseEntity<BookUpdateResponse> updateBook(@AuthenticationPrincipal User user, @PathVariable("id") Long id,
        @RequestBody BookUpdateRequest bookUpdateRequest) {

        BookUpdateResponse updateBookTitle = bookService.updateBook(user, id, bookUpdateRequest);
        return ResponseEntity.ok(updateBookTitle);
    }

    // 문제집 삭제
    @DeleteMapping("/{id}")
    public ResponseEntity<BookResponse> deleteBook(@AuthenticationPrincipal User user, @PathVariable("id") Long id) {
        bookService.deleteBook(id, user);
        return ResponseEntity.noContent().build(); // 204 No Content
    }

    // 문제집 생성
    @PostMapping("")
    public ResponseEntity<BookResponse> createBook(@AuthenticationPrincipal User user, @RequestBody BookRequest bookRequest) {
        bookRequest.setUsername(user.getUsername()); // user 가져오기
        BookResponse addedBook = bookService.addBook(user, bookRequest);
        return ResponseEntity.ok(addedBook);
    }

    // 문제집 제목으로 검색
    @GetMapping("/search")
    public ResponseEntity<Page<BookResponse>> searchBooks(
        @PageableDefault(page = 0, size = 12, sort = "createdAt",
            direction = Sort.Direction.DESC) Pageable pageable,
        @RequestParam(value = "keyword", required = false) String keyword,
        @AuthenticationPrincipal User user) {
        Page<BookResponse> bookList = bookService.searchBooksByKeyword(keyword, pageable, user);
        return ResponseEntity.ok(bookList);
    }

}
```
</details>

<details>
<summary> BookRepository.java </summary>

``` java
package com.dodream.book.repository;

import com.dodream.book.entity.Book;
import com.dodream.common.enumtype.Category;
import java.util.List;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;

@Repository
public interface BookRepository extends JpaRepository<Book, Long> {

    // 공개 문제집 전체 북마크 순으로 조회
    @Query("SELECT b FROM Book b LEFT JOIN Bookmark bm ON b.id = bm.book.id AND bm.isDeleted = false GROUP BY b ORDER BY COUNT(bm.id) DESC")
    Page<Book> findAllBySecretFalseOrderByBookmarkCount(Pageable pageable);

    // 공개 문제집 전체 최신순 조회
    Page<Book> findAllBySecretFalseOrderByCreatedAtDesc(Pageable pageable);

    // 공개 문제집 카테고리별로 전체 북마크 순으로 조회
    @Query("SELECT b FROM Book b LEFT JOIN Bookmark bm ON b.id = bm.book.id AND bm.isDeleted = false WHERE b.category = :category GROUP BY b ORDER BY COUNT(bm.id) DESC")
    Page<Book> findAllByCategoryAndSecretFalseOrderByBookmarkCount(@Param("category") Category category, Pageable pageable);

    // 공개 문제집 카테고리별로 전체 최신순 조회
    Page<Book> findAllByCategoryAndSecretFalseOrderByCreatedAtDesc(Category category, Pageable pageable);

    // 문제집 제목으로 검색 (공개 문제집만 검색 가능) 최신순으로 정렬
    Page<Book> findAllByTitleContainingAndSecretFalseOrderByCreatedAtDesc(String title, Pageable pageable);

    Page<Book> findByUserIdAndSecretFalseOrderByCreatedAtDesc(Long userId, Pageable pageable);

    Page<Book> findByUserIdOrderByCreatedAtDesc(Long id, Pageable pageable);
}
```
</details>

<details>
<summary> BookServiceImpl.java </summary>

``` java
package com.dodream.book.service;

import com.dodream.book.domain.BookRequest;
import com.dodream.book.domain.BookResponse;
import com.dodream.book.domain.BookUpdateRequest;
import com.dodream.book.domain.BookUpdateResponse;
import com.dodream.book.entity.Book;
import com.dodream.book.repository.BookCommentRepository;
import com.dodream.book.repository.BookRepository;
import com.dodream.book.repository.BookmarkRepository;
import com.dodream.common.enumtype.Category;
import com.dodream.common.exception.BaseException;
import com.dodream.common.exception.ErrorCode;
import com.dodream.user.entity.User;
import java.util.List;
import java.util.Optional;
import javax.swing.text.html.Option;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageImpl;
import org.springframework.data.domain.PageRequest;
import org.springframework.data.domain.Pageable;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
@RequiredArgsConstructor
public class BookServiceImpl implements BookService {
    private final BookRepository bookRepository;
    private final BookmarkRepository bookmarkRepository;
    private final BookCommentRepository bookCommentRepository;

    @Override
    @Transactional(readOnly = true)
    public Page<BookResponse> getBooks(String category, Pageable pageable,
        boolean sortByBookmarks, User user) {
        if (category != null) {
            return getBookListByCategory(pageable, category, sortByBookmarks, user);
        } else {
            return getBookList(pageable, sortByBookmarks, user);
        }
    }

    // 문제집 전체 조회
    @Override
    @Transactional(readOnly = true)
    public Page<BookResponse> getBookList(Pageable pageable, boolean sortByBookmarks, User user) {
        Page<Book> bookPage;
        if (sortByBookmarks) {
            bookPage = bookRepository.findAllBySecretFalseOrderByBookmarkCount(pageable);
        } else {
            bookPage = bookRepository.findAllBySecretFalseOrderByCreatedAtDesc(pageable);
        }

        if (bookPage == null) {
            bookPage = Page.empty();
        }

        return convertToBookResponsePage(bookPage, user);
    }

    // 문제집 카테고리별 조회
    @Override
    @Transactional(readOnly = true)
    public Page<BookResponse> getBookListByCategory(Pageable pageable, String category,
            boolean sortByBookmarks, User user) {
        Category categoryEnum;
        try {
            categoryEnum = Category.valueOf(category.toUpperCase());
        } catch (IllegalArgumentException e) {
            throw new BaseException(ErrorCode.BOOK_CATEGORY_ERROR);
        }

        Page<Book> bookPage;
        if (sortByBookmarks) {
            bookPage = bookRepository.findAllByCategoryAndSecretFalseOrderByBookmarkCount(categoryEnum, pageable);
        } else {
            bookPage = bookRepository.findAllByCategoryAndSecretFalseOrderByCreatedAtDesc(categoryEnum, pageable);
        }

        if (bookPage == null) {
            bookPage = Page.empty();
        }

        return convertToBookResponsePage(bookPage, user);
    }

    // 문제집 북마크 많은 순 4개 조회
    @Override
    @Transactional(readOnly = true)
    public Page<BookResponse> getPopularBooks(User user) {
        Pageable pageable = PageRequest.of(0, 4);
        Page<Book> popularBooksPage = bookRepository.findAllBySecretFalseOrderByBookmarkCount(pageable);

        return convertToBookResponsePage(popularBooksPage, user);
    }

    // 문제집 개별 조회
    @Override
    @Transactional(readOnly = true)
    public BookResponse getBook(Long id, User user) {
        Book book = bookRepository.findById(id)
            .orElseThrow(() -> new BaseException(ErrorCode.BOOK_NOT_FOUND));

        boolean isBookmarked = (user != null) && bookmarkRepository.existsByUserIdAndBookIdAndIsDeletedFalse(user.getId(), book.getId());

        return BookResponse.builder()
            .id(book.getId())
            .title(book.getTitle())
            .userId(book.getUser() != null ? book.getUser().getId() : null)
            .username(book.getUser() != null ? book.getUser().getUsername() : null)
            .userProfile(book.getUser() != null ? book.getUser().getProfileImage() : null)
            .bookmarkCount(bookmarkRepository.countByBookAndIsDeletedFalse(book))
            .category(book.getCategory().name())
            .createdAt(book.getCreatedAt())
            .isBookmarked(isBookmarked) // 북마크 여부 추가
            .build();
    }

    // 문제집 제목으로 검색
    @Override
    @Transactional
    public Page<BookResponse> searchBooksByKeyword(String keyword, Pageable pageable, User user) {
        Page<Book> bookList = bookRepository.findAllByTitleContainingAndSecretFalseOrderByCreatedAtDesc(keyword, pageable);

        // 해당 검색어와 일치하는 문제집이 없는 경우 예외처리
        if(bookList.isEmpty()) {
            throw new BaseException(ErrorCode.BOOK_SEARCH_NOT_FOUND);
        }

        return convertToBookResponsePage(bookList, user);
    }

    // 문제집 생성
    @Override
    @Transactional
    public BookResponse addBook(User user, BookRequest bookRequest) {
        Book book = bookRequest.toEntity(user);
        Book savedBook = bookRepository.save(book);

        return BookResponse.builder()
            .id(savedBook.getId())
            .title(savedBook.getTitle())
            .userId(book.getUser() != null ? book.getUser().getId() : null)
            .username(user.getUsername())  // 현재 로그인한 사용자 이름
            .userProfile(book.getUser() != null ? book.getUser().getProfileImage() : null)
            .bookmarkCount(0L)             // 초기 북마크 수
            .category(savedBook.getCategory().name())
            .createdAt(savedBook.getCreatedAt()) // 실제 생성된 날짜 사용
            .build();
    }

    // 문제집 제목/카테고리 수정
    @Override
    @Transactional
    public BookUpdateResponse updateBook(User user, Long id, BookUpdateRequest request) {
        // Book 조회
        Book book = bookRepository.findById(id)
            .orElseThrow(() -> new BaseException(ErrorCode.BOOK_NOT_FOUND));

        // 문제집 소유자 확인
        if (!book.getUser().getId().equals(user.getId())) {
            throw new BaseException(ErrorCode.ACCESS_DENIED);
        }

        // title이 전달되었으면 수정
        if (request.getTitle() != null && !request.getTitle().trim().isEmpty()) {
            book.setTitle(request.getTitle());
        }

        // category가 전달되었으면 수정
        if (request.getCategory() != null && !request.getCategory().trim().isEmpty()) {
            // Category String을 Category Enum으로 변환
            Category category;
            try {
                category = Category.valueOf(request.getCategory()); // String -> Category Enum 변환
            } catch (IllegalArgumentException e) {
                throw new BaseException(ErrorCode.INVALID_EVALUATION); // 유효하지 않은 카테고리 처리
            }
            book.setCategory(category);
        }

        // 수정된 정보로 BookUpdateResponse 반환
        return BookUpdateResponse
            .builder()
            .id(book.getId())
            .title(book.getTitle())
            .category(book.getCategory().name())
            .build();
    }


    // 문제집 삭제
    @Override
    @Transactional
    public void deleteBook(Long id, User user) {
        Book book = bookRepository.findById(id)
            .orElseThrow(() -> new BaseException(ErrorCode.BOOK_NOT_FOUND));

        // 문제집 소유자 확인
        if (!book.getUser().getId().equals(user.getId())) {
            throw new BaseException(ErrorCode.ACCESS_DENIED);
        }

        bookmarkRepository.deleteByBook(book);
        bookCommentRepository.deleteByBookId(book.getId());
        bookRepository.delete(book);
    }

    // 전체 조회할때 사용하는 List
    private Page<BookResponse> convertToBookResponsePage(Page<Book> bookPage, User user) {
        List<BookResponse> bookResponses = bookPage.getContent().stream()
            .map(book -> {
                boolean isBookmarked = (user != null) && bookmarkRepository.existsByUserIdAndBookIdAndIsDeletedFalse(user.getId(), book.getId());

                return BookResponse.builder()
                    .id(book.getId())
                    .title(book.getTitle())
                    .userId(book.getUser() != null ? book.getUser().getId() : null)
                    .username(book.getUser() != null ? book.getUser().getUsername() : null)
                    .userProfile(book.getUser() != null ? book.getUser().getProfileImage() : null)
                    .bookmarkCount(bookmarkRepository.countByBookAndIsDeletedFalse(book))
                    .category(book.getCategory().name())
                    .createdAt(book.getCreatedAt())
                    .isBookmarked(isBookmarked) // 북마크 여부 추가
                    .build();
            })
            .toList();

        return new PageImpl<>(bookResponses, bookPage.getPageable(), bookPage.getTotalElements());
    }

}

```
</details>

---

### 💻 문제집 북마크 code
- 문제집에 북마크 추가/취소

<details>
<summary> BookmarkController.java </summary>

``` java
package com.dodream.book.controller;

import com.dodream.book.domain.BookmarkResponse;
import com.dodream.book.service.BookmarkService;
import com.dodream.user.entity.User;
import lombok.RequiredArgsConstructor;
import org.springframework.http.ResponseEntity;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api/books")
@RequiredArgsConstructor
public class BookmarkController {
    private final BookmarkService bookmarkService;

    @PostMapping("/{id}/bookmark")
    public ResponseEntity<BookmarkResponse> addBookToBookmark(@AuthenticationPrincipal User user, @PathVariable("id") Long id) {
        BookmarkResponse bookmarkResponse = bookmarkService.toggleBookmark(user, id);
        return ResponseEntity.ok(bookmarkResponse);
    }

}
```
</details>

<details>
<summary> BookmarkRepository.java </summary>

``` java
package com.dodream.book.repository;

import com.dodream.book.entity.Book;
import com.dodream.book.entity.Bookmark;
import com.dodream.user.entity.User;
import java.util.List;
import java.util.Optional;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

@Repository
public interface BookmarkRepository extends JpaRepository<Bookmark, Integer> {

    // 특정 문제집의 북마크 수 count (is_deleted = false 인 경우에만)
    long countByBookAndIsDeletedFalse(Book book);

    // 북마크하기
    Optional<Bookmark> findByUserAndBook(User user, Book book);

    // 유저 북마크 목록
    Page<Bookmark> findByUserIdAndIsDeletedFalseOrderByBookCreatedAtDesc(Long userId, Pageable pageable);

    // 문제집 ID로 삭제
    void deleteByBook(Book book);

    // 로그인한 사용자가 북마크 했는지 여부
    boolean existsByUserIdAndBookIdAndIsDeletedFalse(Long userId, Long bookId);
}

```
</details>

<details>
<summary> BookmarkServiceImpl.java </summary>

``` java
package com.dodream.book.service;

import com.dodream.book.domain.BookmarkResponse;
import com.dodream.book.entity.Book;
import com.dodream.book.entity.Bookmark;
import com.dodream.book.repository.BookRepository;
import com.dodream.book.repository.BookmarkRepository;
import com.dodream.common.exception.BaseException;
import com.dodream.common.exception.ErrorCode;
import com.dodream.user.entity.User;
import jakarta.transaction.Transactional;
import java.util.Optional;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;

@Service
@RequiredArgsConstructor
public class BookmarkServiceImpl implements BookmarkService {
    private final BookmarkRepository bookmarkRepository;
    private final BookRepository bookRepository;

    @Override
    @Transactional
    public BookmarkResponse toggleBookmark(User user, Long id) {
        // 북마크할 문제집
        Book book = bookRepository.findById(id)
            .orElseThrow(() -> new BaseException(ErrorCode.BOOK_NOT_FOUND));

        // 북마크 조회
        Optional<Bookmark> existingBookmark = bookmarkRepository.findByUserAndBook(user, book);
        BookmarkResponse bookmarkResponse;

        if (existingBookmark.isPresent()) {
            // 기존 북마크가 존재하는 경우 (북마크 취소)
            Bookmark bookmark = existingBookmark.get();
            boolean newIsDeleted = !bookmark.isDeleted(); // 새로운 isDeleted 값 계산

            // 업데이트된 북마크 저장
            bookmarkRepository.save(Bookmark.builder()
                .id(bookmark.getId())
                .isDeleted(newIsDeleted)
                .user(bookmark.getUser())
                .book(bookmark.getBook())
                .build());

            // 응답 객체 생성
            bookmarkResponse = BookmarkResponse.builder()
                .id(bookmark.getId())
                .isDeleted(newIsDeleted)
                .userId(user.getId())
                .bookId(book.getId())
                .build();

        } else {
            // 새로운 북마크 생성
            Bookmark newBookmark = Bookmark.builder()
                .user(user)
                .book(book)
                .isDeleted(false) // 기본값은 false
                .build();

            // 새로운 북마크 저장
            bookmarkRepository.save(newBookmark);

            // 응답 객체 생성
            bookmarkResponse = BookmarkResponse.builder()
                .id(newBookmark.getId())
                .isDeleted(false)
                .userId(user.getId())
                .bookId(book.getId())
                .build();
        }

        return bookmarkResponse;
    }

}
```
</details>

---

### 💻 문제집 댓글 code
- 문제집 댓글 CRUD
- 실시간 댓글 알림(내 문제집에 댓글이 달리면 알림 전송)

<details>
<summary> BookCommentController.java </summary>

``` java
package com.dodream.book.controller;

import com.dodream.book.domain.BookCommentRequest;
import com.dodream.book.domain.BookCommentResponse;
import com.dodream.book.domain.BookCommentUpdateRequest;
import com.dodream.book.domain.BookCommentUpdateResponse;
import com.dodream.book.service.BookCommentService;
import com.dodream.user.entity.User;
import java.util.List;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.domain.Sort;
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
@RequestMapping("/api/books")
@RequiredArgsConstructor
public class BookCommentController {

    private final BookCommentService bookCommentService;

    // 댓글 조회 (최신순 / 좋아요 순으로 정렬 가능)
    @GetMapping("/{id}/comments")
    public ResponseEntity<Page<BookCommentResponse>> getAllComments(
        @PageableDefault(page = 0, size = 5, sort = "createdAt",
            direction = Sort.Direction.DESC) Pageable pageable,
        @PathVariable("id") Long id,
        @RequestParam(value = "sortByLikes", required = false) boolean isSortByLikes,
        @AuthenticationPrincipal User user) {
        Page<BookCommentResponse> bookCommentList = bookCommentService.getCommentList(pageable, id, isSortByLikes, user);
        return ResponseEntity.ok(bookCommentList);
    }

    // 댓글 생성
    @PostMapping("/{id}/comments")
    public ResponseEntity<BookCommentResponse> createComment(@PathVariable("id") Long id,
        @AuthenticationPrincipal User user, @RequestBody BookCommentRequest bookCommentRequest) {
        BookCommentResponse savedComment = bookCommentService.addComment(id, user, bookCommentRequest);
        return ResponseEntity.ok(savedComment);
    }

    // 댓글 수정
    @PatchMapping("/{id}/comments/{commentId}")
    public ResponseEntity<?> updateComment(@PathVariable("id") Long id, @PathVariable("commentId") Long commentId,
        @RequestBody BookCommentUpdateRequest bookCommentUpdateRequest, @AuthenticationPrincipal User user) {
        BookCommentUpdateResponse updatedComment = bookCommentService.updateComment(commentId, user, bookCommentUpdateRequest);
        return ResponseEntity.ok(updatedComment);
    }

    // 댓글 삭제
    @DeleteMapping("/{id}/comments/{commentId}")
    public ResponseEntity<Void> deleteComment(@PathVariable("id") Long id, @PathVariable("commentId") Long commentId
        , @AuthenticationPrincipal User user) {
        bookCommentService.deleteComment(commentId, user);
        return ResponseEntity.noContent().build(); // 204 No Content
    }

}
```
</details>

<details>
<summary> BookCommentRepository.java </summary>

``` java
package com.dodream.book.repository;

import com.dodream.book.entity.BookComment;
import java.util.List;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;

@Repository
public interface BookCommentRepository extends JpaRepository<BookComment, Long> {

    // 최신순 댓글 전체 조회
    Page<BookComment> findByBookIdOrderByCreatedAtDesc(Pageable pageable, Long bookId);

    // 유저 댓글 목록 조회
    Page<BookComment> findByUserIdOrderByCreatedAtDesc(Long userId, Pageable pageable);

    // 좋아요순 댓글 전체 조회
    @Query("SELECT bc FROM BookComment bc LEFT JOIN BookCommentLike bcl ON bc.id = bcl.commentId.id AND bcl.isDeleted = false " +
        "WHERE bc.book.id = :bookId GROUP BY bc ORDER BY COUNT(bcl.id) DESC")
    Page<BookComment> findByBookIdOrderByLikeCountDesc(Pageable pageable, @Param("bookId") Long bookId);

    // 문제집 ID로 삭제
    void deleteByBookId(Long bookId);

}

```
</details>


<details>
<summary> BookCommentServiceImpl.java </summary>

``` java
package com.dodream.book.service;

import com.dodream.book.domain.BookCommentRequest;
import com.dodream.book.domain.BookCommentResponse;
import com.dodream.book.domain.BookCommentUpdateRequest;
import com.dodream.book.domain.BookCommentUpdateResponse;
import com.dodream.book.entity.Book;
import com.dodream.book.entity.BookComment;
import com.dodream.book.repository.BookCommentLikeRepository;
import com.dodream.book.repository.BookCommentRepository;
import com.dodream.book.repository.BookRepository;
import com.dodream.common.exception.BaseException;
import com.dodream.common.exception.ErrorCode;
import com.dodream.notifications.enumtype.NotifyType;
import com.dodream.notifications.service.NotificationService;
import com.dodream.user.entity.User;
import java.time.LocalDateTime;
import java.util.List;
import java.util.stream.Collectors;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageImpl;
import org.springframework.data.domain.Pageable;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
@RequiredArgsConstructor
public class BookCommentServiceImpl implements BookCommentService {

    private final BookCommentRepository bookCommentRepository;
    private final BookCommentLikeRepository bookCommentLikeRepository;
    private final BookRepository bookRepository;
    private final NotificationService notificationService;


    @Override
    @Transactional(readOnly = true)
    public Page<BookCommentResponse> getCommentList(Pageable pageable, Long id, boolean isSortByLikes, User user) {
        // 문제집 ID가 존재하지 않는 경우 예외 처리
        if (!bookRepository.existsById(id)) {
            throw new BaseException(ErrorCode.BOOK_ID_NOT_FOUND);
        }

        Page<BookComment> comments;

        // 좋아요 순으로 정렬할 경우
        if (isSortByLikes) {
            comments = bookCommentRepository.findByBookIdOrderByLikeCountDesc(pageable, id);
        } else {
            comments = bookCommentRepository.findByBookIdOrderByCreatedAtDesc(pageable, id);
        }

        // 응답 객체 생성
        List<BookCommentResponse> responses = comments.stream()
            .map(comment -> {
                boolean isLiked = (user != null) && bookCommentLikeRepository.existsByUserIdAndCommentIdAndIsDeletedFalse(user.getId(), comment);

                return BookCommentResponse.builder()
                    .id(comment.getId())
                    .comment(comment.getComment())
                    .userId(comment.getUser().getId())
                    .username(
                        comment.getUser().getUsername() != null ? comment.getUser().getUsername()
                            : null)
                    .userProfile(comment.getUser().getProfileImage() != null ? comment.getUser().getProfileImage() : null)
                    .likeCount(bookCommentLikeRepository.countByCommentIdAndIsDeletedFalse(
                        comment)) // 좋아요 수 카운트
                    .bookId(comment.getBook().getId())
                    .createdAt(comment.getCreatedAt())
                    .isLiked(isLiked)
                    .build();
            })
            .collect(Collectors.toList());

        return new PageImpl<>(responses, pageable, comments.getTotalElements());
    }

    // 문제집 댓글 생성
    @Override
    @Transactional
    public BookCommentResponse addComment(Long id, User user,
        BookCommentRequest bookCommentRequest) {
        // 책 정보 조회
        Book book = bookRepository.findById(id)
            .orElseThrow(() -> new BaseException(ErrorCode.BOOK_NOT_FOUND));

        BookComment comment = BookComment.builder()
            .comment(bookCommentRequest.getComment())
            .user(user)
            .book(book)
            .createdAt(LocalDateTime.now())
            .build();

        // 댓글 저장
        BookComment savedComment = bookCommentRepository.save(comment);

        // 내 문제집 댓글 알림 신청 - 문제집 만든 사람에게 전송
        User bookCreator = book.getUser();
        String content =
            savedComment.getUser().getUsername() + "님이 "
                + book.getTitle() + "에 "
                + "댓글을 남겼습니다.";
        String url = "/api/books/" + savedComment.getBook().getId() + "/comments";

        notificationService.notifyDoDreamClient(
            bookCreator,
            NotifyType.BOOK_COMMENT,
            content,
            url,
            bookCreator.getUsername()
        );

        // 댓글 좋아요 여부
        boolean isLiked = (user != null) && bookCommentLikeRepository.existsByUserIdAndCommentIdAndIsDeletedFalse(user.getId(), comment);

        // 응답 객체 생성
        return BookCommentResponse.builder()
            .id(savedComment.getId())
            .comment(savedComment.getComment())
            .userId(savedComment.getUser().getId())
            .username(savedComment.getUser().getUsername() != null ? savedComment.getUser().getUsername() : null)
            .userProfile(comment.getUser().getProfileImage() != null ? comment.getUser().getProfileImage() : null)
            .bookId(savedComment.getBook().getId())
            .likeCount(0L) // 초기 좋아요 수 0
            .createdAt(savedComment.getCreatedAt())
            .isLiked(isLiked)
            .build();
    }

    // 문제집 댓글 수정
    @Override
    @Transactional
    public BookCommentUpdateResponse updateComment(Long commentId, User user, BookCommentUpdateRequest bookCommentUpdateRequest) {
        // 댓글 정보 조회
        BookComment comment = bookCommentRepository.findById(commentId)
            .orElseThrow(() -> new BaseException(ErrorCode.BOOK_COMMENT_NOT_FOUND));

        // 댓글 작성자 확인
        if (!comment.getUser().getId().equals(user.getId())) {
            throw new BaseException(ErrorCode.ACCESS_DENIED);
        }

        // 댓글 수정
        comment.updateComment(bookCommentUpdateRequest.getComment()); // 댓글 내용과 updatedAt 갱신

        // 응답 객체 생성
        return BookCommentUpdateResponse.builder()
            .userId(user.getId())
            .comment(comment.getComment()) // 수정된 댓글 내용 반환
            .build();
    }

    // 문제집 댓글 삭제
    @Override
    @Transactional
    public void deleteComment(Long commentId, User user) {
        // 댓글 정보 조회
        BookComment comment = bookCommentRepository.findById(commentId)
            .orElseThrow(() -> new BaseException(ErrorCode.BOOK_COMMENT_NOT_FOUND));

        // 댓글 작성자 확인
        if (!comment.getUser().getId().equals(user.getId())) {
            throw new BaseException(ErrorCode.ACCESS_DENIED);
        }

        // 댓글 삭제
        bookCommentLikeRepository.deleteByCommentId(comment);
        bookCommentRepository.delete(comment);
    }
}
```
</details>

---

### 💻 문제집 댓글 좋아요 code
- 문제집 댓글 좋아요/취소

<details>
<summary> BookCommentLikeController.java </summary>

``` java
package com.dodream.book.controller;

import com.dodream.book.domain.BookCommentLikeResponse;
import com.dodream.book.service.BookCommentLikeService;
import com.dodream.user.entity.User;
import lombok.RequiredArgsConstructor;
import org.springframework.http.ResponseEntity;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api/books")
@RequiredArgsConstructor
public class BookCommentLikeController {
    private final BookCommentLikeService bookCommentLikeService;

    @PostMapping("/{id}/comments/{commentId}/like")
    public ResponseEntity<BookCommentLikeResponse> toggleCommentLike(@AuthenticationPrincipal User user, @PathVariable("id") Long id,
        @PathVariable("commentId") Long commentId) {
        BookCommentLikeResponse commentLike = bookCommentLikeService.toggleCommentLike(user, commentId);
        return ResponseEntity.ok(commentLike);
    }

}
```
</details>

<details>
<summary> BookCommentLikeRepository.java </summary>

``` java
package com.dodream.book.repository;

import com.dodream.book.entity.BookComment;
import com.dodream.book.entity.BookCommentLike;
import com.dodream.user.entity.User;
import java.util.List;
import java.util.Optional;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;

@Repository
public interface BookCommentLikeRepository extends JpaRepository<BookCommentLike, Long> {

    // 좋아요 수 계산 (isDeleted가 false인 것들만)
    @Query("SELECT COUNT(bl) FROM BookCommentLike bl WHERE bl.commentId = :commentId AND bl.isDeleted = false")
    long countByCommentIdAndIsDeletedFalse(@Param("commentId") BookComment commentId);

    // 유저 좋아요 목록 조회
    Page<BookCommentLike> findByUserIdAndIsDeletedFalseOrderByCommentId_CreatedAtDesc(Long userId,
        Pageable pageable);

    // 좋아요 조회
    Optional<BookCommentLike> findByUserAndCommentId(User user, BookComment commentId);

    // comment ID로 삭제
    void deleteByCommentId(BookComment commentId);

    // 로그인한 사용자가 좋아요 했는지 여부
    boolean existsByUserIdAndCommentIdAndIsDeletedFalse(Long userId, BookComment commentId);

}

```
</details>

<details>
<summary> BookCommentLikeServiceImpl.java </summary>

``` java
package com.dodream.book.service;

import com.dodream.book.domain.BookCommentLikeResponse;
import com.dodream.book.entity.BookComment;
import com.dodream.book.entity.BookCommentLike;
import com.dodream.book.repository.BookCommentLikeRepository;
import com.dodream.book.repository.BookCommentRepository;
import com.dodream.common.exception.BaseException;
import com.dodream.common.exception.ErrorCode;
import com.dodream.user.entity.User;
import java.util.Optional;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
@RequiredArgsConstructor
public class BookCommentLikeServiceImpl implements BookCommentLikeService {
    private final BookCommentLikeRepository bookCommentLikeRepository;
    private final BookCommentRepository bookCommentRepository;

    @Override
    @Transactional
    public BookCommentLikeResponse toggleCommentLike(User user, Long commentId) {
        // 좋아요할 댓글 확인
        BookComment comment = bookCommentRepository.findById(commentId)
            .orElseThrow(() -> new BaseException(ErrorCode.BOOK_COMMENT_NOT_FOUND));

        // 좋아요 조회
        Optional<BookCommentLike> existingLike = bookCommentLikeRepository.findByUserAndCommentId(user, comment);
        BookCommentLikeResponse likeResponse;

        // 이미 좋아요가 존재하는 경우 (좋아요 취소)
        if (existingLike.isPresent()) {
            BookCommentLike like = existingLike.get();
            boolean newIsDeleted = !like.isDeleted(); // 새로운 isDeleted 값 계산

            // 업데이트된 좋아요 저장
            bookCommentLikeRepository.save(BookCommentLike.builder()
                .id(like.getId())
                .isDeleted(newIsDeleted)
                .user(like.getUser())
                .commentId(like.getCommentId())
                .build());

            // 응답 객체 생성
            likeResponse = BookCommentLikeResponse.builder()
                .id(like.getId())
                .isDeleted(newIsDeleted)
                .userId(user.getId())
                .commentId(comment.getId())
                .build();
        } else {
            // 새로운 좋아요 생성
            BookCommentLike newLike = BookCommentLike.builder()
                .user(user)
                .commentId(comment)
                .isDeleted(false) // 기본값은 false
                .build();

            // 새로운 좋아요 저장
            bookCommentLikeRepository.save(newLike);

            // 응답 객체 생성
            likeResponse = BookCommentLikeResponse.builder()
                .id(newLike.getId())
                .isDeleted(false)
                .userId(user.getId())
                .commentId(comment.getId())
                .build();
        }

        return likeResponse;

    }
}
```
</details>

---

### 💻 문제집 문제 code
- 문제 CRUD
- 문제를 내 문제집에 추가

<details>
<summary> QuestionController.java </summary>

``` java
package com.dodream.book.controller;

import com.dodream.book.domain.AddToMyBooksRequest;
import com.dodream.book.domain.AddToMyBooksResponse;
import com.dodream.book.domain.QuestionRequest;
import com.dodream.book.domain.QuestionResponse;
import com.dodream.book.domain.QuestionListResponse;
import com.dodream.book.service.QuestionService;
import com.dodream.user.entity.User;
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
@RequestMapping("/api/books")
@RequiredArgsConstructor
public class QuestionController {
    private final QuestionService questionService;

    // 문제 전체 조회 (최신순 조회)
    @GetMapping("/{id}/questions")
    public ResponseEntity<Page<QuestionListResponse>> getAllQuestions(
        @PageableDefault(page = 0, size = 5, sort = "createdAt", direction = Sort.Direction.DESC) Pageable pageable,
        @PathVariable("id") Long bookId,
        @AuthenticationPrincipal User user
    ) {
        // 최신순으로만 조회
        Page<QuestionListResponse> questionList = questionService.getQuestions(pageable, bookId, user);
        return ResponseEntity.ok(questionList);
    }


    // 내가 푼 문제 제외 조회하기
    @GetMapping("/{id}/questions/my")
    public ResponseEntity<Page<QuestionListResponse>> getMyQuestions(
        @PageableDefault(page = 0, size = 5, sort = "createdAt", direction = Direction.DESC) Pageable pageable,
        @PathVariable("id") Long bookId,
        @AuthenticationPrincipal User user
    ) {
        Page<QuestionListResponse> questionList = questionService.getQuestionsExceptMy(pageable, bookId, user);
        return ResponseEntity.ok(questionList);
    }

    // 문제 개별 조회 (문제 풀기 페이지)
    @GetMapping("/{id}/questions/{questionId}")
    public ResponseEntity<QuestionResponse> getQuestion(@PathVariable("id") Long id, @PathVariable("questionId") Long questionId) {
        QuestionResponse question = questionService.getOneQuestion(id, questionId);
        return ResponseEntity.ok(question);
    }

    // 문제 생성
    @PostMapping("/{id}/questions")
    public ResponseEntity<QuestionResponse> addQuestion(@PathVariable("id") Long id,
        @AuthenticationPrincipal User user, @RequestBody QuestionRequest questionRequest) {
        QuestionResponse addedQuestion = questionService.addQuestion(id, user, questionRequest);
        return ResponseEntity.ok(addedQuestion);
    }

    // 문제 수정 (문제, 모범답안 둘 다 수정 가능)
    @PatchMapping("/{id}/questions/{questionId}")
    public ResponseEntity<QuestionResponse> updateQuestion(@PathVariable("id") Long id,
        @PathVariable("questionId") Long questionId, @AuthenticationPrincipal User user,
        @RequestBody QuestionRequest questionRequest) {
        QuestionResponse response = questionService.updateQuestion(id, questionId, questionRequest, user);
        return ResponseEntity.ok(response);
    }

    // 문제 삭제
    @DeleteMapping("/{id}/questions/{questionId}")
    public ResponseEntity<QuestionResponse> deleteQuestion(@PathVariable("id") Long id,
        @PathVariable("questionId") Long questionId, @AuthenticationPrincipal User user) {
        questionService.deleteQuestion(id, questionId, user);
        return ResponseEntity.noContent().build(); // 204 No Content
    }

    // 문제를 내 문제집에 추가
    @PostMapping("/{id}/questions/{questionId}/books")
    public ResponseEntity<AddToMyBooksResponse> addQuestionToBooks(
        @AuthenticationPrincipal User user,
        @PathVariable("id") Long id,
        @PathVariable("questionId") Long questionId,
        @RequestBody AddToMyBooksRequest request) {

        AddToMyBooksResponse response = questionService.addQuestionToBooks(id, questionId, request, user);
        return ResponseEntity.ok(response);
    }

    // 문제 제목으로 검색해서 결과 조회
    @GetMapping("/{id}/questions/search")
    public ResponseEntity<Page<QuestionListResponse>> searchQuestions(
        @PathVariable("id") Long id,
        @RequestParam("keyword") String keyword, Pageable pageable) {
        Page<QuestionListResponse> questions = questionService.searchQuestions(id, keyword, pageable);
        return ResponseEntity.ok(questions);
    }

}

```
</details>

<details>
<summary> QuestionRepository.java </summary>

``` java
package com.dodream.book.repository;

import com.dodream.book.entity.Question;
import java.util.List;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

@Repository
public interface QuestionRepository extends JpaRepository<Question, Long> {

    // 최신순으로 문제 전체 조회 (문제, 생성 날짜만 보여짐)
    Page<Question> findByBookIdOrderByCreatedAtDesc(Pageable pageable, Long bookId);

    // 제목으로 검색하는 메서드
    Page<Question> findByBookIdAndQuestionContainingOrderByCreatedAtDesc(Long bookId, String title, Pageable pageable);

    // 최신순으로 조회 (내가 푼 문제 제외 전체 조회를 위한 메소드)
    List<Question> findByBookIdOrderByCreatedAtDesc(Long bookId);

}

```
</details>

<details>
<summary> UserBookRepository.java </summary>

``` java
package com.dodream.book.repository;

import com.dodream.book.entity.Question;
import com.dodream.book.entity.UserBook;
import java.util.List;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

@Repository
public interface UserBookRepository extends JpaRepository<UserBook, Long> {

    // 문제 ID로 삭제
    void deleteByQuestionId(Question question);
}

```
</details>

<details>
<summary> QuestionServiceImpl.java </summary>

``` java
package com.dodream.book.service;

import com.dodream.book.domain.AddToMyBooksRequest;
import com.dodream.book.domain.AddToMyBooksResponse;
import com.dodream.book.domain.EvaluationResponse;
import com.dodream.book.domain.QuestionRequest;
import com.dodream.book.domain.QuestionResponse;
import com.dodream.book.domain.QuestionListResponse;
import com.dodream.book.entity.Book;
import com.dodream.book.entity.Question;
import com.dodream.book.entity.UserAnswer;
import com.dodream.book.entity.UserBook;
import com.dodream.book.repository.BookRepository;
import com.dodream.book.repository.QuestionRepository;
import com.dodream.book.repository.UserAnswerRepository;
import com.dodream.book.repository.UserBookRepository;
import com.dodream.common.exception.BaseException;
import com.dodream.common.exception.ErrorCode;
import com.dodream.study.repository.StudyUserAnswerRepository;
import com.dodream.user.entity.User;
import java.util.ArrayList;
import java.util.HashSet;
import java.util.List;
import java.util.Optional;
import java.util.Set;
import java.util.stream.Collectors;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageImpl;
import org.springframework.data.domain.Pageable;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
@RequiredArgsConstructor
public class QuestionServiceImpl implements QuestionService {
    private final QuestionRepository questionRepository;
    private final BookRepository bookRepository;
    private final UserBookRepository userBookRepository;
    private final UserAnswerRepository userAnswerRepository;
    private final StudyUserAnswerRepository studyUserAnswerRepository;

    // 문제 전체 조회
    @Override
    @Transactional(readOnly = true)
    public Page<QuestionListResponse> getQuestions(Pageable pageable, Long bookId, User user) {
        // 최신순으로 문제 조회
        Page<Question> questions = questionRepository.findByBookIdOrderByCreatedAtDesc(pageable, bookId);

        // 사용자가 푼 문제 ID 목록 수집
        Set<Long> answeredQuestionIds = new HashSet<>();

        // 로그인한 사용자가 평가한 문제에 대한 정보를 포함
        List<QuestionListResponse> questionResponses = questions.getContent().stream()
            .map(question -> {
                EvaluationResponse evaluationResponse = null;

                if (user != null) {
                    // 사용자가 푼 문제에 대한 평가 정보를 가져옵니다.
                    Optional<UserAnswer> userAnswer = userAnswerRepository.findByUserAndQuestion(user, question);
                    if (userAnswer.isPresent()) {
                        // 사용자가 해당 문제에 대해 평가한 정보가 있으면 포함
                        evaluationResponse = new EvaluationResponse(
                            userAnswer.get().getEvaluation().getEvaluation(), // 평가 내용
                            userAnswer.get().getUser().getId(), // 평가한 사용자 ID
                            userAnswer.get().getCreatedAt() // 평가한 날짜
                        );
                    }
                }

                // QuestionListResponse 객체 생성하여 반환
                return QuestionListResponse.builder()
                    .id(question.getId())
                    .question(question.getQuestion())
                    .createdAt(question.getCreatedAt())
                    .evaluation(evaluationResponse) // 평가 정보 포함
                    .build();
            })
            .collect(Collectors.toList());

        // Page 객체 반환 (페이징 처리)
        return new PageImpl<>(questionResponses, pageable, questions.getTotalElements());
    }

    // 내가 푼 문제 제외하고 조회
    @Override
    @Transactional(readOnly = true)
    public Page<QuestionListResponse> getQuestionsExceptMy(Pageable pageable, Long bookId, User user) {
        // 1. 사용자가 푼 문제 목록을 가져옵니다.
        List<Long> answeredQuestionIds = userAnswerRepository.findByUserIdOrderByCreatedAtDesc(user.getId()).stream()
            .map(userAnswer -> userAnswer.getQuestion().getId())
            .toList();

        // 2. 문제 조회 (최신순으로 전체 조회 - Pageable 없이)
        List<Question> allQuestions = questionRepository.findByBookIdOrderByCreatedAtDesc(bookId);

        // 3. 내가 푼 문제를 제외한 목록 생성
        List<Question> filteredQuestions = allQuestions.stream()
            .filter(question -> !answeredQuestionIds.contains(question.getId()))
            .collect(Collectors.toList());

        // 4. 페이지 처리 (필터링된 문제에 대해서만 페이징 처리)
        int start = (int) pageable.getOffset();
        int end = Math.min((start + pageable.getPageSize()), filteredQuestions.size());
        List<Question> pagedQuestions = filteredQuestions.subList(start, end);

        // 5. 필터링된 문제에서 해당 페이지에 맞는 문제를 가져옴 (Page 객체 반환을 위해)
        List<QuestionListResponse> questionResponses = pagedQuestions.stream()
            .map(question -> {
                EvaluationResponse evaluationResponse = null;

                // 로그인한 유저의 평가 정보가 있으면 포함
                Optional<UserAnswer> userAnswer = userAnswerRepository.findByUserAndQuestion(user, question);
                if (userAnswer.isPresent()) {
                    evaluationResponse = new EvaluationResponse(
                        userAnswer.get().getEvaluation().getEvaluation(),
                        userAnswer.get().getUser().getId(),
                        userAnswer.get().getCreatedAt()
                    );
                }

                return QuestionListResponse.builder()
                    .id(question.getId())
                    .question(question.getQuestion())
                    .createdAt(question.getCreatedAt())
                    .evaluation(evaluationResponse)
                    .build();
            })
            .collect(Collectors.toList());

        // 필터링된 문제들의 총 개수와 페이징 정보를 이용해서 PageImpl 반환
        return new PageImpl<>(questionResponses, pageable, filteredQuestions.size());
    }

    // 문제 개별 조회
    @Override
    @Transactional(readOnly = true)
    public QuestionResponse getOneQuestion(Long id, Long questionId) {
        // 문제집 확인
        Book book = bookRepository.findById(id)
            .orElseThrow(() -> new BaseException(ErrorCode.BOOK_NOT_FOUND));

        // 문제 확인
        Question question = questionRepository.findById(questionId)
            .orElseThrow(() -> new BaseException(ErrorCode.QUESTION_NOT_FOUND));

        return QuestionResponse
            .builder()
            .id(question.getId())
            .question(question.getQuestion())
            .modelAnswer(question.getModelAnswer())
            .createdAt(question.getCreatedAt())
            .build();
    }

    // 문제 생성하기
    @Override
    @Transactional
    public QuestionResponse addQuestion(Long id, User user, QuestionRequest questionRequest) {
        // 문제집 확인
        Book book = bookRepository.findById(id)
            .orElseThrow(() -> new BaseException(ErrorCode.BOOK_NOT_FOUND));

        // 문제집 소유자 확인
        if (!book.getUser().getId().equals(user.getId())) {
            throw new BaseException(ErrorCode.ACCESS_DENIED);
        }

        // 문제 저장
        Question question = Question.builder()
            .question(questionRequest.getQuestion())
            .modelAnswer(questionRequest.getModelAnswer())
            .book(book)
            .build();
        Question savedQuestion = questionRepository.save(question);

        return QuestionResponse
            .builder()
            .id(savedQuestion.getId())
            .bookId(book.getId())
            .question(savedQuestion.getQuestion())
            .modelAnswer(savedQuestion.getModelAnswer())
            .createdAt(savedQuestion.getCreatedAt())
            .build();
    }

    // 문제 수정
    @Override
    @Transactional
    public QuestionResponse updateQuestion(Long bookId, Long questionId, QuestionRequest updateRequest, User user) {
        // 문제집 확인
        Book book = bookRepository.findById(bookId)
            .orElseThrow(() -> new BaseException(ErrorCode.BOOK_NOT_FOUND));

        // 문제 확인
        Question question = questionRepository.findById(questionId)
            .orElseThrow(() -> new BaseException(ErrorCode.QUESTION_NOT_FOUND));

        // 문제집 소유자 확인
        if (!book.getUser().getId().equals(user.getId())) {
            throw new BaseException(ErrorCode.ACCESS_DENIED);
        }

        // 수정할 내용 적용
        String newQuestion = updateRequest.getQuestion();
        String newModelAnswer = updateRequest.getModelAnswer();

        question.updateQuestion(
            newQuestion != null ? newQuestion : question.getQuestion(),
            newModelAnswer != null ? newModelAnswer : question.getModelAnswer()
        );

        return QuestionResponse.builder()
            .id(question.getId())
            .bookId(book.getId())
            .question(question.getQuestion())
            .modelAnswer(question.getModelAnswer())
            .createdAt(question.getCreatedAt())
            .build();
    }

    // 문제 삭제
    @Override
    @Transactional
    public void deleteQuestion(Long id, Long questionId, User user) {
        // 문제집 확인
        Book book = bookRepository.findById(id)
            .orElseThrow(() -> new BaseException(ErrorCode.BOOK_NOT_FOUND));

        // 문제집 소유자 확인
        if (!book.getUser().getId().equals(user.getId())) {
            throw new BaseException(ErrorCode.ACCESS_DENIED);
        }

        // 문제 확인
        Question question = questionRepository.findById(questionId)
            .orElseThrow(() -> new BaseException(ErrorCode.QUESTION_NOT_FOUND));

        studyUserAnswerRepository.deleteByUserAnswerId(questionId);
        userAnswerRepository.deleteByQuestionId(questionId);
        userBookRepository.deleteByQuestionId(question);
        questionRepository.delete(question);
    }

    // 문제를 내 문제집에 추가
    @Override
    @Transactional
    public AddToMyBooksResponse addQuestionToBooks(Long id, Long questionId,
        AddToMyBooksRequest request, User user) {
        List<Long> targetBooks = request.getBookIds();
        List<Long> addedBooks = new ArrayList<>();

        for (Long bookId : targetBooks) {
            boolean added = addQuestionToBook(bookId, questionId, user);
            if (added) {
                addedBooks.add(bookId);
            }
        }

        return AddToMyBooksResponse.builder()
            .questionId(questionId)
            .addedToBooks(addedBooks)
            .userId(user.getId())
            .build();
    }

    private boolean addQuestionToBook(Long bookId, Long questionId, User user) {
        try {

            // 문제집 확인
            Book book = bookRepository.findById(bookId)
                .orElseThrow(() -> new BaseException(ErrorCode.BOOK_NOT_FOUND));

            // 문제 확인
            Question originalQuestion = questionRepository.findById(questionId)
                .orElseThrow(() -> new BaseException(ErrorCode.QUESTION_NOT_FOUND));

            // 새로운 문제 생성
            Question newQuestion = Question.builder()
                .question(originalQuestion.getQuestion())
                .modelAnswer(originalQuestion.getModelAnswer())
                .book(book) // 새로 생성되는 문제는 해당 문제집에 연결
                .build();

            // 새로운 문제 저장
            Question savedQuestion = questionRepository.save(newQuestion);

            // UserBook 엔티티 생성
            UserBook userBook = UserBook.builder()
                .user(user) // 현재 사용자
                .book(book)
                .questionId(savedQuestion) // 새로 생성된 문제 설정
                .build();

            // UserBook 저장
            userBookRepository.save(userBook);

            return true; // 성공적으로 추가되면 true 반환
        } catch (Exception e) {
            return false; // 실패하면 false 반환
        }
    }

    // 문제 제목으로 검색하기
    @Override
    @Transactional(readOnly = true)
    public Page<QuestionListResponse> searchQuestions(Long bookId, String keyword, Pageable pageable) {
        Page<Question> questions = questionRepository.findByBookIdAndQuestionContainingOrderByCreatedAtDesc(bookId, keyword, pageable);

        return questions.map(question -> QuestionListResponse.builder()
            .id(question.getId())
            .question(question.getQuestion())
            .createdAt(question.getCreatedAt())
            .build());
    }

}

```
</details>

---

### 💻 문제 풀기 + 문제 푼 이후의 동작 code
- 문제 평가
- 문제 풀고 문제 조회(문제 + 모범답안 + 내답안)
- 문제 푼 뒤 내가 참여하는 스터디에 추가

<details>
<summary> UserAnswerController.java </summary>

``` java
package com.dodream.book.controller;

import com.dodream.book.domain.AddToStudiesRequest;
import com.dodream.book.domain.AnswerDetailsResponse;
import com.dodream.book.domain.EvaluationRequest;
import com.dodream.book.domain.UserAnswerRequest;
import com.dodream.book.domain.UserAnswerResponse;
import com.dodream.book.service.UserAnswerService;
import com.dodream.user.entity.User;
import lombok.RequiredArgsConstructor;
import org.springframework.http.ResponseEntity;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PatchMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api/books")
@RequiredArgsConstructor
public class UserAnswerController {
    private final UserAnswerService userAnswerService;

    // 문제 풀기
    // 만약 문제를 다시 푸는 경우 해당 answer와 evaluation이 다시 업데이트 되도록 구현 완료
    @PostMapping("/{id}/questions/{questionId}/answer")
    public ResponseEntity<UserAnswerResponse> solveQuestion(
        @PathVariable("id") Long id,
        @PathVariable("questionId") Long questionId,
        @AuthenticationPrincipal User user,
        @RequestBody UserAnswerRequest userAnswerRequest) {
        UserAnswerResponse response = userAnswerService.solveQuestion(id, questionId, user, userAnswerRequest);
        return ResponseEntity.ok(response);
    }

    // 문제 평가하기
    @PatchMapping("/{id}/questions/{questionId}/answer/{answerId}")
    public ResponseEntity<UserAnswerResponse> evaluateAnswer(
        @PathVariable("id") Long id,
        @PathVariable("questionId") Long questionId,
        @PathVariable("answerId") Long answerId,
        @RequestBody EvaluationRequest evaluationRequest) {

        UserAnswerResponse response = userAnswerService.evaluateAnswer(answerId, evaluationRequest.getEvaluation());
        return ResponseEntity.ok(response);
    }

    // 문제 풀고 문제 조회 (문제+모범답안+내답안)
    @GetMapping("/{id}/questions/{questionId}/answer/{answerId}")
    public ResponseEntity<AnswerDetailsResponse> getAnswerDetails(
        @PathVariable("id") Long bookId,
        @PathVariable("questionId") Long questionId,
        @PathVariable("answerId") Long answerId,
        @AuthenticationPrincipal User user) {

        AnswerDetailsResponse response = userAnswerService.getAnswerDetails(bookId, questionId, answerId, user);
        return ResponseEntity.ok(response);
    }

    // 문제 푼 뒤, 내가 참여하는 스터디에 추가하기
    @PostMapping("/{id}/questions/{questionId}/studies")
    public ResponseEntity<Void> addQuestionToMyStudies(
        @PathVariable("id") Long id,
        @AuthenticationPrincipal User user,
        @PathVariable("questionId") Long questionId,
        @RequestBody AddToStudiesRequest addToStudiesRequest // 선택한 스터디 ID 리스트
    ) {
        userAnswerService.addQuestionToMyStudies(user, questionId, addToStudiesRequest.getStudyIds());
        return ResponseEntity.ok().build();
    }
}
```
</details>

 
<details>
<summary> UserAnswerRepository.java </summary>

``` java
package com.dodream.book.repository;

import com.dodream.book.entity.Question;
import com.dodream.book.entity.UserAnswer;
import com.dodream.book.enumtype.Evaluation;
import com.dodream.study.domain.StudyUserQueAnswerResponse;
import com.dodream.user.entity.User;
import java.util.List;
import java.util.Optional;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;

@Repository
public interface UserAnswerRepository extends JpaRepository<UserAnswer, Long> {
    
    // 사용자가 푼 문제 목록
    Page<UserAnswer> findByUserIdOrderByCreatedAtDesc(Long userId, Pageable pageable);

    // 사용자가 푼 문제 목록
    List<UserAnswer> findByUserIdOrderByCreatedAtDesc(Long userId);

    // 사용자가 푼 평가별 문제 목록
    Page<UserAnswer> findByUserIdAndEvaluationOrderByCreatedAtDesc(Long userId,
        Evaluation evaluation, Pageable pageable);

    // 기존에 사용자가 문제를 풀었었는지 체크
    UserAnswer findByUserIdAndQuestionId(Long id, Long questionId);

    // 사용자가 특정 질문에 대해 제출한 답변 조회
    Optional<UserAnswer> findByUserAndQuestion(User user, Question question);

    // 사용자가 푼 문제의 평가 목록 조회 (질문 ID 목록을 기반으로)
    List<UserAnswer> findByUserIdAndQuestionIdIn(Long userId, List<Long> questionIds);

    // 문제 ID로 삭제
    void deleteByQuestionId(Long questionId);

    // 스터디방에 추가된 문제 조회
    @Query("SELECT new com.dodream.study.domain.StudyUserQueAnswerResponse("
        + "sua.id, q.id, q.question, ua.user.id, q.modelAnswer, ua.user.username, ua.user.profileImage, ua.evaluation, ua.createdAt) " +
        "FROM StudyUserAnswer sua " +
        "JOIN sua.userAnswer ua " +
        "JOIN ua.question q " +
        "LEFT JOIN ua.user u " +
        "WHERE sua.study.id = :studyId ORDER BY sua.createdAt DESC ")
    Page<StudyUserQueAnswerResponse> findStudyUserAnswers(Pageable pageable,
        @Param("studyId") Long studyId);

    // 스터디방에서 내가 푼 문제 조회
    @Query("SELECT new com.dodream.study.domain.StudyUserQueAnswerResponse("
        + "sua.id, q.id, q.question, ua.user.id, q.modelAnswer, ua.user.username, ua.user.profileImage, ua.evaluation, ua.createdAt) " +
        "FROM StudyUserAnswer sua " +
        "JOIN sua.userAnswer ua " +
        "JOIN ua.question q " +
        "LEFT JOIN ua.user u " +
        "WHERE sua.study.id = :studyId AND ua.user = :user ORDER BY sua.createdAt DESC")
    Page<StudyUserQueAnswerResponse> findStudyMyUserAnswers(Pageable pageable,
        @Param("studyId") Long studyId,
        @Param("user") User user);

    // 스터디방에서 내가 풀지 않은 문제 조회
    @Query("SELECT new com.dodream.study.domain.StudyUserQueAnswerResponse("
        + "sua.id, q.id, q.question, ua.user.id, q.modelAnswer, ua.user.username, ua.user.profileImage, ua.evaluation, ua.createdAt) " +
        "FROM StudyUserAnswer sua " +
        "JOIN sua.userAnswer ua " +
        "JOIN ua.question q " +
        "LEFT JOIN ua.user u " +
        "WHERE sua.study.id = :studyId AND ua.user != :user ORDER BY sua.createdAt DESC")
    Page<StudyUserQueAnswerResponse> findStudyOtherUserAnswers(Pageable pageable,
        @Param("studyId") Long studyId,
        @Param("user") User user);

    @Query("SELECT new com.dodream.study.domain.StudyUserQueAnswerResponse("
        + "sua.id, q.id, q.question, ua.user.id, q.modelAnswer, ua.user.username, "
        + "ua.user.profileImage, ua.evaluation, ua.createdAt) " +
        "FROM StudyUserAnswer sua " +
        "JOIN sua.userAnswer ua " +
        "JOIN ua.question q " +
        "WHERE sua.study.id = :studyId " +
         "AND (q.question LIKE %:keyword% OR q.modelAnswer LIKE %:keyword%) ORDER BY sua.createdAt DESC")
    Page<StudyUserQueAnswerResponse> searchStudyUserAnswers(Pageable pageable,
        @Param("studyId") Long studyId,
        @Param("keyword") String keyword);

}
```
</details>

<details>
<summary> UserAnswerServiceImpl.java </summary>

``` java
package com.dodream.book.service;

import com.dodream.book.domain.AnswerDetailsResponse;
import com.dodream.book.domain.UserAnswerRequest;
import com.dodream.book.domain.UserAnswerResponse;
import com.dodream.book.entity.Question;
import com.dodream.book.entity.UserAnswer;
import com.dodream.book.enumtype.Evaluation;
import com.dodream.book.repository.QuestionRepository;
import com.dodream.book.repository.UserAnswerRepository;
import com.dodream.common.exception.BaseException;
import com.dodream.common.exception.ErrorCode;
import com.dodream.study.entity.Study;
import com.dodream.study.entity.StudyUserAnswer;
import com.dodream.study.repository.StudyRepository;
import com.dodream.study.repository.StudyUserAnswerRepository;
import com.dodream.user.entity.User;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
@RequiredArgsConstructor
public class UserAnswerServiceImpl implements UserAnswerService{
    private final UserAnswerRepository userAnswerRepository;
    private final QuestionRepository questionRepository;
    private final StudyRepository studyRepository;
    private final StudyUserAnswerRepository studyUserAnswerRepository;

    // 문제 풀기
    @Override
    @Transactional
    public UserAnswerResponse solveQuestion(Long bookId, Long questionId, User user, UserAnswerRequest userAnswerRequest) {
        // 문제 확인
        Question question = questionRepository.findById(questionId)
            .orElseThrow(() -> new BaseException(ErrorCode.QUESTION_NOT_FOUND));

        // 기존 답안 확인
        UserAnswer existingAnswer = userAnswerRepository.findByUserIdAndQuestionId(user.getId(), questionId);

        if (existingAnswer != null) {
            // 기존 답안이 있을 경우 업데이트
            existingAnswer.updateAnswer(userAnswerRequest.getAnswer(), Evaluation.EVALUATION_BEFORE);
        } else {
            // 사용자 답안 저장
            UserAnswer userAnswer = UserAnswer.builder()
                .user(user)
                .question(question)
                .answer(userAnswerRequest.getAnswer())
                .evaluation(Evaluation.EVALUATION_BEFORE)  // 기본값 설정
                .build();

            existingAnswer = userAnswerRepository.save(userAnswer);
        }

        // UserAnswerResponse 반환
        return UserAnswerResponse.builder()
            .id(existingAnswer.getId())
            .userId(existingAnswer.getUser().getId() != null ? existingAnswer.getUser().getId() : user.getId())
            .questionId(existingAnswer.getQuestion().getId())
            .answer(existingAnswer.getAnswer())
            .evaluation(String.valueOf(existingAnswer.getEvaluation()))
            .build();
    }

    // 문제 평가하기
    @Override
    @Transactional
    public UserAnswerResponse evaluateAnswer(Long answerId, String evaluationRequest) {
        // 답안 확인
        UserAnswer userAnswer = userAnswerRepository.findById(answerId)
            .orElseThrow(() -> new BaseException(ErrorCode.QUESTION_NOT_FOUND));

        // 문자열을 Enum으로 변환
        Evaluation evaluation;
        try {
            evaluation = Evaluation.valueOf(evaluationRequest);
        } catch (IllegalArgumentException e) {
            throw new BaseException(ErrorCode.INVALID_EVALUATION);
        }

        // 평가하기 전인지 확인
        if (evaluation == Evaluation.EVALUATION_BEFORE) {
            throw new BaseException(ErrorCode.INVALID_EVALUATION);
        }

        // 평가 업데이트
        userAnswer.updateEvaluation(evaluation);

        return UserAnswerResponse.builder()
            .id(userAnswer.getId())
            .userId(userAnswer.getUser().getId())
            .questionId(userAnswer.getQuestion().getId())
            .answer(userAnswer.getAnswer())
            .evaluation(userAnswer.getEvaluation().getEvaluation())
            .build();
    }

    // 문제 제출 이후 답변 페이지 (질문+모범답안+내답안)
    @Override
    @Transactional(readOnly = true)
    public AnswerDetailsResponse getAnswerDetails(Long bookId, Long questionId, Long answerId, User user) {
        // 문제 확인
        Question question = questionRepository.findById(questionId)
            .orElseThrow(() -> new BaseException(ErrorCode.QUESTION_NOT_FOUND));

        // 사용자 답안 확인
        UserAnswer userAnswer = userAnswerRepository.findById(answerId)
            .orElseThrow(() -> new BaseException(ErrorCode.ANSWER_NOT_FOUND));

        // 사용자가 작성한 답안인지 확인
        if (!userAnswer.getUser().getId().equals(user.getId())) {
            throw new BaseException(ErrorCode.ACCESS_DENIED);
        }

        // 모범답안
        String modelAnswer = question.getModelAnswer();

        // AnswerDetailsResponse 생성
        return AnswerDetailsResponse.builder()
            .question(question.getQuestion()) // 질문 내용
            .modelAnswer(modelAnswer) // 모범답안
            .userAnswer(userAnswer.getAnswer()) // 사용자가 작성한 답안
            .build();
    }

    // 문제 제출 이후 내가 참여하는 스터디에 추가하기
    @Override
    @Transactional
    public void addQuestionToMyStudies(User user, Long questionId, List<Long> studyIds) {
        // 문제 확인
        Question question = questionRepository.findById(questionId)
            .orElseThrow(() -> new BaseException(ErrorCode.QUESTION_NOT_FOUND));

        // 사용자 답변을 가져옴
        UserAnswer userAnswer = userAnswerRepository.findByUserAndQuestion(user, question)
            .orElseThrow(() -> new BaseException(ErrorCode.USER_ANSWER_NOT_FOUND));

        List<StudyUserAnswer> studyUserAnswers = new ArrayList<>();

        for (Long studyId : studyIds) {
            Study study = studyRepository.findById(studyId)
                .orElseThrow(() -> new BaseException(ErrorCode.STUDY_NOT_FOUND));

            // StudyUserAnswer 객체 생성
            StudyUserAnswer studyUserAnswer = StudyUserAnswer.builder()
                .userAnswer(userAnswer) // UserAnswer 객체 설정
                .study(study)
                .createdAt(LocalDateTime.now())
                .build();

            studyUserAnswers.add(studyUserAnswer);
        }

        // 모든 StudyUserAnswer 저장
        studyUserAnswerRepository.saveAll(studyUserAnswers);
    }

}
```
</details>

<br/>

## 📌 Study

### ✔️ 스터디 관련 기능
- 스터디 CRUD
- 스터디 메인화면 조회
- 스터디 멤버 조회
- 스터디 가입 신청
- 스터디 멤버 권한 수정
- 스터디 멤버 삭제
- 스터디 방장 변경
- 스터디 문제 댓글 CRUD
- 스터디 문제 댓글 좋아요/취소
- 스터디 공지사항 CRUD
- 스터디 공지사항 댓글 CRUD
- 스터디 공지사항 댓글 좋아요
- 스터디방 문제 조회 (스터디방: 스터디 클릭 후 보여지는 화면)
- 스터디 안에 있는 문제 개별 조회(질문, 모범 답안, 본인 답안)


### 💻 스터디 CRUD code
- 스터디 CRUD
- 스터디 참여 여부 확인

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
    @Cacheable(value = "myStudyList", key = "#user.id", unless = "#result.isEmpty()")
    public Page<StudyResponse> getMyStudyList(Pageable pageable, User user) {
        Page<StudyResponse> myStudyList = studyMemberRepository.findByUserAndRoleIn(pageable, user,
            List.of(RoleEnum.ROLE_MEMBER, RoleEnum.ROLE_LEADER));

        List<StudyResponse> studyResponse = myStudyList.stream()
            .map(study -> StudyResponse.builder()
                .id(study.getId())
                .userId(study.getUserId())
                .title(study.getTitle())
                .category(study.getCategory())
                .username(study.getUsername())
                .userCount(study.getUserCount())
                .profileImage(study.getProfileImage())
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

---

### 💻 스터디 멤버 code
- 스터디 멤버 조회
- 스터디 가입 신청
- 스터디 멤버 권한 수정
  - 가입 승인 대기[ROLE_WAITING] -> 가입 승인 완료[ROLE_MEMBER]
  - 스터디 방장 변경(ROLE_MEMBER -> ROLE_LEADER)
- 스터디 멤버 삭제
- 실시간 알림
  - 내가 만든 스터디 가입 신청 시 알림 전송
  - 스터디 가입 신청 후 거절되면 알림 전송
  - 스터디 가입을 하면 가입 신청한 사용자에게 알림 전송
  - 스터디 방장이 변경되면 방장이 된 사용자에게 알림 전송
  - 스터디 멤버가 탈퇴하면 스터디 방장에게 알림 전송

<details>
<summary> StudyMemberController.java </summary>

``` java
package com.dodream.study.controller;

import com.dodream.study.domain.StudyMemberRequest;
import com.dodream.study.domain.StudyMemberResponse;
import com.dodream.study.domain.StudyMemberUpdateRequest;
import com.dodream.study.domain.StudyMemberUpdateResponse;
import com.dodream.study.service.StudyMemberService;
import com.dodream.user.entity.User;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.domain.Sort;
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
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequiredArgsConstructor
@RequestMapping("/api/study/{id}/members")
public class StudyMemberController {

    private final StudyMemberService studyMemberService;

    // 스터디 멤버 조회 (ROLE_MEMBER 만 조회)
    @GetMapping("")
    public ResponseEntity<Page<StudyMemberResponse>> getStudyMembers(
        @PageableDefault(page = 0, size = 5, sort = "joinDate",
            direction = Sort.Direction.DESC) Pageable pageable,
        @AuthenticationPrincipal User user, @PathVariable("id") Long studyId) {
        Page<StudyMemberResponse> memberResponse = studyMemberService.getStudyMembers(studyId, user, pageable);
        return ResponseEntity.ok(memberResponse);
    }

    // 스터디 멤버 조회 (가입 신청 - ROLE_WAITING 만 조회)
    @GetMapping("/application")
    public ResponseEntity<Page<StudyMemberResponse>> getStudyApplyMembers(
        @PageableDefault(page = 0, size = 5, sort = "joinDate",
            direction = Sort.Direction.DESC) Pageable pageable,
        @AuthenticationPrincipal User user, @PathVariable("id") Long studyId) {
        Page<StudyMemberResponse> memberResponse = studyMemberService.getStudyApplyMembers(studyId, user, pageable);
        return ResponseEntity.ok(memberResponse);
    }

    // 스터디 가입 신청 - 승인 대기 상태
    @PostMapping("")
    public ResponseEntity<StudyMemberResponse> createStudyMember(
        @AuthenticationPrincipal User user, @RequestBody StudyMemberRequest studyMemberRequest) {
        StudyMemberResponse studyMemberResponse =
            studyMemberService.addStudyMember(user, studyMemberRequest);
        return ResponseEntity.ok(studyMemberResponse);
    }


    // 스터디 멤버 권한 수정 - ROLE_WAITING 상태 => ROLE_MEMBER 로 업데이트
    @PatchMapping("/{memberId}")
    public ResponseEntity<StudyMemberUpdateResponse> updateStudyMember(
        @AuthenticationPrincipal User user,
        @PathVariable("memberId") Long memberId,
        @RequestBody StudyMemberUpdateRequest studyMemberUpdateRequest) {
        StudyMemberUpdateResponse studyMemberUpdateResponse =
            studyMemberService.updateStudyMember(user, memberId, studyMemberUpdateRequest);
        return ResponseEntity.ok(studyMemberUpdateResponse);
    }

    // 스터디 멤버 삭제 (회원 탈퇴, 가입 신청 인원 삭제 - 알림 전송 시 메세지 구분)
    @DeleteMapping("/{memberId}")
    public ResponseEntity<StudyMemberResponse> deleteStudyMember(@AuthenticationPrincipal User user,
        @PathVariable("memberId") Long memberId) {
        studyMemberService.deleteStudyMember(user, memberId);
        return ResponseEntity.noContent().build();
    }

    // 스터디 방장 변경 (기존 사용자 권한의 ROLE_LEADER를 ROLE_MEMBER 로 변경)
    // 변경된 방장의 권한을 ROLE_MEMBER에서 ROLE_LEADER로 변경
    @PatchMapping("/leader/{newLeaderId}")
    public ResponseEntity<StudyMemberUpdateResponse> updateMemberLeader(
        @AuthenticationPrincipal User user,
        @PathVariable("newLeaderId") Long newLeaderId) {
        StudyMemberUpdateResponse studyMemberUpdateResponse =
            studyMemberService.transferLeader(user, newLeaderId);
        return ResponseEntity.ok(studyMemberUpdateResponse);
    }

}

```
</details>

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
    Page<StudyMember> findByStudyMemberId(Long studyId, RoleEnum role, Pageable pageable);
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

<details>
<summary> StudyMemberServiceImpl.java </summary>

``` java
package com.dodream.study.service;

import com.dodream.common.exception.BaseException;
import com.dodream.common.exception.ErrorCode;
import com.dodream.notifications.enumtype.NotifyType;
import com.dodream.notifications.service.NotificationService;
import com.dodream.study.domain.StudyMemberRequest;
import com.dodream.study.domain.StudyMemberResponse;
import com.dodream.study.domain.StudyMemberUpdateRequest;
import com.dodream.study.domain.StudyMemberUpdateResponse;
import com.dodream.study.entity.Study;
import com.dodream.study.entity.StudyMember;
import com.dodream.study.enumtype.RoleEnum;
import com.dodream.study.repository.StudyMemberRepository;
import com.dodream.study.repository.StudyRepository;
import com.dodream.user.entity.User;
import java.time.LocalDateTime;
import java.util.List;
import java.util.Objects;
import java.util.Optional;
import lombok.RequiredArgsConstructor;
import org.springframework.cache.annotation.Cacheable;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageImpl;
import org.springframework.data.domain.Pageable;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
@RequiredArgsConstructor
public class StudyMemberServiceImpl implements StudyMemberService {

    private final StudyMemberRepository studyMemberRepository;
    private final StudyRepository studyRepository;
    private final NotificationService notificationService;

    // 스터디 회원 조회 (ROLE_LEADER 만 가능 - ROLE_MEMBER 만 조회되어야 함)
    @Override
    @Transactional(readOnly = true)
    public Page<StudyMemberResponse> getStudyMembers(Long studyId, User user, Pageable pageable) {
        checkUserRole(studyId, user);
        Page<StudyMember> studyMembers =
            studyMemberRepository.findByStudyMemberId(studyId, RoleEnum.ROLE_MEMBER, pageable);

        List<StudyMemberResponse> memberResponses = getStudyMemberResponses(studyMembers);

        return new PageImpl<>(memberResponses, pageable, studyMembers.getTotalElements());
    }

    private static List<StudyMemberResponse> getStudyMemberResponses(
        Page<StudyMember> studyMembers) {
        return studyMembers.stream()
            .map(studyMember -> StudyMemberResponse.builder()
                .id(studyMember.getId())
                .username(studyMember.getUser().getUsername())
                .joinDate(studyMember.getJoinDate())
                .profileImage(studyMember.getUser().getProfileImage())
                .userId(studyMember.getUser().getId())
                .build())
            .toList();
    }

    @Override
    @Transactional(readOnly = true)
    public Page<StudyMemberResponse> getStudyApplyMembers(Long studyId, User user,
        Pageable pageable) {
        checkUserRole(studyId, user);
        Page<StudyMember> studyMembers =
            studyMemberRepository.findByStudyMemberId(studyId, RoleEnum.ROLE_WAITING, pageable);

        List<StudyMemberResponse> memberResponses = getStudyMemberResponses(studyMembers);

        return new PageImpl<>(memberResponses, pageable, studyMembers.getTotalElements());
    }

    @Override
    @Transactional
    public StudyMemberResponse addStudyMember(User user, StudyMemberRequest studyMemberRequest) {
        Optional<Study> studyOptional = studyRepository.findById(studyMemberRequest.getStudyId());
        if (studyOptional.isEmpty()) {
            throw new BaseException(ErrorCode.STUDY_NOT_FOUND);
        }

        Study study = studyOptional.get();

        Optional<StudyMember> existingMemberOptional = studyMemberRepository.findByUserIdAndStudyId(user.getId(), study.getId());
        if (existingMemberOptional.isPresent()) {   // 이미 신청한 경우와 스터디 멤버인 경우 구분
            RoleEnum role = existingMemberOptional.get().getRole();
            if (role == RoleEnum.ROLE_WAITING) {
                throw new BaseException(ErrorCode.ALREADY_APPLIED_TO_STUDY);
            } else if (role == RoleEnum.ROLE_MEMBER || role == RoleEnum.ROLE_LEADER) {
                throw new BaseException(ErrorCode.ALREADY_STUDY_MEMBER);
            }
        }

        StudyMember studyMember = studyMemberRequest.toEntity(user, study);
        StudyMember savedStudyMember = studyMemberRepository.save(studyMember);

        // 가입 신청 알림
        notifyStudyLeaderOfJoinRequest(study, user);

        return StudyMemberResponse.builder()
            .id(savedStudyMember.getId())
            .username(user.getUsername())
            .joinDate(savedStudyMember.getJoinDate())
            .build();
    }

    @Override
    @Transactional
    public StudyMemberUpdateResponse updateStudyMember(User user, Long memberId,
        StudyMemberUpdateRequest studyMemberUpdateRequest) {
        StudyMember studyMember = getStudyMember(memberId);
        checkUserRole(studyMember.getStudy().getId(), user);

        // 현재 role이 ROLE_WAITING인지 확인 + update할 role이 ROLE_MEMBER인지 확인
        boolean isRoleUpdatedToMember = studyMember.getRole() == RoleEnum.ROLE_WAITING
            && studyMemberUpdateRequest.getRole() == RoleEnum.ROLE_MEMBER;

        studyMember.updateStudyMember(studyMemberUpdateRequest.getRole());

        // 가입 승인 알림
        if (isRoleUpdatedToMember) {
            notifyRoleChange(studyMember);
        }

        return StudyMemberUpdateResponse.builder()
            .id(studyMember.getId())
            .roleEnum(studyMember.getRole())
            .joinDate(LocalDateTime.now())
            .build();
    }

    private void notifyRoleChange(StudyMember studyMember) {
        String content = studyMember.getUser().getUsername() + "님의 " +
            studyMember.getStudy().getTitle() + " 의 가입 신청이 완료되었습니다.";
        String url = "/api/study/" + studyMember.getStudy().getId() + "/members/" + studyMember.getId();
        notificationService.notifyDoDreamClient(
            studyMember.getUser(),
            NotifyType.STUDY_APPROVAL,
            content,
            url,
            studyMember.getUser().getUsername()
        );
    }

    // 스터디 방장이 가입 신청 승인
    private void notifyStudyLeaderOfJoinRequest(Study study, User applicant) {
        StudyMember leader = studyMemberRepository.findLeaderByStudyId(study.getId())
            .orElseThrow(() -> new BaseException(ErrorCode.LEADER_NOT_FOUND));

        // 알림 내용 전송
        String content = applicant.getUsername() + "님이 " + study.getTitle() +
            " 에 가입 신청을 하였습니다.";
        String url = "/api/study/" + study.getId() + "/members";

        // 스터디 방장에게 알림 전송
        notificationService.notifyDoDreamClient(leader.getUser(),
            NotifyType.STUDY_APPLY, content, url, leader.getUser().getUsername());
    }

    // ROLE이 ROLE_WATING 또는 ROLE_MEMBER인 경우만 삭제 (ROLE_LEADER 삭제 X)
    @Override
    @Transactional
    public void deleteStudyMember(User user, Long memberId) {
        StudyMember studyMember = getStudyMember(memberId);
        checkUserRole(studyMember.getStudy().getId(), user);

        // ROLE이 ROLE_WAITING or ROLE_MEMBER 일 때 알림 전송
        if (studyMember.getRole().equals(RoleEnum.ROLE_WAITING)) {
            String content
                = studyMember.getUser().getUsername() + "님의 "
                + studyMember.getStudy().getTitle() + " 가입 신청이 거절되었습니다.";
            String url = "/api/study/" + studyMember.getStudy().getId() + "/members/" + studyMember.getId();
            notificationService.notifyDoDreamClient(
                studyMember.getUser(),
                NotifyType.STUDY_REFUSAL,
                content,
                url,
                user.getUsername()
            );
        } else if (studyMember.getRole().equals(RoleEnum.ROLE_MEMBER)) {
            String content
                = studyMember.getUser().getUsername() + "님이 "
                + studyMember.getStudy().getTitle() + " 에서 탈퇴했습니다.";
            String url = "/api/study/" + studyMember.getStudy().getId() + "/members/" + studyMember.getId();
            notificationService.notifyDoDreamClient(
                studyMember.getUser(),
                NotifyType.STUDY_MEMBER_WITHDRAW,
                content,
                url,
                user.getUsername()
            );
        }

        studyMemberRepository.delete(studyMember);
    }

    @Override
    @Transactional
    public StudyMemberUpdateResponse transferLeader(User user, Long newLeaderId) {
        StudyMember studyMember = getStudyMember(newLeaderId);        // newLeader도 같은 스터디 멤버이므로
        Optional<StudyMember> optionalCurrentLeader = studyMemberRepository.findLeaderByStudyId(studyMember.getStudy().getId());
        StudyMember currentLeader = optionalCurrentLeader.get();

        if (!Objects.equals(currentLeader.getUser().getId(), user.getId())) {
            // 리더 권한 여부 확인
            throw new BaseException(ErrorCode.ACCESS_DENIED);
        } else {
            StudyMember newLeader = getStudyMember(newLeaderId);
            if (!newLeader.getRole().equals(RoleEnum.ROLE_MEMBER)) {
                throw new BaseException(ErrorCode.INVALID_NEW_LEADER);
            }

            // 기존 리더는 멤버로, 특정 멤버는 리더로 권한 변경
            currentLeader.updateStudyMember(RoleEnum.ROLE_MEMBER);
            newLeader.updateStudyMember(RoleEnum.ROLE_LEADER);

            Study study = currentLeader.getStudy();
            study.setUser(newLeader.getUser());

            // 기존 study의 user_id를 newLeaderId로 변경 (기존 방장 id -> 새로운 방장 id)
            studyRepository.save(study);

            // 알림 전송
            notifyNewLeader(newLeader);

            return StudyMemberUpdateResponse.builder()
                .id(newLeader.getId())
                .roleEnum(newLeader.getRole())
                .joinDate(LocalDateTime.now())
                .build();
        }
    }

    // 새로운 방장 변경
    private void notifyNewLeader(StudyMember newLeader) {
        String content = newLeader.getUser().getUsername() + " 님이 "
            + newLeader.getStudy().getTitle() +
            " 의 방장이 되었습니다. " ;
        String url = "/api/study/leader/currentLeaderId/" + newLeader.getStudy().getId();
        notificationService.notifyDoDreamClient(
            newLeader.getUser(),
            NotifyType.LEADER_CHANGE,
            content,
            url,
            newLeader.getUser().getUsername()
        );
    }

    private void checkUserRole(Long studyId, User user) {
        Optional<RoleEnum> role =
            studyMemberRepository.findRoleByStudyIdAndUserId(studyId, user.getId());

        // 권한이 ROLE_LEADER 일 때 수정, 삭제 가능!
        if (role.isEmpty() || role.get() != RoleEnum.ROLE_LEADER) {
            throw new BaseException(ErrorCode.ACCESS_DENIED);
        }
    }

    private StudyMember getStudyMember(Long id) {
        return studyMemberRepository.findById(id)
            .orElseThrow(() -> new BaseException(ErrorCode.STUDY_MEMBER_NOT_FOUND));
    }

}

```
</details>

---
### 💻 스터디 공지사항 code
- 스터디 공지사항 CRUD

<details>
<summary> NoticeController.java </summary>

``` java
package com.dodream.study.controller;

import com.dodream.study.domain.NoticeRequest;
import com.dodream.study.domain.NoticeResponse;
import com.dodream.study.domain.UpdateNoticeRequest;
import com.dodream.study.domain.UpdateNoticeResponse;
import com.dodream.study.service.NoticeService;
import com.dodream.user.entity.User;
import lombok.RequiredArgsConstructor;
import org.springframework.http.ResponseEntity;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.web.bind.annotation.DeleteMapping;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.PutMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequiredArgsConstructor
@RequestMapping("/api/study")
public class NoticeController {

    private final NoticeService noticeService;

    // 공지사항 추가
    @PostMapping("/{id}/notice")
    public ResponseEntity<NoticeResponse> createNotice(
        @PathVariable("id") Long id,
        @RequestBody NoticeRequest noticeRequest,
        @AuthenticationPrincipal User user) {
        NoticeResponse noticeResponse = noticeService.createNotice(id, noticeRequest, user);
        return ResponseEntity.ok(noticeResponse);
    }

    // 공지사항 수정
    @PutMapping("/{id}/notice/{noticeId}")
    public ResponseEntity<UpdateNoticeResponse> updateNotice(
        @PathVariable("noticeId") Long noticeId, @AuthenticationPrincipal User user,
        @RequestBody UpdateNoticeRequest updateNoticeRequest) {
        UpdateNoticeResponse updateNoticeResponse
            = noticeService.updateNotice(noticeId, updateNoticeRequest, user);
        return ResponseEntity.ok(updateNoticeResponse);
    }

    // 공지사항 삭제
    @DeleteMapping("/{id}/notice/{noticeId}")
    public ResponseEntity<UpdateNoticeResponse> deleteNotice(
        @PathVariable("id") Long studyId, @PathVariable("noticeId") Long noticeId, @AuthenticationPrincipal User user) {
        UpdateNoticeResponse updateNoticeResponse = noticeService.deleteNotice(studyId, noticeId, user);
        return ResponseEntity.ok(updateNoticeResponse);
    }

    // 공지사항 조회
    @GetMapping("/{id}/notice")
    public ResponseEntity<NoticeResponse> getNoticeByStudyIdAndNoticeId(
        @PathVariable("id") Long studyId, @AuthenticationPrincipal User user) {
        NoticeResponse noticeResponse = noticeService.getNoticeByStudyId(studyId, user);
        return ResponseEntity.ok(noticeResponse);
    }

}


```
</details>

<details>
<summary> NoticeRepository.java </summary>

``` java
package com.dodream.study.repository;

import com.dodream.study.entity.Notice;
import java.util.Optional;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.security.core.parameters.P;
import org.springframework.stereotype.Repository;

@Repository
public interface NoticeRepository extends JpaRepository<Notice, Long> {
    @Query("SELECT n FROM Notice n WHERE n.study.id = :studyId AND n.id = :noticeId AND n.isDeleted = false")
    Optional<Notice> findByStudyIdAndNoticeId(@Param("studyId") Long studyId, @Param("noticeId") Long noticeId);

    @Query("SELECT n FROM Notice n WHERE n.study.id = :studyId AND n.isDeleted = true AND n.content = ''")
    Optional<Notice> findDeletedEmptyContentNoticeByStudyId(@Param("studyId") Long studyId);

    Optional<Notice> findByStudyId(Long studyId);

}
```
</details>

<details>
<summary> NoticeServiceImpl.java </summary>

``` java
package com.dodream.study.service;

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
import lombok.RequiredArgsConstructor;
import org.springframework.cache.annotation.Cacheable;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.web.bind.annotation.RequestParam;

@Service
@RequiredArgsConstructor
public class NoticeServiceImpl implements NoticeService {

    private final NoticeRepository noticeRepository;
    private final StudyRepository studyRepository;
    private final StudyMemberRepository studyMemberRepository;

    @Override
    @Transactional
    public NoticeResponse createNotice(Long studyId, NoticeRequest noticeRequest, User user) {
        Study study = studyRepository.findById(studyId)
            .orElseThrow(() -> new BaseException(ErrorCode.STUDY_NOT_FOUND));

        Optional<Notice> existingNotice =
            noticeRepository.findDeletedEmptyContentNoticeByStudyId(studyId);

        // 공지사항이 이미 존재한다면 (soft delete)
        if (existingNotice.isPresent()) {
            return updateExistingNotice(existingNotice.get(), noticeRequest);
        }

        checkUserRole(studyId, user);

        Notice notice = noticeRequest.toEntity(study);
        Notice savedNotice = noticeRepository.save(notice);

        return buildNoticeResponse(savedNotice, study.getId());
    }

    private NoticeResponse updateExistingNotice(Notice noticeToUpdate, NoticeRequest noticeRequest) {
        noticeToUpdate.setDeleted(false);
        noticeToUpdate.updateNotice(noticeRequest.getContent());

        return buildNoticeResponse(noticeToUpdate, noticeToUpdate.getStudy().getId());
    }

    private NoticeResponse buildNoticeResponse(Notice notice, Long studyId) {
        return NoticeResponse.builder()
            .id(notice.getId())
            .content(notice.getContent())
            .createdAt(notice.getCreatedAt())
            .updatedAt(notice.getUpdatedAt())
            .studyId(studyId)
            .build();
    }

    @Override
    @Transactional
    public UpdateNoticeResponse updateNotice(Long noticeId, UpdateNoticeRequest updateNoticeRequest, User user) {
        Notice notice = noticeRepository.findById(noticeId)
            .orElseThrow(() -> new BaseException(ErrorCode.NOTICE_NOT_FOUND));

        checkUserRole(notice.getStudy().getId(), user);
        notice.updateNotice(updateNoticeRequest.getContent());

        return buildUpdateNoticeResponse(notice);
    }

    private UpdateNoticeResponse buildUpdateNoticeResponse(Notice notice) {
        return UpdateNoticeResponse.builder()
            .id(notice.getId())
            .content(notice.getContent())
            .createdAt(notice.getCreatedAt())
            .updatedAt(notice.getUpdatedAt())
            .build();
    }

    @Override
    @Transactional
    public UpdateNoticeResponse deleteNotice(Long studyId, Long noticeId, User user) {
        Notice notice = noticeRepository.findById(noticeId)
            .orElseThrow(() -> new BaseException(ErrorCode.NOTICE_NOT_FOUND));

        checkUserRole(studyId, user);

        notice.updateNotice("");
        notice.setDeleted(true);

        return UpdateNoticeResponse.builder()
            .id(notice.getId())
            .content(notice.getContent())
            .updatedAt(notice.getUpdatedAt())
            .isDeleted(notice.isDeleted())
            .build();
    }

    @Override
    @Transactional(readOnly = true)
    public NoticeResponse getNoticeByStudyId(Long studyId, User user) {
        Notice notice = noticeRepository.findByStudyId(studyId)
            .orElseThrow(() -> new BaseException(ErrorCode.NOTICE_NOT_FOUND));

        return NoticeResponse.builder()
            .id(notice.getId())
            .content(notice.getContent())
            .createdAt(notice.getCreatedAt())
            .updatedAt(notice.getUpdatedAt())
            .studyId(notice.getStudy().getId())
            .build();
    }

    private void checkUserRole(Long studyId, User user) {
        Optional<RoleEnum> role = studyMemberRepository.findRoleByStudyIdAndUserId(studyId, user.getId());

        // 권한이 ROLE_LEADER 일 때 수정, 삭제 가능!
        if (role.isEmpty() || role.get() != RoleEnum.ROLE_LEADER) {
            throw new BaseException(ErrorCode.ACCESS_DENIED);
        }
    }

}
```
</details>

---

### 💻 스터디 공지사항 댓글 code
- 스터디 공지사항 댓글 CRUD

<details>
<summary> NoticeCommentController.java </summary>

``` java
package com.dodream.study.controller;

import com.dodream.study.domain.NoticeCommentRequest;
import com.dodream.study.domain.NoticeCommentResponse;
import com.dodream.study.domain.NoticeCommentUpdateRequest;
import com.dodream.study.domain.NoticeCommentUpdateResponse;
import com.dodream.study.service.NoticeCommentService;
import com.dodream.user.entity.User;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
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
@RequestMapping("/api/notice")
@RequiredArgsConstructor
public class NoticeCommentController {

    private final NoticeCommentService noticeCommentService;

    // 공지사항 댓글 조회 (최신순 / 좋아요 순으로 정렬)
    @GetMapping("/{id}/comments")
    public ResponseEntity<Page<NoticeCommentResponse>> getAllNoticeComments(
        @PageableDefault(page = 0, size = 5, sort = "createdAt",
        direction = Direction.DESC) Pageable pageable,
        @AuthenticationPrincipal User user,
        @PathVariable("id") Long id,
        @RequestParam(value = "sortByLikes", required = false) boolean isSortByLikes) {
        Page<NoticeCommentResponse> noticeCommentList
            = noticeCommentService.getNoticeCommentList(pageable, id, user, isSortByLikes);
        return ResponseEntity.ok(noticeCommentList);
    }


    // 공지사항 댓글 생성
    @PostMapping("/{id}/comments")
    public ResponseEntity<NoticeCommentResponse> createNoticeComment(@PathVariable("id") Long id,
        @AuthenticationPrincipal User user, @RequestBody NoticeCommentRequest noticeCommentRequest) {
        NoticeCommentResponse noticeComment =
            noticeCommentService.addNoticeComment(id, user, noticeCommentRequest);
        return ResponseEntity.ok(noticeComment);
    }

    // 공지사항 댓글 삭제
    @DeleteMapping("/{id}/comments/{commentId}")
    public ResponseEntity<NoticeCommentResponse> deleteNoticeComment(
        @PathVariable("commentId") Long commentId,
        @AuthenticationPrincipal User user) {
        noticeCommentService.deleteNoticeComment(commentId, user);
        return ResponseEntity.noContent().build();
    }

    // 공지사항 댓글 수정
    @PatchMapping("/{id}/comments/{commentId}")
    public ResponseEntity<NoticeCommentUpdateResponse> updateNoticeComment(
        @PathVariable("commentId") Long commentId,
        @RequestBody NoticeCommentUpdateRequest noticeCommentUpdateRequest,
        @AuthenticationPrincipal User user) {
        NoticeCommentUpdateResponse updatedNoticeComment =
            noticeCommentService.updateNoticeComment(commentId, user, noticeCommentUpdateRequest);
        return ResponseEntity.ok(updatedNoticeComment);
    }

}
```
</details>

<details>
<summary> NoticeCommentRepository.java </summary>

``` java
package com.dodream.study.repository;

import com.dodream.study.entity.NoticeComment;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;

@Repository
public interface NoticeCommentRepository extends JpaRepository<NoticeComment, Long> {
    @Query("SELECT nc FROM NoticeComment nc " +
        "LEFT JOIN NoticeCommentLike ncl ON nc.id = ncl.noticeCommentId.id AND ncl.isDeleted = false " +
        "WHERE nc.notice.id = :noticeId " +
        "GROUP BY nc " +
        "ORDER BY COUNT(ncl.id) DESC") // 좋아요 수를 내림차순으로 정렬
    Page<NoticeComment> findByNoticeIdOrderByLikeCountDesc(Pageable pageable, @Param("noticeId") Long noticeId);

    Page<NoticeComment> findByNoticeIdOrderByCreatedAtDesc(Pageable pageable, Long id);
}
```
</details>

<details>
<summary> NoticeCommentServiceImpl.java </summary>

``` java
package com.dodream.study.service;

import com.dodream.common.exception.BaseException;
import com.dodream.common.exception.ErrorCode;
import com.dodream.study.domain.NoticeCommentRequest;
import com.dodream.study.domain.NoticeCommentResponse;
import com.dodream.study.domain.NoticeCommentUpdateRequest;
import com.dodream.study.domain.NoticeCommentUpdateResponse;
import com.dodream.study.entity.Notice;
import com.dodream.study.entity.NoticeComment;
import com.dodream.study.repository.NoticeCommentLikeRepository;
import com.dodream.study.repository.NoticeCommentRepository;
import com.dodream.study.repository.NoticeRepository;
import com.dodream.user.entity.User;
import java.time.LocalDateTime;
import java.util.List;
import lombok.RequiredArgsConstructor;
import org.springframework.cache.annotation.Cacheable;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageImpl;
import org.springframework.data.domain.Pageable;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
@RequiredArgsConstructor
public class NoticeCommentServiceImpl implements NoticeCommentService {

    private final NoticeCommentRepository noticeCommentRepository;
    private final NoticeCommentLikeRepository noticeCommentLikeRepository;
    private final NoticeRepository noticeRepository;

    @Override
    @Transactional
    public NoticeCommentResponse addNoticeComment(Long id, User user,
        NoticeCommentRequest noticeCommentRequest) {

        // 공지사항 정보 조회
        Notice notice = noticeRepository.findById(id)
            .orElseThrow(() -> new BaseException(ErrorCode.NOTICE_NOT_FOUND));

        NoticeComment noticeComment = NoticeComment.builder()
            .content(noticeCommentRequest.getContent())
            .user(user)
            .notice(notice)
            .createdAt(LocalDateTime.now())
            .updatedAt(LocalDateTime.now())
            .build();

        NoticeComment savedComment = noticeCommentRepository.save(noticeComment);

        // 댓글 좋아요 여부
        boolean isLiked = (user != null)
            && noticeCommentLikeRepository.existsByUserIdAndNoticeCommentIdAndIsDeletedFalse(user.getId(), noticeComment);

        return NoticeCommentResponse.builder()
            .id(savedComment.getId())
            .content(savedComment.getContent())
            .username(user != null ? user.getUsername() : null)
            .noticeId(savedComment.getNotice().getId())
            .likeCount(0L)
            .createdAt(savedComment.getCreatedAt())
            .updatedAt(savedComment.getUpdatedAt())
            .isLiked(isLiked)
            .build();
    }

    @Override
    @Transactional(readOnly = true)
    @Cacheable(cacheNames = "getNotice")
    public Page<NoticeCommentResponse> getNoticeCommentList(Pageable pageable, Long id,
        User user, boolean isSortByLikes) {

        // 공지사항 ID가 존재하지 않는 경우 예외 처리
        if (!noticeRepository.existsById(id)) {
            throw new BaseException(ErrorCode.NOTICE_NOT_FOUND);
        }

        Page<NoticeComment> contents;
        // 좋아요 순으로 정렬
        contents = isSortByLikes ?
            noticeCommentRepository.findByNoticeIdOrderByLikeCountDesc(pageable, id):
            noticeCommentRepository.findByNoticeIdOrderByCreatedAtDesc(pageable, id);

        List<NoticeCommentResponse> responses = contents.stream()
            .map(notiComment -> {
                boolean isLiked = (user != null)
                    && noticeCommentLikeRepository.existsByUserIdAndNoticeCommentIdAndIsDeletedFalse(
                    user.getId(), notiComment);

                return NoticeCommentResponse.builder()
                    .id(notiComment.getId())
                    .content(notiComment.getContent())
                    .username(notiComment.getUser().getUsername() != null ? notiComment.getUser().getUsername() : null)
                    .likeCount(noticeCommentLikeRepository.countByNoticeCommentIdAndIsDeletedFalse(notiComment))
                    .profileImage(notiComment.getUser().getProfileImage())
                    .noticeId(notiComment.getNotice().getId())
                    .createdAt(notiComment.getCreatedAt())
                    .isLiked(isLiked)
                    .userId(notiComment.getUser().getId())
                    .build();
            })
            .toList();

        return new PageImpl<>(responses, pageable, contents.getTotalElements());
    }

    @Override
    @Transactional
    public void deleteNoticeComment(Long commentId, User user) {
        NoticeComment noticeComment = noticeCommentRepository.findById(commentId)
            .orElseThrow(() -> new BaseException(ErrorCode.NOTICE_COMMENT_NOT_FOUND));

        if (!noticeComment.getUser().getId().equals(user.getId())) {
            throw new BaseException(ErrorCode.ACCESS_DENIED);
        }

        noticeCommentLikeRepository.deleteByNoticeCommentId(noticeComment);
        noticeCommentRepository.delete(noticeComment);
    }

    @Override
    @Transactional
    public NoticeCommentUpdateResponse updateNoticeComment(Long commentId, User user,
        NoticeCommentUpdateRequest noticeCommentUpdateRequest) {
        // 공지사항 댓글 정보 조회
        NoticeComment noticeComment = noticeCommentRepository.findById(commentId)
            .orElseThrow(() -> new BaseException(ErrorCode.NOTICE_COMMENT_NOT_FOUND));

        // 공지사항 댓글 작성자 확인
        if (!noticeComment.getUser().getId().equals(user.getId())) {
            throw new BaseException(ErrorCode.ACCESS_DENIED);
        }

        // 공지사항 댓글 수정
        noticeComment.updateContent(noticeCommentUpdateRequest.getContent());

        return NoticeCommentUpdateResponse.builder()
            .content(noticeComment.getContent())
            .build();
    }
}
```
</details>

---

### 💻 스터디 공지사항 댓글 좋아요/취소 code
- 스터디 공지사항 댓글 좋아요/취소
<details>
<summary> NoticeCommentLikeController.java </summary>

``` java
package com.dodream.study.controller;

import com.dodream.study.domain.NoticeCommentLikeResponse;
import com.dodream.study.service.NoticeCommentLikeService;
import com.dodream.user.entity.User;
import lombok.RequiredArgsConstructor;
import org.springframework.http.ResponseEntity;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api/notice/")
@RequiredArgsConstructor
public class NoticeCommentLikeController {

    private final NoticeCommentLikeService noticeCommentLikeService;

    @PostMapping("{id}/comments/{commentId}/like")
    public ResponseEntity<NoticeCommentLikeResponse> toggleNoticeCommentLike(
        @AuthenticationPrincipal User user, @PathVariable("commentId") Long commentId) {
        NoticeCommentLikeResponse noticeCommentLike =
            noticeCommentLikeService.toggleNoticeCommentLike(user, commentId);
        return ResponseEntity.ok(noticeCommentLike);
    }

}
```
</details>

<details>
<summary> NoticeCommentLikeRepository.java </summary>

``` java
package com.dodream.study.repository;

import com.dodream.book.entity.BookComment;
import com.dodream.study.entity.NoticeComment;
import com.dodream.study.entity.NoticeCommentLike;
import com.dodream.user.entity.User;
import java.util.Optional;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;

@Repository
public interface NoticeCommentLikeRepository extends JpaRepository<NoticeCommentLike, Long> {

    @Query("SELECT COUNT(nl) FROM NoticeCommentLike nl WHERE nl.noticeCommentId = :noticeCommentId AND nl.isDeleted = false")
    long countByNoticeCommentIdAndIsDeletedFalse(@Param("noticeCommentId") NoticeComment noticeCommentId);

    Optional<NoticeCommentLike> findByUserAndNoticeCommentId(User user, NoticeComment noticeComment);

    void deleteByNoticeCommentId(NoticeComment noticeComment);

    boolean existsByUserIdAndNoticeCommentIdAndIsDeletedFalse(Long userId, NoticeComment noticeComment);

}
```
</details>


<details>
<summary> NoticeCommentLikeServiceImpl.java </summary>

``` java
package com.dodream.study.service;

import com.dodream.common.exception.BaseException;
import com.dodream.common.exception.ErrorCode;
import com.dodream.study.domain.NoticeCommentLikeResponse;
import com.dodream.study.entity.NoticeComment;
import com.dodream.study.entity.NoticeCommentLike;
import com.dodream.study.repository.NoticeCommentLikeRepository;
import com.dodream.study.repository.NoticeCommentRepository;
import com.dodream.user.entity.User;
import java.util.Optional;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
@RequiredArgsConstructor
public class NoticeCommentLikeServiceImpl implements NoticeCommentLikeService {

    private final NoticeCommentLikeRepository noticeCommentLikeRepository;
    private final NoticeCommentRepository noticeCommentRepository;

    @Override
    @Transactional
    public NoticeCommentLikeResponse toggleNoticeCommentLike(User user, Long commentId) {
        // 좋아요할 댓글 확인
        NoticeComment noticeComment = noticeCommentRepository.findById(commentId)
            .orElseThrow(() -> new BaseException(ErrorCode.NOTICE_COMMENT_NOT_FOUND));

        // 좋아요 조회
        Optional<NoticeCommentLike> existingLike
            = noticeCommentLikeRepository.findByUserAndNoticeCommentId(user, noticeComment);
        NoticeCommentLikeResponse likeResponse;

        // 이미 좋아요가 존재하는 경우 (좋아요 취소)
        if (existingLike.isPresent()) {
            NoticeCommentLike like = existingLike.get();
            boolean newIsDeleted = !like.isDeleted();       // 새로운 isDeleted 값 계산

            // 업데이트된 좋아요 저장
            noticeCommentLikeRepository.save(NoticeCommentLike.builder()
                .id(like.getId())
                .isDeleted(newIsDeleted)
                .user(like.getUser())
                .noticeCommentId(like.getNoticeCommentId())
                .build());

            likeResponse = NoticeCommentLikeResponse.builder()
                .id(like.getId())
                .isDeleted(newIsDeleted)
                .userId(user.getId())
                .noticeCommentId(noticeComment.getId())
                .build();

        } else {
            // 새로운 좋아요 생성
            NoticeCommentLike newLike = NoticeCommentLike.builder()
                .user(user)
                .noticeCommentId(noticeComment)
                .isDeleted(false)
                .build();

            // 새로운 좋아요 저장
            noticeCommentLikeRepository.save(newLike);

            likeResponse = NoticeCommentLikeResponse.builder()
                .id(newLike.getId())
                .isDeleted(false)
                .userId(user.getId())
                .noticeCommentId(noticeComment.getId())
                .build();
        }

        return likeResponse;
    }
}
```
</details>

---

### 💻 스터디방 문제 조회 code
- 전체 조회
- 내 답안 제외 조회("/api/study/{id}/studyroom/other")
- 내가 푼 문제 조회("/api/study/{id}/studyroom/my")
- 검색 조회

<details>
<summary> StudyUserQueAnswerController.java </summary>

``` java
package com.dodream.study.controller;

import com.dodream.study.domain.StudyUserQueAnswerResponse;
import com.dodream.study.service.StudyUserQueAnswerService;
import com.dodream.user.entity.User;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.domain.Sort.Direction;
import org.springframework.data.web.PageableDefault;
import org.springframework.http.ResponseEntity;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api/study/{id}/studyroom")
@RequiredArgsConstructor
public class StudyUserQueAnswerController {

    private final StudyUserQueAnswerService studyUserQueAnswerService;

    // 스터디방 문제 전체 조회 (내 답안 제외 조회 + 내가 푼 문제 조회 - 로그인 사용자 기준)
    @GetMapping("")
    public ResponseEntity<Page<StudyUserQueAnswerResponse>> getStudyUserAnswer(
        @PageableDefault(page = 0, size = 10, sort = "createdAt",
        direction = Direction.DESC) Pageable pageable,
        @PathVariable("id") Long studyId,
        @AuthenticationPrincipal User user) {
        Page<StudyUserQueAnswerResponse> response
            = studyUserQueAnswerService.getStudyDetails(pageable, studyId, user);
        return ResponseEntity.ok(response);
    }

    @GetMapping("/my")
    public ResponseEntity<Page<StudyUserQueAnswerResponse>> getStudyMyUserAnswer(
        @PageableDefault(page = 0, size = 10, sort = "createdAt",
            direction = Direction.DESC) Pageable pageable,
        @PathVariable("id") Long studyId,
        @AuthenticationPrincipal User user) {
        Page<StudyUserQueAnswerResponse> response
            = studyUserQueAnswerService.getStudyMyDetails(pageable, studyId, user);
        return ResponseEntity.ok(response);
    }

    @GetMapping("/other")
    public ResponseEntity<Page<StudyUserQueAnswerResponse>> getStudyOtherUserAnswer(
        @PageableDefault(page = 0, size = 10, sort = "createdAt",
            direction = Direction.DESC) Pageable pageable,
        @PathVariable("id") Long studyId,
        @AuthenticationPrincipal User user) {
        Page<StudyUserQueAnswerResponse> response
            = studyUserQueAnswerService.getStudyOtherDetails(pageable, studyId, user);
        return ResponseEntity.ok(response);
    }


    // 스터디방 문제 검색 조회 (제목 + 내용)
    @GetMapping("/search")
    public ResponseEntity<Page<StudyUserQueAnswerResponse>> searchStudyOtherUserAnswer(
         @PageableDefault(page = 0, size = 10, sort = "createdAt",
             direction = Direction.DESC) Pageable pageable,
         @PathVariable("id") Long studyId,
         @AuthenticationPrincipal User user, String keyword) {
         Page<StudyUserQueAnswerResponse> response
             = studyUserQueAnswerService.getSearchStudyUserAnswer(pageable, studyId, user, keyword);
         return ResponseEntity.ok(response);
     }

}
```
</details>

<details>
<summary> userAnswerRepository.java </summary>

``` java
package com.dodream.book.repository;

import com.dodream.book.entity.Question;
import com.dodream.book.entity.UserAnswer;
import com.dodream.book.enumtype.Evaluation;
import com.dodream.study.domain.StudyUserQueAnswerResponse;
import com.dodream.user.entity.User;
import java.util.List;
import java.util.Optional;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;

@Repository
public interface UserAnswerRepository extends JpaRepository<UserAnswer, Long> {
    
    // 스터디방에 추가된 문제 조회
    @Query("SELECT new com.dodream.study.domain.StudyUserQueAnswerResponse("
        + "sua.id, q.id, q.question, ua.user.id, q.modelAnswer, ua.user.username, ua.user.profileImage, ua.evaluation, ua.createdAt) " +
        "FROM StudyUserAnswer sua " +
        "JOIN sua.userAnswer ua " +
        "JOIN ua.question q " +
        "LEFT JOIN ua.user u " +
        "WHERE sua.study.id = :studyId ORDER BY sua.createdAt DESC ")
    Page<StudyUserQueAnswerResponse> findStudyUserAnswers(Pageable pageable,
        @Param("studyId") Long studyId);

    // 스터디방에서 내가 푼 문제 조회
    @Query("SELECT new com.dodream.study.domain.StudyUserQueAnswerResponse("
        + "sua.id, q.id, q.question, ua.user.id, q.modelAnswer, ua.user.username, ua.user.profileImage, ua.evaluation, ua.createdAt) " +
        "FROM StudyUserAnswer sua " +
        "JOIN sua.userAnswer ua " +
        "JOIN ua.question q " +
        "LEFT JOIN ua.user u " +
        "WHERE sua.study.id = :studyId AND ua.user = :user ORDER BY sua.createdAt DESC")
    Page<StudyUserQueAnswerResponse> findStudyMyUserAnswers(Pageable pageable,
        @Param("studyId") Long studyId,
        @Param("user") User user);

    // 스터디방에서 내가 풀지 않은 문제 조회
    @Query("SELECT new com.dodream.study.domain.StudyUserQueAnswerResponse("
        + "sua.id, q.id, q.question, ua.user.id, q.modelAnswer, ua.user.username, ua.user.profileImage, ua.evaluation, ua.createdAt) " +
        "FROM StudyUserAnswer sua " +
        "JOIN sua.userAnswer ua " +
        "JOIN ua.question q " +
        "LEFT JOIN ua.user u " +
        "WHERE sua.study.id = :studyId AND ua.user != :user ORDER BY sua.createdAt DESC")
    Page<StudyUserQueAnswerResponse> findStudyOtherUserAnswers(Pageable pageable,
        @Param("studyId") Long studyId,
        @Param("user") User user);

    @Query("SELECT new com.dodream.study.domain.StudyUserQueAnswerResponse("
        + "sua.id, q.id, q.question, ua.user.id, q.modelAnswer, ua.user.username, "
        + "ua.user.profileImage, ua.evaluation, ua.createdAt) " +
        "FROM StudyUserAnswer sua " +
        "JOIN sua.userAnswer ua " +
        "JOIN ua.question q " +
        "WHERE sua.study.id = :studyId " +
         "AND (q.question LIKE %:keyword% OR q.modelAnswer LIKE %:keyword%) ORDER BY sua.createdAt DESC")
    Page<StudyUserQueAnswerResponse> searchStudyUserAnswers(Pageable pageable,
        @Param("studyId") Long studyId,
        @Param("keyword") String keyword);

}
```
</details>

<details>
<summary> StudyUserQueAnswerServiceImpl.java </summary>

``` java
package com.dodream.study.service;

import com.dodream.book.repository.UserAnswerRepository;
import com.dodream.common.exception.BaseException;
import com.dodream.common.exception.ErrorCode;
import com.dodream.study.domain.StudyUserQueAnswerResponse;
import com.dodream.study.entity.Study;
import com.dodream.study.repository.StudyRepository;
import com.dodream.user.entity.User;
import com.dodream.util.CustomPageImpl;
import lombok.RequiredArgsConstructor;
import org.springframework.cache.annotation.Cacheable;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageImpl;
import org.springframework.data.domain.Pageable;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
@RequiredArgsConstructor
public class StudyUserQueAnswerServiceImpl implements StudyUserQueAnswerService {

    private final UserAnswerRepository userAnswerRepository;
    private final StudyRepository studyRepository;

    // 전체 조회
    @Override
    @Transactional(readOnly = true)
    @Cacheable(value = "studyDetails",
        key = "#studyId + '_' + #user.id + '_' + #pageable.pageNumber",
        unless = "#result.isEmpty()")
    public Page<StudyUserQueAnswerResponse> getStudyDetails(Pageable pageable, Long studyId, User user) {
        Study study = studyRepository.findById(studyId)
            .orElseThrow(() -> new BaseException(ErrorCode.STUDY_NOT_FOUND));

        Page<StudyUserQueAnswerResponse> studyUserAnswers = userAnswerRepository.findStudyUserAnswers(pageable, study.getId());
        return new CustomPageImpl<>(studyUserAnswers.getContent(), pageable, studyUserAnswers.getTotalElements());
    }

    // 내가 푼 문제 조회
    @Override
    @Transactional(readOnly = true)
    @Cacheable(value = "myStudyDetails",
        key = "#studyId + '_' + #user.id + '_' + #pageable.pageNumber",
        unless = "#result.isEmpty()")
    public Page<StudyUserQueAnswerResponse> getStudyMyDetails(Pageable pageable, Long studyId,
        User user) {
        Study study = studyRepository.findById(studyId)
            .orElseThrow(() -> new BaseException(ErrorCode.STUDY_NOT_FOUND));

        Page<StudyUserQueAnswerResponse> myStudyUserAnswers = userAnswerRepository.findStudyMyUserAnswers(pageable, study.getId(), user);
        return new CustomPageImpl<>(myStudyUserAnswers.getContent(), pageable, myStudyUserAnswers.getTotalElements());
    }

    // 내가 풀지 않은 문제 조회
    @Override
    @Transactional(readOnly = true)
    @Cacheable(value = "otherStudyDetails",
        key = "#studyId + '_' + #user.id + '_' + #pageable.pageNumber",
        unless = "#result.isEmpty()")
    public Page<StudyUserQueAnswerResponse> getStudyOtherDetails(Pageable pageable, Long studyId,
        User user) {
        Study study = studyRepository.findById(studyId)
            .orElseThrow(() -> new BaseException(ErrorCode.STUDY_NOT_FOUND));

        Page<StudyUserQueAnswerResponse> otherStudyUserAnswers = userAnswerRepository.findStudyOtherUserAnswers(pageable, study.getId(), user);
        return new CustomPageImpl<>(otherStudyUserAnswers.getContent(), pageable, otherStudyUserAnswers.getTotalElements());
    }

    // 특정 검색어로 문제 조회
    @Override
    @Transactional(readOnly = true)
    @Cacheable(value = "searchStudyUserAnswer",
        key = "#studyId + '_' + #user.id + '_' + #keyword + '_' + #pageable.pageNumber",
        unless = "#result.isEmpty()")
    public Page<StudyUserQueAnswerResponse> getSearchStudyUserAnswer(Pageable pageable, Long studyId,
        User user, String keyword) {
        Study study = studyRepository.findById(studyId)
            .orElseThrow(() -> new BaseException(ErrorCode.STUDY_NOT_FOUND));

        Page<StudyUserQueAnswerResponse> searchResults = userAnswerRepository.searchStudyUserAnswers(pageable, study.getId(), keyword);
        return new CustomPageImpl<>(searchResults.getContent(), pageable, searchResults.getTotalElements());
    }
}
```
</details>

---

### 💻 스터디방의 개별 문제 조회(질문, 모범 답안, 본인 답안) code
- 스터디 안에 있는 문제 리스트에서 개별 문제 상세 정보 조회

<details>
<summary> StudyUserAnswerController.java </summary>

``` java
package com.dodream.study.controller;

import com.dodream.study.domain.StudyUserAnswerResponse;
import com.dodream.study.service.StudyUserAnswerService;
import lombok.RequiredArgsConstructor;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequiredArgsConstructor
@RequestMapping("/api/study/answer")
public class StudyUserAnswerController {

    private final StudyUserAnswerService studyUserAnswerService;

    @GetMapping("{id}")
    public ResponseEntity<StudyUserAnswerResponse> getResponse(@PathVariable("id") Long id) {
        StudyUserAnswerResponse studyUserAnswer = studyUserAnswerService.getStudyUserAnswer(id);
        return ResponseEntity.ok(studyUserAnswer);
    }
}
```
</details>

<details>
<summary> StudyUserAnswerServiceImpl.java </summary>

``` java
package com.dodream.study.service;

import com.dodream.book.entity.Question;
import com.dodream.book.entity.UserAnswer;
import com.dodream.book.repository.UserAnswerRepository;
import com.dodream.common.exception.BaseException;
import com.dodream.common.exception.ErrorCode;
import com.dodream.study.domain.StudyUserAnswerResponse;
import com.dodream.study.entity.StudyUserAnswer;
import com.dodream.study.repository.StudyUserAnswerRepository;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
@RequiredArgsConstructor
public class StudyUserAnswerServiceImpl implements StudyUserAnswerService {

    private final StudyUserAnswerRepository studyUserAnswerRepository;
    private final UserAnswerRepository userAnswerRepository;

    @Override
    @Transactional(readOnly = true)
    public StudyUserAnswerResponse getStudyUserAnswer(Long id) {
        StudyUserAnswer studyUserAnswer = studyUserAnswerRepository.findById(id)
            .orElseThrow(() -> new BaseException(
                ErrorCode.STUDY_USER_ANSWER_NOT_FOUND));

        UserAnswer userAnswer = studyUserAnswer.getUserAnswer();
        Question question = userAnswer.getQuestion();

        return StudyUserAnswerResponse.builder()
            .id(studyUserAnswer.getId())
            .question(question.getQuestion())
            .modelAnswer(question.getModelAnswer())
            .answer(userAnswer.getAnswer())
            .userId(userAnswer.getUser().getId())
            .profileImage(userAnswer.getUser().getProfileImage())
            .userName(userAnswer.getUser().getUsername())
            .createdAt(studyUserAnswer.getCreatedAt())
            .build();
    }
}
```
</details>

---

### 💻 스터디 문제 댓글 code
- 스터디 안에 있는 문제 리스트의 개별 문제 댓글 CRUD

<details>
<summary> QueCommentController.java </summary>

``` java
package com.dodream.study.controller;

import com.dodream.study.domain.QueCommentRequest;
import com.dodream.study.domain.QueCommentResponse;
import com.dodream.study.domain.QueCommentUpdateRequest;
import com.dodream.study.domain.QueCommentUpdateResponse;
import com.dodream.study.service.QueCommentService;
import com.dodream.user.entity.User;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.domain.Sort.Direction;
import org.springframework.data.web.PageableDefault;
import org.springframework.http.ResponseEntity;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/study/answer")
@RequiredArgsConstructor
public class QueCommentController {
    private final QueCommentService queCommentService;

    // 스터디 문제 댓글 조회 (최신순 / 좋아요 순으로 정렬)
    @GetMapping("/{id}/comments")
    public ResponseEntity<Page<QueCommentResponse>> getAllQueComments(
            @PageableDefault(page = 0, size = 5, sort = "createdAt",
                    direction = Direction.DESC) Pageable pageable,
            @PathVariable("id") Long id,
        @AuthenticationPrincipal User user,
            @RequestParam(value = "sortByLikes", required = false) boolean isSortByLikes) {
        Page<QueCommentResponse> queCommentList
                = queCommentService.getQueCommentList(pageable, id, user, isSortByLikes);
        return ResponseEntity.ok(queCommentList);
    }

    // 스터디 문제 댓글 생성
    @PostMapping("/{id}/comments")
    public ResponseEntity<QueCommentResponse> createQueComment(
            @PathVariable("id") Long id,
            @AuthenticationPrincipal User user, @RequestBody QueCommentRequest queCommentRequest) {
        QueCommentResponse queComment =
                queCommentService.addQueComment(id, user, queCommentRequest);
        return ResponseEntity.ok(queComment);
    }

    // 스터디 문제 댓글 삭제
    @DeleteMapping("{id}/comments/{commentId}")
    public ResponseEntity<QueCommentResponse> deleteQueComment(
        @PathVariable("commentId") Long commentId,
        @AuthenticationPrincipal User user) {
        queCommentService.deleteQueComment(commentId, user);
        return ResponseEntity.ok().build();
    }

    // 공지사항 댓글 수정
    @PatchMapping("/{id}/comments/{commentId}")
    public ResponseEntity<QueCommentUpdateResponse> updateQueComment(
        @PathVariable("commentId") Long commentId,
        @RequestBody QueCommentUpdateRequest queCommentUpdateRequest,
        @AuthenticationPrincipal User user) {
        QueCommentUpdateResponse updateQueComment =
                queCommentService.updateQueComment(commentId, user, queCommentUpdateRequest);
        return ResponseEntity.ok(updateQueComment);
    }
}
```
</details>

<details>
<summary> QueCommentRepository.java </summary>

``` java
package com.dodream.study.repository;

import com.dodream.study.entity.QueComment;
import io.lettuce.core.dynamic.annotation.Param;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.stereotype.Repository;

@Repository
public interface QueCommentRepository extends JpaRepository<QueComment, Long> {
    @Query("SELECT qc FROM QueComment qc " +
        "LEFT JOIN QueCommentLike qcl ON qc.id = qcl.quecomment.id AND qcl.isDeleted = false " +
        "WHERE qc.studyAnswer.id = :studyAnswerId " +
        "GROUP BY qc " +
        "ORDER BY COUNT(qcl.id) DESC")
    Page<QueComment> findByStudyAnswerIdOrderByLikeCountDesc(Pageable pageable, @Param("studyAnswerId") Long studyAnswerId);

    // 특정 문제(StudyUserAnswer)에 대한 댓글을 생성일 순으로 가져오는 쿼리
    Page<QueComment> findByStudyAnswerIdOrderByCreatedAtDesc(Pageable pageable, Long id);

    // 유저 ID 로 찿기
    Page<QueComment> findByUserIdOrderByCreatedAtDesc(Long userId, Pageable pageable);
}
```
</details>

<details>
<summary> QueCommentServiceImpl.java </summary>

``` java
package com.dodream.study.service;

import com.dodream.common.exception.BaseException;
import com.dodream.common.exception.ErrorCode;
import com.dodream.notifications.enumtype.NotifyType;
import com.dodream.notifications.service.NotificationService;
import com.dodream.study.domain.QueCommentRequest;
import com.dodream.study.domain.QueCommentResponse;
import com.dodream.study.domain.QueCommentUpdateRequest;
import com.dodream.study.domain.QueCommentUpdateResponse;
import com.dodream.study.entity.QueComment;
import com.dodream.study.entity.StudyUserAnswer;
import com.dodream.study.repository.QueCommentLikeRepository;
import com.dodream.study.repository.QueCommentRepository;
import com.dodream.study.repository.StudyUserAnswerRepository;
import com.dodream.user.entity.User;
import lombok.RequiredArgsConstructor;
import org.springframework.cache.annotation.Cacheable;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageImpl;
import org.springframework.data.domain.Pageable;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.time.LocalDateTime;
import java.util.List;

@Service
@RequiredArgsConstructor
public class QueCommentServiceImpl implements QueCommentService {

    private final QueCommentRepository queCommentRepository;
    private final QueCommentLikeRepository queCommentLikeRepository;
    private final StudyUserAnswerRepository studyUserAnswerRepository;
    private final NotificationService notificationService;

    @Override
    @Transactional
    public QueCommentResponse addQueComment(Long id, User user, QueCommentRequest queCommentRequest) {

        StudyUserAnswer studyAnswer = studyUserAnswerRepository.findById(id)
                .orElseThrow(() -> new BaseException(ErrorCode.STUDY_USER_ANSWER_NOT_FOUND));

        QueComment queComment = QueComment.builder()
                .content(queCommentRequest.getContent())
                .user(user)
                .studyAnswer(studyAnswer)
                .createdAt(LocalDateTime.now())
                .updatedAt(LocalDateTime.now())
                .build();
        QueComment savedComment = queCommentRepository.save(queComment);

        // 댓글 좋아요 여부
        boolean isLiked = (user != null)
            && queCommentLikeRepository.existsByUserIdAndQuecommentAndIsDeletedFalse(
            user.getId(), queComment);

        // 스터디 문제 댓글 알림 - 스터디 방장에게 전송
        User studyLeader = studyAnswer.getStudy().getUser();
        String content =
            savedComment.getUser().getUsername() + "님이 " + "\""
                + studyAnswer.getStudy().getTitle() + "\"" + "의 "
                + studyAnswer.getUserAnswer().getQuestion().getQuestion() + "에 "
                + "댓글을 남겼습니다.";
        String url = "/api/study/answer/" + studyAnswer.getId() + "/comments";

        notificationService.notifyDoDreamClient(
            studyLeader,
            NotifyType.QUESTION_COMMENT,
            content,
            url,
            studyLeader.getUsername()
        );

        return QueCommentResponse.builder()
                .id(savedComment.getId())
                .content(savedComment.getContent())
                .username(user != null ? user.getUsername() : null)
                .userAnswerId(savedComment.getStudyAnswer().getId())
                .likeCount(0L)
                .createdAt(savedComment.getCreatedAt())
                .updatedAt(savedComment.getUpdatedAt())
                .isLiked(isLiked)
                .build();
    }

    @Override
    @Transactional(readOnly = true)
    public Page<QueCommentResponse> getQueCommentList(Pageable pageable, Long id,
        User user, boolean isSortByLikes) {

        // 스터디 문제 댓글 Id 가 존재하지 않으면 예외처리
        if (!studyUserAnswerRepository.existsById(id)) {
            throw new BaseException(ErrorCode.STUDY_USER_ANSWER_NOT_FOUND);
        }
        Page<QueComment> contents;
        // 좋아요 순으로 정렬
        contents = isSortByLikes ?
                queCommentRepository.findByStudyAnswerIdOrderByLikeCountDesc(pageable, id) :
                queCommentRepository.findByStudyAnswerIdOrderByCreatedAtDesc(pageable, id);

        List<QueCommentResponse> responses = contents.stream()
            .map(queComment -> {
                boolean isLiked = (user != null)
                    && queCommentLikeRepository.existsByUserIdAndQuecommentAndIsDeletedFalse(
                    user.getId(), queComment);

                return QueCommentResponse.builder()
                    .id(queComment.getId())
                    .content(queComment.getContent())
                    .username(queComment.getUser().getUsername() != null ? queComment.getUser().getUsername() : null)
                    .likeCount(queCommentLikeRepository.countByQueCommentIdAndIsDeletedFalse(queComment))
                    .userAnswerId(queComment.getStudyAnswer().getId())
                    .profileImage(queComment.getUser().getProfileImage())
                    .createdAt(queComment.getCreatedAt())
                    .isLiked(isLiked)
                    .userId(queComment.getUser().getId())
                    .build();
            })
            .toList();
        return new PageImpl<>(responses, pageable, contents.getTotalElements());
    }

    @Override
    @Transactional
    public void deleteQueComment(Long commentId, User user) {
        QueComment queComment = queCommentRepository.findById(commentId)
                .orElseThrow(() -> new BaseException(ErrorCode.QUE_COMMENT_NOT_FOUND));

        if (!queComment.getUser().getId().equals(user.getId())) {
            throw new BaseException(ErrorCode.ACCESS_DENIED);
        }
        queCommentRepository.delete(queComment);
    }

    @Override
    @Transactional
    public QueCommentUpdateResponse updateQueComment(Long commentId, User user, QueCommentUpdateRequest queCommentUpdateRequest) {
        // 스터디 문제 댓글 정보 조회
        QueComment queComment = queCommentRepository.findById(commentId)
                .orElseThrow(() -> new BaseException(ErrorCode.QUE_COMMENT_NOT_FOUND));
        
        // 스터디 문제 댓글 작성자 확인
        if (!queComment.getUser().getId().equals(user.getId())) {
            throw new BaseException(ErrorCode.ACCESS_DENIED);
        }
        // 공지사항 댓글 수정
        queComment.updateContent(queCommentUpdateRequest.getContent());

        return QueCommentUpdateResponse.builder()
                .content(queComment.getContent())
                .build();
    }
}
```
</details>

---


### 💻 스터디 문제 댓글 좋아요/취소 code

<details>
<summary> QueCommentLikeController.java </summary>

``` java
package com.dodream.study.controller;

import com.dodream.study.domain.QueCommentLikeResponse;
import com.dodream.study.service.QueCommentLikeService;
import com.dodream.user.entity.User;
import lombok.RequiredArgsConstructor;
import org.springframework.http.ResponseEntity;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api/study/answer")
@RequiredArgsConstructor
public class QueCommentLikeController {

    private final QueCommentLikeService queCommentLikeService;

    @PostMapping("{id}/comments/{commentId}/like")
    public ResponseEntity<QueCommentLikeResponse> toggleQueCommentLike(
        @AuthenticationPrincipal User user,
        @PathVariable("commentId") Long commentId) {
        QueCommentLikeResponse queCommentLike =
                queCommentLikeService.toggleQueCommentLike(user, commentId);
        return ResponseEntity.ok(queCommentLike);
    }
}
```
</details>


<details>
<summary> QueCommentLikeRepository.java </summary>

``` java
package com.dodream.study.repository;

import com.dodream.study.entity.QueComment;
import com.dodream.study.entity.QueCommentLike;
import com.dodream.user.entity.User;
import io.lettuce.core.dynamic.annotation.Param;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.stereotype.Repository;

import java.util.Optional;

@Repository
public interface QueCommentLikeRepository extends JpaRepository<QueCommentLike, Long> {

    // 특정 댓글에 좋아요 수를 조회
    @Query("SELECT COUNT(ql) FROM QueCommentLike ql WHERE ql.quecomment = :queCommentId AND ql.isDeleted = false")
    long countByQueCommentIdAndIsDeletedFalse(@Param("queCommentId") QueComment queCommentId);

    // 특정 사용자가 특정 댓글에 좋아요를 눌렀는지 확인하는 메서드
    Optional<QueCommentLike> findByUserAndQuecomment(User user, QueComment queComment);

    // 유저 ID 로 찿기
    Page<QueCommentLike> findByUserIdAndIsDeletedFalseOrderByQuecomment_CreatedAtDesc(Long userId,
        Pageable pageable);

    boolean existsByUserIdAndQuecommentAndIsDeletedFalse(Long userId, QueComment queComment);
}
```
</details>

<details>
<summary> QueCommentLikeServiceImpl.java </summary>

``` java
package com.dodream.study.service;

import com.dodream.common.exception.BaseException;
import com.dodream.common.exception.ErrorCode;
import com.dodream.study.domain.QueCommentLikeResponse;
import com.dodream.study.entity.QueComment;
import com.dodream.study.entity.QueCommentLike;
import com.dodream.study.repository.QueCommentLikeRepository;
import com.dodream.study.repository.QueCommentRepository;
import com.dodream.user.entity.User;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.Optional;

@Service
@RequiredArgsConstructor
public class QueCommentLikeServiceImpl implements QueCommentLikeService {

    private final QueCommentLikeRepository queCommentLikeRepository;
    private final QueCommentRepository queCommentRepository;

    @Override
    @Transactional
    public QueCommentLikeResponse toggleQueCommentLike(User user, Long commentId) {

        // 좋아요할 댓글 확인
        QueComment queComment = queCommentRepository.findById(commentId)
                .orElseThrow(() -> new BaseException(ErrorCode.QUE_COMMENT_NOT_FOUND));

        // 좋아요 조회
        Optional<QueCommentLike> existingLike
                = queCommentLikeRepository.findByUserAndQuecomment(user, queComment);
        QueCommentLikeResponse likeResponse;

        // 이미 좋아요가 존재하는 경우 (좋아요 취소)
        if (existingLike.isPresent()) {
            QueCommentLike like = existingLike.get();
            boolean newIsDeleted = !like.isDeleted();

            // 업데이트된 좋아요 저장
            queCommentLikeRepository.save(QueCommentLike.builder()
                    .id(like.getId())
                    .isDeleted(newIsDeleted)
                    .user(like.getUser())
                    .quecomment(like.getQuecomment())
                    .build());

            likeResponse = QueCommentLikeResponse.builder()
                    .id(like.getId())
                    .isDeleted(newIsDeleted)
                    .userId(like.getUser().getId())
                    .queComment(queComment.getId())
                    .build();
        } else {
            // 새로운 좋아요 생성
            QueCommentLike newLike = QueCommentLike.builder()
                    .user(user)
                    .quecomment(queComment)
                    .isDeleted(false)
                    .build();

            // 새로운 좋아요 저장ㅇ
            queCommentLikeRepository.save(newLike);

            likeResponse = QueCommentLikeResponse.builder()
                    .id(newLike.getId())
                    .isDeleted(false)
                    .userId(user.getId())
                    .queComment(queComment.getId())
                    .build();
        }
        return likeResponse;
    }
}
```
</details>

<br/>

## 📌 MyPage

### ✔️ 마이페이지 관련 기능
- 문제집 관리
- 내가 푼 문제들 관리
- 스터디 관리
- 프로필 수정
- 다른 사용자의 마이페이지

### 💻 다른 사용자의 마이페이지, 프로필 수정 code
<details>
<summary> MyPageController.java </summary>

``` java
package com.dodream.mypage.controller;


import com.dodream.book.domain.BookResponse;
import com.dodream.mypage.domain.GetUserAnswerResponse;
import com.dodream.mypage.domain.UserInfoResponse;
import com.dodream.mypage.domain.UserUpdateRequest;
import com.dodream.mypage.service.MyPageService;
import java.io.IOException;
import java.util.List;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.web.PageableDefault;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PatchMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.multipart.MultipartFile;

@RestController
@RequiredArgsConstructor
@RequestMapping("/api/mypage")
public class MyPageController {

    private final MyPageService myPageService;

    // 사용자 정보 가져오기 (userName , profileImage , userBooks)
    @GetMapping("/{id}")
    public ResponseEntity<UserInfoResponse> getUserInfo(@PathVariable("id") Long id) {
        UserInfoResponse userInfo = myPageService.getUserInfo(id);
        return ResponseEntity.ok(userInfo);
    }

    // 사용자 문제집 목록 가져오기
    @GetMapping("/books/{id}")
    public ResponseEntity<Page<BookResponse>> getUserBook(
        @PathVariable("id") Long userId,
        @PageableDefault(page = 0, size = 4)
        Pageable pageable) {
        Page<BookResponse> userBooks = myPageService.getUserBooks(userId, pageable);
        return ResponseEntity.ok(userBooks);
    }

    // 사용자 프로필 수정 (userName , profileImage)
    @PatchMapping("")
    public ResponseEntity<UserInfoResponse> updateUserInfo(
        @RequestParam(value = "file", required = false) MultipartFile file,
        @RequestParam(value = "newUserName", required = false) String newUserName) throws IOException {
        UserInfoResponse updateUserProfile = myPageService.updateUserProfile(
            newUserName, file);
        return ResponseEntity.ok(updateUserProfile);
    }

    // 사용자 푼 문제 목록 가져오기
    @GetMapping("/answers/{id}")
    public ResponseEntity<List<GetUserAnswerResponse>> getUserAnswers(@PathVariable("id") Long userId) {
        List<GetUserAnswerResponse> userAnswers = myPageService.getUserIdAnswers(userId);
        return ResponseEntity.ok(userAnswers);
    }

}
```
</details>

<details>
<summary> MyPageServiceImpl.java </summary>

``` java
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

---

### 💻 나의 마이페이지 code
- 내가 만든 문제집 관리
- 내가 푼 문제들 관리
- 내가 만든 스터디 관리

<details>
<summary> MyPageMeController.java </summary>

``` java
package com.dodream.mypage.controller;


import com.dodream.book.domain.BookResponse;
import com.dodream.book.domain.BookUpdateResponse;
import com.dodream.mypage.domain.BookCommentLikeResponse;
import com.dodream.mypage.domain.BookCommentResponse;
import com.dodream.mypage.domain.GetUserAnswerResponse;
import com.dodream.mypage.domain.QueCommentLikeResponse;
import com.dodream.mypage.domain.QueCommentResponse;
import com.dodream.mypage.domain.UserInfoResponse;
import com.dodream.mypage.service.MyPageMeService;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.web.PageableDefault;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PatchMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequiredArgsConstructor
@RequestMapping("/api/mypage/book")
public class MyPageMeController {

    private final MyPageMeService myPageBookService;

    // 사용자 정보 가져오기 (userName , profileImage , userBooks)
    @GetMapping("/profile")
    public ResponseEntity<UserInfoResponse> getUserProfile() {
        UserInfoResponse userProfile = myPageBookService.getUserProfile();
        return ResponseEntity.ok(userProfile);
    }

    // 문제집 목록가져오기
    @GetMapping("/books")
    public ResponseEntity<Page<BookResponse>> getUserBooks(
        @PageableDefault(page = 0, size = 4) Pageable pageable) {
        Page<BookResponse> userBooks = myPageBookService.getUserBooksAll(pageable);
        return ResponseEntity.ok(userBooks);
    }

    // 북마크 문제집 목록 가져오기
    @GetMapping("/bookmarks")
    public ResponseEntity<Page<BookResponse>> getUserBookmarks(
        @PageableDefault(page = 0, size = 4) Pageable pageable
    ) {
        Page<BookResponse> userBookMarks = myPageBookService.getUserBookmarks(pageable);
        return ResponseEntity.ok(userBookMarks);
    }

    // 문제집 공개 비공개 설정
    @PatchMapping("/{id}/secret")
    public ResponseEntity<BookUpdateResponse> updateSecret(@PathVariable("id") Long id) {
        BookUpdateResponse updateSecret = myPageBookService.updateSecret(id);
        return ResponseEntity.ok(updateSecret);
    }

    // 사용자의 문제집 댓글 목록 조회
    @GetMapping("/comment")
    public ResponseEntity<Page<BookCommentResponse>> getBookComment(
        @PageableDefault(page = 0, size = 4) Pageable pageable
    ) {
        Page<BookCommentResponse> getUserComment = myPageBookService.getUserComment(pageable);
        return ResponseEntity.ok(getUserComment);
    }

    // 사용자의 문제집 댓글 좋아요 목록 조회
    @GetMapping("/comment/like")
    public ResponseEntity<Page<BookCommentLikeResponse>> getBookCommentLike(
        @PageableDefault(page = 0, size = 4) Pageable pageable
    ) {
        Page<BookCommentLikeResponse> getUserCommentLike = myPageBookService.getUserCommentLike(
            pageable);
        return ResponseEntity.ok(getUserCommentLike);
    }

    // 사용자가 푼 문제 목록 (전체)
    @GetMapping("/answer")
    public ResponseEntity<Page<GetUserAnswerResponse>> getUserAnswer(
        @PageableDefault(page = 0, size = 10) Pageable pageable
    ) {
        Page<GetUserAnswerResponse> getUserAnswer = myPageBookService.getUserAnswer(pageable);
        return ResponseEntity.ok(getUserAnswer);
    }

    // 사용자가 푼 문제 목록 (평가별)
    @GetMapping("/answer/evaluation")
    public ResponseEntity<Page<GetUserAnswerResponse>> getUserAnswerEvaluation(
        @RequestParam(value = "evaluation") String evaluation,
        @PageableDefault(page = 0, size = 10) Pageable pageable
    ) {
        Page<GetUserAnswerResponse> userAnswer = myPageBookService.getUserAnswerByEvaluation(
            evaluation, pageable);
        return ResponseEntity.ok(userAnswer);
    }

    // 사용자의 스터디 문제 댓글 목록 조회
    @GetMapping("/comment/study")
    public ResponseEntity<Page<QueCommentResponse>> getStudyComment(
        @PageableDefault(page = 0, size = 4) Pageable pageable
    ) {
        Page<QueCommentResponse> getStudyComment = myPageBookService.getStudyComment(pageable);
        return ResponseEntity.ok(getStudyComment);
    }

    // 사용자의 스터디 문제 댓글 좋아요 목록 조회
    @GetMapping("/comment/study/like")
    public ResponseEntity<Page<QueCommentLikeResponse>> getStudyCommentLike(
        @PageableDefault(page = 0, size = 4) Pageable pageable
    ) {
        Page<QueCommentLikeResponse> getStudyCommentLike = myPageBookService.getStudyCommentLike(
            pageable);
        return ResponseEntity.ok(getStudyCommentLike);
    }
}

```
</details>

<details>
<summary> MyPageMeServiceImpl.java </summary>

``` java
package com.dodream.mypage.service;

import com.dodream.book.domain.BookResponse;
import com.dodream.book.domain.BookUpdateResponse;
import com.dodream.book.entity.Book;
import com.dodream.book.entity.BookComment;
import com.dodream.book.entity.BookCommentLike;
import com.dodream.book.entity.Bookmark;
import com.dodream.book.entity.UserAnswer;
import com.dodream.book.enumtype.Evaluation;
import com.dodream.book.repository.BookCommentLikeRepository;
import com.dodream.book.repository.BookCommentRepository;
import com.dodream.book.repository.BookRepository;
import com.dodream.book.repository.BookmarkRepository;
import com.dodream.book.repository.UserAnswerRepository;
import com.dodream.common.exception.BaseException;
import com.dodream.common.exception.ErrorCode;
import com.dodream.mypage.domain.BookCommentLikeResponse;
import com.dodream.mypage.domain.BookCommentResponse;
import com.dodream.mypage.domain.GetUserAnswerResponse;
import com.dodream.mypage.domain.QueCommentLikeResponse;
import com.dodream.mypage.domain.QueCommentResponse;
import com.dodream.mypage.domain.UserInfoResponse;
import com.dodream.study.entity.QueComment;
import com.dodream.study.entity.QueCommentLike;
import com.dodream.study.repository.QueCommentLikeRepository;
import com.dodream.study.repository.QueCommentRepository;
import com.dodream.user.entity.User;
import com.dodream.user.repository.UserRepository;
import java.util.List;
import java.util.stream.Collectors;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageImpl;
import org.springframework.data.domain.Pageable;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
@RequiredArgsConstructor
public class MyPageMeServiceImpl implements MyPageMeService {

    private final UserRepository userRepository;
    private final BookmarkRepository bookmarkRepository;
    private final BookRepository bookRepository;
    private final BookCommentRepository bookCommentRepository;
    private final BookCommentLikeRepository bookCommentLikeRepository;
    private final UserAnswerRepository userAnswerRepository;
    private final QueCommentRepository queCommentRepository;
    private final QueCommentLikeRepository queCommentLikeRepository;

    // 사용자 정보 가져오기 (userName , profileImage , userBooks )
    @Override
    @Transactional(readOnly = true)
    public UserInfoResponse getUserProfile() {
        User user = getAuthenticatedUser();
        User foundUser = userRepository.findById(user.getId())
            .orElseThrow(() -> new BaseException(ErrorCode.USER_NOT_FOUND));
        return UserInfoResponse.toProfileDTO(foundUser);
    }

    // 문제집 목록 가져오기
    @Override
    @Transactional(readOnly = true)
    public Page<BookResponse> getUserBooksAll(Pageable pageable) {
        return getBookResponse(
            bookRepository.findByUserIdOrderByCreatedAtDesc(getAuthenticatedUser().getId(), pageable),
            pageable
        );
    }

    // 북마크 한 문제집 목록 가져오기
    @Override
    @Transactional(readOnly = true)
    public Page<BookResponse> getUserBookmarks(Pageable pageable) {
        return getBookResponse(
            bookmarkRepository.findByUserIdAndIsDeletedFalseOrderByBookCreatedAtDesc(getAuthenticatedUser().getId(), pageable),
            pageable
        );
    }

    // 문제집 공개 비공개 설정
    @Override
    @Transactional
    public BookUpdateResponse updateSecret(Long bookId) {
        Book book = bookRepository.findById(bookId)
            .orElseThrow(() -> new BaseException(ErrorCode.BOOK_NOT_FOUND));

        User user = getAuthenticatedUser();
        bookOwner(book, user);

        book.setSecret(!book.isSecret());
        bookRepository.save(book);

        return BookUpdateResponse.builder()
            .id(book.getId())
            .secret(book.isSecret())
            .build();
    }

    private void bookOwner(Book book, User user) {
        if (!book.getUser().getId().equals(user.getId())) {
            throw new BaseException(ErrorCode.ACCESS_DENIED);
        }
    }

    // 사용자의 문제집 댓글 목록 조회
    @Override
    @Transactional(readOnly = true)
    public Page<BookCommentResponse> getUserComment(Pageable pageable) {
        User user = getAuthenticatedUser();

        Page<BookComment> comments = bookCommentRepository.findByUserIdOrderByCreatedAtDesc(
            user.getId(), pageable);

        if (comments.isEmpty()) {
            throw new BaseException(ErrorCode.BOOK_COMMENT_NOT_FOUND);
        }
        List<BookCommentResponse> responses = comments.stream()
            .map(comment -> BookCommentResponse.builder()
                .id(comment.getId())
                .bookId(comment.getBook().getId())
                .comment(comment.getComment())
                .userId(comment.getUser() != null ? comment.getUser().getId() : null)
                .username(comment.getUser() != null ? comment.getUser().getUsername() : null)
                .createdAt(comment.getCreatedAt())
                .updatedAt(comment.getUpdatedAt())
                .build())
            .collect(Collectors.toList());
        return new PageImpl<>(responses, pageable, comments.getTotalElements());
    }

    // 사용자의 문제집 댓글 좋아요 목록
    @Override
    @Transactional(readOnly = true)
    public Page<BookCommentLikeResponse> getUserCommentLike(Pageable pageable) {
        User user = getAuthenticatedUser();
        Page<BookCommentLike> commentLikes = bookCommentLikeRepository
            .findByUserIdAndIsDeletedFalseOrderByCommentId_CreatedAtDesc(
                user.getId(), pageable);

        if (commentLikes.isEmpty()) {
            throw new BaseException(ErrorCode.COMMENT_LIKE_NOT_FOUND);
        }
        List<BookCommentLikeResponse> responses = commentLikes.stream()
            .map(commentLike -> {
                BookComment comment = commentLike.getCommentId();
                return BookCommentLikeResponse.builder()
                    .commentId(comment.getId())
                    .comment(comment.getComment())
                    .bookId(comment.getBook().getId())
                    .userId(comment.getUser() != null ? comment.getUser().getId() : null)
                    .userName(comment.getUser() != null ? comment.getUser().getUsername() : null)
                    .createdAt(comment.getCreatedAt())
                    .build();
            })
            .collect(Collectors.toList());
        return new PageImpl<>(responses, pageable, commentLikes.getTotalElements());
    }

    // 사용자가 푼 문제 목록 (전체)
    @Override
    @Transactional(readOnly = true)
    public Page<GetUserAnswerResponse> getUserAnswer(Pageable pageable) {
        User user = getAuthenticatedUser();
        Page<UserAnswer> userAnswers = userAnswerRepository.findByUserIdOrderByCreatedAtDesc(
            user.getId(), pageable);

        if (userAnswers.isEmpty()) {
            throw new BaseException(ErrorCode.USER_ANSWER_NOT_FOUND);
        }

        List<GetUserAnswerResponse> responses = userAnswers.stream()
            .map(this::mapToResponse)
            .collect(Collectors.toList());

        return new PageImpl<>(responses, pageable, userAnswers.getTotalElements());
    }

    // 사용자가 푼 문제 목록 (애매해요, 모르겠어요)
    @Override
    @Transactional(readOnly = true)
    public Page<GetUserAnswerResponse> getUserAnswerByEvaluation(String evaluation, Pageable pageable) {
        User user = getAuthenticatedUser();

        Evaluation evaluationEnum;
        try {
            evaluationEnum = Evaluation.valueOf(evaluation.toUpperCase());
        } catch (IllegalArgumentException e) {
            throw new BaseException(ErrorCode.USER_ANSWER_EVALUATION_ERROR);
        }

        Page<UserAnswer> userAnswers = userAnswerRepository
            .findByUserIdAndEvaluationOrderByCreatedAtDesc(user.getId(), evaluationEnum, pageable);

        if (userAnswers.isEmpty()) {
            throw new BaseException(ErrorCode.USER_ANSWER_NOT_FOUND);
        }

        List<GetUserAnswerResponse> responses = userAnswers.stream()
            .map(this::mapToResponse)
            .collect(Collectors.toList());

        return new PageImpl<>(responses, pageable, userAnswers.getTotalElements());
    }

    // 스터디 댓글 조회
    @Override
    @Transactional(readOnly = true)
    public Page<QueCommentResponse> getStudyComment(Pageable pageable) {
        User user = getAuthenticatedUser();

        Page<QueComment> queComment = queCommentRepository.findByUserIdOrderByCreatedAtDesc(
            user.getId(), pageable);

        if (queComment.isEmpty()) {
            throw new BaseException(ErrorCode.BOOK_COMMENT_NOT_FOUND);
        }

        List<QueCommentResponse> responses = queComment.stream()
            .map(comment -> QueCommentResponse.builder()
                .id(comment.getId())
                .studyAnswerId(comment.getStudyAnswer().getId())
                .comment(comment.getContent())
                .studyId(comment.getStudyAnswer().getStudy().getId())
                .userId(comment.getUser() != null ? comment.getUser().getId() : null)
                .username(comment.getUser() != null ? comment.getUser().getUsername() : null)
                .studyTitle(comment.getStudyAnswer().getStudy().getTitle())
                .createdAt(comment.getCreatedAt())
                .updatedAt(comment.getUpdatedAt())
                .build())
            .collect(Collectors.toList());
        return new PageImpl<>(responses, pageable, queComment.getTotalElements());
    }

    // 스터디 댓글 좋아요 조회
    @Override
    @Transactional(readOnly = true)
    public Page<QueCommentLikeResponse> getStudyCommentLike(Pageable pageable) {
        User user = getAuthenticatedUser();
        Page<QueCommentLike> queCommentLikes = queCommentLikeRepository
            .findByUserIdAndIsDeletedFalseOrderByQuecomment_CreatedAtDesc(
                user.getId(), pageable);

        if (queCommentLikes.isEmpty()) {
            throw new BaseException(ErrorCode.COMMENT_LIKE_NOT_FOUND);
        }

        List<QueCommentLikeResponse> responses = queCommentLikes.stream()
            .map(queCommentLike -> {
                QueComment queComment = queCommentLike.getQuecomment();
                return QueCommentLikeResponse.builder()
                    .commentId(queComment.getId())
                    .comment(queComment.getContent())
                    .studyAnswerId(queComment.getStudyAnswer().getId())
                    .studyId(queComment.getStudyAnswer().getStudy().getId())
                    .userId(queComment.getUser() != null ? queComment.getUser().getId() : null)
                    .userName(queComment.getUser() != null ? queComment.getUser().getUsername() : null)
                    .createdAt(queComment.getCreatedAt())
                    .build();
            })
            .collect(Collectors.toList());
        return new PageImpl<>(responses, pageable, queCommentLikes.getTotalElements());
    }

    private Page<BookResponse> getBookResponse(Page<?> page, Pageable pageable) {
        // 모든 BookResponse 생성
        List<BookResponse> bookResponses = page.getContent().stream()
            .map(item -> {
                Book book;
                if (item instanceof Bookmark) {
                    book = ((Bookmark) item).getBook();
                } else {
                    book = (Book) item;
                }
                return convertToBookResponse(book, getAuthenticatedUser());
            })
            .collect(Collectors.toList());

        return new PageImpl<>(bookResponses, pageable, page.getTotalElements());
    }

    private BookResponse convertToBookResponse(Book book, User user) {
        boolean isBookmarked = (user != null) && bookmarkRepository.existsByUserIdAndBookIdAndIsDeletedFalse(user.getId(), book.getId());

        return BookResponse.builder()
            .id(book.getId())
            .title(book.getTitle())
            .userId(book.getUser().getId())
            .userProfile(book.getUser().getProfileImage())
            .bookmarkCount(bookmarkRepository.countByBookAndIsDeletedFalse(book))
            .username(book.getUser() != null ? book.getUser().getUsername() : null)
            .category(book.getCategory().name())
            .createdAt(book.getCreatedAt())
            .secret(book.isSecret())
            .isBookmarked(isBookmarked)
            .build();
    }

    private GetUserAnswerResponse mapToResponse(UserAnswer answer) {
        return GetUserAnswerResponse.builder()
            .id(answer.getId())
            .questionId(answer.getQuestion().getId())
            .bookId(answer.getQuestion().getBook().getId())
            .title(answer.getQuestion().getQuestion())
            .createdAt(answer.getCreatedAt())
            .evaluation(answer.getEvaluation().getEvaluation())
            .userId(answer.getUser().getId())
            .build();
    }

    private User getAuthenticatedUser() {
        return (User) SecurityContextHolder.getContext().getAuthentication().getPrincipal();
    }
}
```
</details>

<br/>

## 📌 Notification


### ✔️ 알림 기능
- 알림 기능의 경우 채팅이 아니므로 양방향 통신일 필요가 없기에 SSE(Server-Sent-Event)를 활용하였다.
- 알림 이벤트 유형
  - 사용자가 스터디 가입 신청 후 스터디 방장에게 알림 메세지 전송
  - 스터디 방장이 스터디 가입 승인 후 가입 신청 사용자에게 알림 메세지 전송
  - 기존의 스터디 방장이 스터디 방장 변경 후 새 스터디 방장으로 임명된 사용자에게 알림 메세지 전송
  - 스터디 방장이 스터디 가입 거절 후 가입 신청 사용자에게 알림 메세지 저송
  - 스터디 방장이 스터디 멤버 탈퇴 절차 진행 후 탈퇴 멤버에게 알림 메세지 전송 
  - 스터디 문제에 댓글이 달리면 스터디 방장에게 알림 메세지 전송
  - 내가 만든 문제집에 댓글이 달리면 문제집 만든 사용자에게 알림 메세지 전송

### 💻 code
<details>
<summary> NotificationController.java </summary>

``` java
package com.dodream.notifications.controller;

import com.dodream.notifications.domain.NotificationResponse;
import com.dodream.notifications.domain.UpdateNotificationRequest;
import com.dodream.notifications.domain.UpdateNotificationResponse;
import com.dodream.notifications.service.NotificationService;
import com.dodream.user.entity.User;
import java.util.List;
import lombok.RequiredArgsConstructor;
import org.springframework.http.MediaType;
import org.springframework.http.ResponseEntity;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.web.bind.annotation.DeleteMapping;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PatchMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestHeader;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.servlet.mvc.method.annotation.SseEmitter;

@RequiredArgsConstructor
@RequestMapping("/api/notification")
@RestController
public class NotificationController {

    private final NotificationService notificationService;

    @GetMapping(value = "", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    public ResponseEntity<SseEmitter> subscribe(@AuthenticationPrincipal User user,
        @RequestHeader(value = "Last-Event-ID", required = false, defaultValue = "") String lastEventId) {
        return ResponseEntity.ok(notificationService.subscribe(user, lastEventId));
    }

    // 사용자별 알림 조회
    @GetMapping("/{userId}")
    public ResponseEntity<List<NotificationResponse>> getNotifications(@PathVariable("userId") Long userId) {
        List<NotificationResponse> notifications = notificationService.getNotificationsByUserId(userId);
        return ResponseEntity.ok(notifications);
    }

    // 삭제 - 사용자별 알림 삭제
    @DeleteMapping("/{notificationId}")
    public ResponseEntity<NotificationResponse> deleteNotifications(
        @PathVariable("notificationId") Long notificationId, @AuthenticationPrincipal User user) {
        notificationService.deleteNotificationById(notificationId, user);
        return ResponseEntity.noContent().build();
    }

    // 수정 - 알림 읽음, 안 읽음
    @PatchMapping("/{notificationId}")
    public ResponseEntity<UpdateNotificationResponse> updateNotifications(
        @PathVariable("notificationId") Long notificationId, @AuthenticationPrincipal User user,
        @RequestBody UpdateNotificationRequest updateNotificationRequest) {
        UpdateNotificationResponse updateNotificationResponse =
            notificationService.updateNotificationReadStatus(notificationId, user, updateNotificationRequest);
        return ResponseEntity.ok(updateNotificationResponse);
    }
}
```
</details>

<details>
<summary> NotificationRepository.java </summary>

``` java
package com.dodream.notifications.repository;

import com.dodream.notifications.entity.Notifications;
import java.time.LocalDateTime;
import java.util.List;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

@Repository
public interface NotificationRepository extends JpaRepository<Notifications, Long> {

    List<Notifications> findByUserIdOrderByCreatedAtDesc(Long userId);

    List<Notifications> findAllByCreatedAtBefore(LocalDateTime localDateTime);

}
```
</details>

<details>
<summary> EmitterRepository.java </summary>

``` java
package com.dodream.notifications.repository;

import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;
import java.util.stream.Collectors;
import org.springframework.stereotype.Repository;
import org.springframework.web.servlet.mvc.method.annotation.SseEmitter;

@Repository
public class EmitterRepository {

    private final Map<String, SseEmitter> emitters = new ConcurrentHashMap<>();
    private final Map<String, Object> eventCache = new ConcurrentHashMap<>();

    public SseEmitter save(String emitterId, SseEmitter sseEmitter) {
        emitters.put(emitterId, sseEmitter);
        return sseEmitter;
    }

    public void saveEventCache(String emitterId, Object event) {
        eventCache.put(emitterId, event);
    }

    public Map<String, SseEmitter> findAllEmitterStartWithByUsername(String username) {
        return emitters.entrySet().stream()
            .filter(entry -> entry.getKey().startsWith(username))
            .collect(Collectors.toMap(Map.Entry::getKey, Map.Entry::getValue));
    }

    public Map<String, Object> findAllEventCacheStartWithByUserId(String userId) {
        return emitters.entrySet().stream()
            .filter(entry -> entry.getKey().startsWith(userId))
            .collect(Collectors.toMap(Map.Entry::getKey, Map.Entry::getValue));
    }

    public void deleteById(String emitterId) {
        emitters.remove(emitterId);
    }

    public void deleteAllEmitterStartWithId(String userId) {
        emitters.forEach(
            (key, emitter) -> {
                if (key.startsWith(userId)) {
                    emitters.remove(key);
                }
            }
        );
    }

    public void deleteAllEventCacheStartWithId(String userId) {
        emitters.forEach(
            (key, emitter) -> {
                if (key.startsWith(userId)) {
                    emitters.remove(key);
                }
            }
        );
    }

}
```
</details>

<details>
<summary> NotificationService.java </summary>

``` java
package com.dodream.notifications.service;

import com.dodream.common.exception.BaseException;
import com.dodream.common.exception.ErrorCode;
import com.dodream.notifications.domain.NotificationResponse;
import com.dodream.notifications.domain.UpdateNotificationRequest;
import com.dodream.notifications.domain.UpdateNotificationResponse;
import com.dodream.notifications.entity.Notifications;
import com.dodream.notifications.enumtype.NotifyType;
import com.dodream.notifications.repository.EmitterRepository;
import com.dodream.notifications.repository.NotificationRepository;
import com.dodream.user.entity.User;
import java.io.IOException;
import java.time.LocalDateTime;
import java.util.List;
import java.util.Map;
import java.util.Objects;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.http.MediaType;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.web.servlet.mvc.method.annotation.SseEmitter;

@Service
@Slf4j
@RequiredArgsConstructor
public class NotificationService {

    // 기본 타임아웃 설정 - 연결 지속시간 1시간
    private static final Long DEFAULT_TIMEOUT = 60L * 1000 * 60;

    private final EmitterRepository emitterRepository;
    private final NotificationRepository notificationRepository;

    // 클라이언트가 구독을 위해 호출하는 메서드
    // (userId - 구독하는 클라이언트 사용자 아이디, SseEmitter - 서버에서 보낸 이벤트 Emitter)
    public SseEmitter subscribe(User user, String lastEventId)  {
        String emitterId = user.getUsername() + "_" + System.currentTimeMillis();
        SseEmitter emitter = emitterRepository.save(emitterId, new SseEmitter(DEFAULT_TIMEOUT));

        emitter.onCompletion(() -> emitterRepository.deleteById(emitterId));
        emitter.onTimeout(() -> {
            emitterRepository.deleteById(emitterId);
        });

        sendToClient(emitter, emitterId, "EventStream Created. [userId = " + user.getId() + "]");

        if (!lastEventId.isEmpty()) {
            Map<String, Object> events = emitterRepository.findAllEventCacheStartWithByUserId(String.valueOf(user.getId()));
            events.entrySet().stream()
                .filter(entry -> lastEventId.compareTo(entry.getKey()) < 0)
                .forEach(entry -> sendToClient(emitter, entry.getKey(), entry.getValue()));
        }
        return emitter;
    }

    public void notifyDoDreamClient(User user, NotifyType notifyType, String content, String url, String toName) {
        Notifications notifications = notificationRepository.save(
            Objects.requireNonNull(createNotification(user, notifyType, content, url, toName)));

        Map<String, SseEmitter> sseEmitters = emitterRepository.findAllEmitterStartWithByUsername(user.getUsername());

        NotificationResponse notificationResponse = NotificationResponse.fromEntity(notifications);

        sseEmitters.forEach(
            (key, emitter) -> {
                emitterRepository.saveEventCache(key, notifications);
                sendToDoDreamClient(emitter, key, notificationResponse);
            }
        );
    }

    private Notifications createNotification(User user, NotifyType notifyType,
        String content, String url, String toName) {
        if (notifyType.equals(NotifyType.STUDY_APPLY)) {                        // 스터디 가입 신청
            return Notifications.builder()
                .user(user)
                .isRead(false)
                .notifyType(NotifyType.STUDY_APPLY)
                .content(content)
                .url(url)
                .createdAt(LocalDateTime.now())
                .toName(toName)
                .build();
        } else if (notifyType.equals(NotifyType.STUDY_APPROVAL)) {              // 스터디 가입 승인
            return Notifications.builder()
                .user(user)
                .isRead(false)
                .notifyType(NotifyType.STUDY_APPROVAL)
                .content(content)
                .url(url)
                .createdAt(LocalDateTime.now())
                .toName(toName)
                .build();
        } else if (notifyType.equals(NotifyType.LEADER_CHANGE)) {               // 스터디 방장 변경
            return Notifications.builder()
                .user(user)
                .isRead(false)
                .notifyType(NotifyType.STUDY_APPROVAL)
                .content(content)
                .url(url)
                .createdAt(LocalDateTime.now())
                .toName(toName)
                .build();
        } else if (notifyType.equals(NotifyType.STUDY_REFUSAL)) {             // 스터디 가입 거절
            return Notifications.builder()
                .user(user)
                .isRead(false)
                .notifyType(NotifyType.STUDY_REFUSAL)
                .content(content)
                .url(url)
                .createdAt(LocalDateTime.now())
                .toName(toName)
                .build();
        } else if (notifyType.equals(NotifyType.STUDY_MEMBER_WITHDRAW)) {       // 스터디 멤버 탈퇴
            return Notifications.builder()
                .user(user)
                .isRead(false)
                .notifyType(NotifyType.STUDY_MEMBER_WITHDRAW)
                .content(content)
                .url(url)
                .createdAt(LocalDateTime.now())
                .toName(toName)
                .build();
        } else if (notifyType.equals(NotifyType.QUESTION_COMMENT)) {            // 스터디 문제 댓글
            return Notifications.builder()
                .user(user)
                .isRead(false)
                .notifyType(NotifyType.QUESTION_COMMENT)
                .content(content)
                .url(url)
                .createdAt(LocalDateTime.now())
                .toName(toName)
                .build();
        } else if (notifyType.equals(NotifyType.BOOK_COMMENT)) {                // 내 문제집 댓글
            return Notifications.builder()
                .user(user)
                .isRead(false)
                .notifyType(NotifyType.BOOK_COMMENT)
                .content(content)
                .url(url)
                .createdAt(LocalDateTime.now())
                .toName(toName)
                .build();
        } else {
            return null;
        }
    }

    private void sendToDoDreamClient(SseEmitter emitter, String emitterId,
        NotificationResponse notificationResponse) {
        try {
            emitter.send(SseEmitter.event()
                .id(emitterId)
                .name("SSE")
                .data(notificationResponse, MediaType.APPLICATION_JSON));
        } catch (IOException exception) {
            emitterRepository.deleteById(emitterId);
            emitter.completeWithError(exception);
            log.error("Failed to send data to client for emitter ID: {}. Error: {}", emitterId, exception.getMessage());
        }
    }

    private void sendToClient(SseEmitter emitter, String emitterId, Object data) {
        try {
            emitter.send(SseEmitter.event()
                .id(emitterId)
                .name("SSE")
                .data(data, MediaType.APPLICATION_JSON));
        } catch (IOException exception) {
            emitterRepository.deleteById(emitterId);
            emitter.completeWithError(exception);
            log.error("Failed to send data to client for emitter ID: {}. Error: {}", emitterId, exception.getMessage());
        }
    }

    @Transactional(readOnly = true)
    public List<NotificationResponse> getNotificationsByUserId(Long userId) {
        List<Notifications> notifications = notificationRepository.findByUserIdOrderByCreatedAtDesc(userId);
        return notifications.stream().map(NotificationResponse::fromEntity).toList();
    }

    @Transactional
    public void deleteNotificationById(Long notificationId, User user) {
        Notifications notifications = notificationRepository.findById(notificationId)
            .orElseThrow(() -> new BaseException(ErrorCode.NOTIFICATION_NOT_FOUND));

        if (!notifications.getUser().getId().equals(user.getId())) {
            throw new BaseException(ErrorCode.ACCESS_DENIED);
        }

        notificationRepository.deleteById(notifications.getId());
    }

    @Transactional
    public UpdateNotificationResponse updateNotificationReadStatus(
        Long notificationId, User user, UpdateNotificationRequest updateNotificationRequest) {
        Notifications notifications = notificationRepository.findById(notificationId)
            .orElseThrow(() -> new BaseException(ErrorCode.NOTIFICATION_NOT_FOUND));

        if (!notifications.getUser().getId().equals(user.getId())) {
            throw new BaseException(ErrorCode.ACCESS_DENIED);
        }

        notifications.updateNotificationsReadStatus(updateNotificationRequest.isRead());
        return UpdateNotificationResponse.fromEntity(notifications);
    }
}
```
</details>


<br/>

## 👨🏻‍🔧 그 외 활용한 기술들


### ⚠️ 예외 처리
- 예외가 발생할 때 나타나는 메세지, 에러코드의 역할 책임을 분리하여 코드를 구성
- [자세한 설명](https://github.com/DoDreamTeam/Backend/wiki/%ED%95%B5%EC%8B%AC-%EA%B8%B0%EC%88%A0-&-%EA%B8%B0%EC%88%A0%EC%A0%81-%EC%8B%9C%EB%8F%84#-%EC%98%88%EC%99%B8-%EC%B2%98%EB%A6%AC)

### 💻 code

<details>
<summary> BaseException.java </summary>

``` java
package com.dodream.common.exception;

import lombok.Getter;
import lombok.RequiredArgsConstructor;
import org.springframework.http.HttpStatus;

@Getter
@RequiredArgsConstructor
public class BaseException extends RuntimeException {

    public static final BaseException VALIDATION_FAILED = new BaseException(ErrorCode.VALIDATION_FAILED);
    public static final BaseException BOOK_CATEGORY_ERROR = new BaseException(ErrorCode.BOOK_CATEGORY_ERROR);
    public static final BaseException BOOK_CATEGORY_NOT_FOUND = new BaseException(ErrorCode.BOOK_CATEGORY_NOT_FOUND);
    public static final BaseException BOOK_SEARCH_NOT_FOUND = new BaseException(ErrorCode.BOOK_SEARCH_NOT_FOUND);
    public static final BaseException BOOK_NOT_FOUND = new BaseException(ErrorCode.BOOK_NOT_FOUND);
    public static final BaseException STUDY_CATEGORY_ERROR = new BaseException(ErrorCode.STUDY_CATEGORY_ERROR);
    public static final BaseException STUDY_CATEGORY_NOT_FOUND = new BaseException(ErrorCode.STUDY_CATEGORY_NOT_FOUND);
    public static final BaseException STUDY_SEARCH_NOT_FOUND = new BaseException(ErrorCode.STUDY_SEARCH_NOT_FOUND);
    public static final BaseException INTERNAL_SERVER_ERROR = new BaseException(ErrorCode.INTERNAL_SERVER_ERROR);
    public static final BaseException ACCESS_DENIED = new BaseException(ErrorCode.ACCESS_DENIED);
    public static final BaseException INVALID_TOKEN = new BaseException(ErrorCode.INVALID_TOKEN);
    public static final BaseException USER_NOT_FOUND = new BaseException(ErrorCode.USER_NOT_FOUND);
    public static final BaseException BOOK_ID_NOT_FOUND = new BaseException(ErrorCode.BOOK_ID_NOT_FOUND);
    public static final BaseException BOOK_COMMENT_NOT_FOUND = new BaseException(ErrorCode.BOOK_COMMENT_NOT_FOUND);
    public static final BaseException COMMENT_LIKE_NOT_FOUND = new BaseException(ErrorCode.COMMENT_LIKE_NOT_FOUND);
    public static final BaseException USER_ANSWER_NOT_FOUND = new BaseException(ErrorCode.USER_ANSWER_NOT_FOUND);
    public static final BaseException USER_ANSWER_EVALUATION_ERROR = new BaseException(ErrorCode.USER_ANSWER_EVALUATION_ERROR);
    public static final BaseException QUESTION_NOT_FOUND = new BaseException(ErrorCode.QUESTION_NOT_FOUND);
    public static final BaseException STUDY_USER_ANSWER_NOT_FOUND = new BaseException(ErrorCode.STUDY_USER_ANSWER_NOT_FOUND);
    public static final BaseException STUDY_NOT_FOUND = new BaseException(ErrorCode.STUDY_NOT_FOUND);
    public static final BaseException QUE_COMMENT_NOT_FOUND = new BaseException(ErrorCode.QUE_COMMENT_NOT_FOUND);
    public static final BaseException NOTICE_NOT_FOUND = new BaseException(ErrorCode.NOTICE_NOT_FOUND);
    public static final BaseException NOTICE_COMMENT_NOT_FOUND = new BaseException(ErrorCode.NOTICE_COMMENT_NOT_FOUND);
    public static final BaseException INVALID_EVALUATION = new BaseException(ErrorCode.INVALID_EVALUATION);
    public static final BaseException ANSWER_NOT_FOUND = new BaseException(ErrorCode.ANSWER_NOT_FOUND);
    public static final BaseException ALREADY_APPLIED_TO_STUDY = new BaseException(ErrorCode.ALREADY_APPLIED_TO_STUDY);
    public static final BaseException STUDY_MEMBER_NOT_FOUND = new BaseException(ErrorCode.STUDY_MEMBER_NOT_FOUND);
    public static final BaseException INVALID_CURRENT_LEADER = new BaseException(ErrorCode.INVALID_CURRENT_LEADER);
    public static final BaseException INVALID_NEW_LEADER = new BaseException(ErrorCode.INVALID_NEW_LEADER);
    public static final BaseException FILE_DELETE_FAILED = new BaseException(ErrorCode.FILE_DELETE_FAILED);
    public static final BaseException LEADER_NOT_FOUND = new BaseException(ErrorCode.LEADER_NOT_FOUND);
    public static final BaseException NOTIFICATION_NOT_FOUND = new BaseException(ErrorCode.NOTIFICATION_NOT_FOUND);
    public static final BaseException AUTHENTICATION_FAILED = new BaseException(ErrorCode.AUTHENTICATION_FAILED);

    private final ErrorCode errorCode;

    @Override
    public synchronized Throwable fillInStackTrace() {
        return this; // 스택 트레이스 생략
    }

    public HttpStatus getHttpStatus() {
        return errorCode.getHttpStatus();
    }
}
```
</details>

<details>
<summary> ErrorCode.java </summary>

``` java
package com.dodream.common.exception;

import lombok.Getter;
import lombok.RequiredArgsConstructor;
import org.springframework.http.HttpStatus;

@Getter
@RequiredArgsConstructor
public enum ErrorCode {

    /* 400 */
    VALIDATION_FAILED(HttpStatus.BAD_REQUEST, "VALIDATION_FAILED", "입력값 유효성 검사에 실패했습니다."),
    INVALID_TOKEN(HttpStatus.BAD_REQUEST, "INVALID_TOKEN", "유효하지 않은 토큰입니다."),
    BOOK_NOT_FOUND(HttpStatus.BAD_REQUEST, "BOOK_NOT_FOUND", "해당 id를 가진 문제집이 없습니다."),
    INVALID_EVALUATION(HttpStatus.BAD_REQUEST, "INVALID_EVALUATION", "유효하지 않은 평가입니다"),
    INVALID_CURRENT_LEADER(HttpStatus.BAD_REQUEST, "INVALID_CURRENT_LEADER", "INVALID_CURRENT_LEADER - 검증되지 않은 값입니다."),
    INVALID_NEW_LEADER(HttpStatus.BAD_REQUEST, "INVALID_NEW_LEADER", "INVALID_NEW_LEADER - 검증되지 않은 값입니다."),
    ALREADY_APPLIED_TO_STUDY(HttpStatus.BAD_REQUEST, "ALREADY_APPLIED_TO_STUDY", "이미 가입신청이 되었습니다."),
    ALREADY_STUDY_MEMBER(HttpStatus.BAD_REQUEST, "ALREADY_STUDY_MEMBER", "이미 해당 스터디 멤버입니다."),
    FILE_DELETE_FAILED(HttpStatus.BAD_REQUEST, "FILE_DELETE_FAILED", "파일 삭제에 실패했습니다."),

    /* 401 */
    AUTHENTICATION_FAILED(HttpStatus.BAD_REQUEST, "AUTHENTICATION_FAILED", "인증에 실패했습니다"),

    /* 403 */
    ACCESS_DENIED(HttpStatus.FORBIDDEN, "ACCESS_DENIED", "접근 권한이 없습니다."),

    /* 404 */
    BOOK_CATEGORY_ERROR(HttpStatus.NOT_FOUND, "BOOK_CATEGORY_ERROR", "해당 카테고리는 존재하지 않습니다"),
    BOOK_CATEGORY_NOT_FOUND(HttpStatus.NOT_FOUND, "BOOK_CATEGORY_NOT_FOUND", "해당 카테고리에 포함된 문제집이 없습니다."),
    BOOK_SEARCH_NOT_FOUND(HttpStatus.NOT_FOUND, "BOOK_SEARCH_NOT_FOUND", "검색어와 일치하는 문제집이 없습니다."),
    STUDY_CATEGORY_ERROR(HttpStatus.NOT_FOUND, "STUDY_CATEGORY_ERROR", "해당 카테고리는 존재하지 않습니다"),
    STUDY_CATEGORY_NOT_FOUND(HttpStatus.NOT_FOUND, "STUDY_CATEGORY_NOT_FOUND", "해당 카테고리에 포함된 스터디가 없습니다."),
    STUDY_SEARCH_NOT_FOUND(HttpStatus.NOT_FOUND, "STUDY_SEARCH_NOT_FOUND", "검색어와 일치하는 스터디가 없습니다."),
    USER_NOT_FOUND(HttpStatus.NOT_FOUND, "USER_NOT_FOUND", "사용자를 찿을 수 없습니다."),
    BOOK_ID_NOT_FOUND(HttpStatus.NOT_FOUND, "BOOK_ID_NOT_FOUND", "해당 id를 가진 문제집이 존재하지 않습니다."),
    BOOK_COMMENT_NOT_FOUND(HttpStatus.NOT_FOUND, "BOOK_COMMENT_NOT_FOUND", "댓글이 존재하지 않습니다"),
    COMMENT_LIKE_NOT_FOUND(HttpStatus.NOT_FOUND, "COMMENT_LIKE_NOT_FOUND", "좋아요 한 댓글이 존재하지 않습니다"),
    USER_ANSWER_EVALUATION_ERROR(HttpStatus.NOT_FOUND, "USER_ANSWER_EVALUATION_ERROR", "해당 평가는 존재하지 않습니다"),
    USER_ANSWER_NOT_FOUND(HttpStatus.NOT_FOUND, "USER_ANSWER_NOT_FOUND", "사용자가 푼 문제가 존재하지 않습니다"),
    QUESTION_NOT_FOUND(HttpStatus.NOT_FOUND, "QUESTION_NOT_FOUND", "해당 id를 가진 문제가 존재하지 않습니다."),
    STUDY_USER_ANSWER_NOT_FOUND(HttpStatus.NOT_FOUND, "STUDY_USER_ANSWER_NOT_FOUND",
        "스터디에 추가한 사용자 문제가 존재하지 않습니다"),
    NOTICE_COMMENT_NOT_FOUND(HttpStatus.NOT_FOUND, "NOTICE_COMMENT_NOT_FOUND", "공지사항 댓글이 존재하지 않습니다."),
    ANSWER_NOT_FOUND(HttpStatus.NOT_FOUND, "ANSWER_NOT_FOUND", "해당 id를 가진 답안이 존재하지 않습니다"),

    QUE_COMMENT_NOT_FOUND(HttpStatus.NOT_FOUND, "QUE_COMMENT_NOT_FOUND", "댓글이 존재하지 않습니다"),

    STUDY_NOT_FOUND(HttpStatus.NOT_FOUND, "STUDY_NOT_FOUND", "해당 id를 가진 스터디가 없습니다."),
    NOTICE_NOT_FOUND(HttpStatus.NOT_FOUND, "NOTICE_NOT_FOUND", "해당 id를 가진 공지사항이 없습니다."),
    STUDY_MEMBER_NOT_FOUND(HttpStatus.NOT_FOUND, "STUDY_MEMBER_NOT_FOUND", "해당 스터디 멤버를 찾을 수 없습니다."),

    LEADER_NOT_FOUND(HttpStatus.NOT_FOUND, "LEADER_NOT_FOUND", "스터디 방장을 찾을 수 없습니다"),
    NOTIFICATION_NOT_FOUND(HttpStatus.NOT_FOUND, "NOTIFICATION_NOT_FOUND", "해당 알림을 찾을 수 없습니다"),

    /* 500 */
    INTERNAL_SERVER_ERROR(HttpStatus.INTERNAL_SERVER_ERROR, "INTERNAL_SERVER_ERROR", "예상치 못한 서버 에러가 발생했습니다.");

    private final HttpStatus httpStatus;
    private final String code;
    private final String message;
}
```
</details>

<details>
<summary> ErrorController.java </summary>

``` java
package com.dodream.common.exception;

import com.dodream.common.response.ErrorResponse;
import java.util.ArrayList;
import java.util.List;
import lombok.extern.slf4j.Slf4j;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.validation.FieldError;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.ResponseStatus;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.bind.annotation.RestControllerAdvice;

@Slf4j
@RestControllerAdvice(annotations = RestController.class)
public class ErrorController {

    @ExceptionHandler(BaseException.class)
    protected ResponseEntity<ErrorResponse> handleBaseException(BaseException e) {
        return ResponseEntity
            .status(e.getHttpStatus())
            .body(ErrorResponse.from(e.getErrorCode()));
    }

    // @valid 에서 binding error 발생
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    @ExceptionHandler(MethodArgumentNotValidException.class)
    protected ErrorResponse handleMethodArgumentNotValidException(MethodArgumentNotValidException e) {
        List<String> params = new ArrayList<>();

        for (FieldError fieldError : e.getBindingResult().getFieldErrors()) {
            params.add(fieldError.getField() + ":" + fieldError.getDefaultMessage());
        }

        String errorMessage = String.join(", ", params);

        ErrorResponse response = ErrorResponse.from(ErrorCode.VALIDATION_FAILED);
        response.changeMessage(errorMessage);

        return response;
    }

    @ResponseStatus(HttpStatus.INTERNAL_SERVER_ERROR)
    @ExceptionHandler(RuntimeException.class)
    protected ErrorResponse handleRuntimeException(RuntimeException e) {
        log.error(e.getMessage());

        return ErrorResponse.from(ErrorCode.INTERNAL_SERVER_ERROR);
    }
}
```
</details>

<details>
<summary> ErrorResponse.java </summary>

``` java
package com.dodream.common.response;

import com.dodream.common.exception.ErrorCode;
import com.fasterxml.jackson.annotation.JsonProperty;
import lombok.AccessLevel;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Getter;
import lombok.NoArgsConstructor;

@Getter
@Builder
@AllArgsConstructor(access = AccessLevel.PRIVATE)
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class ErrorResponse {

    @JsonProperty("errorCode")
    private String code;

    @JsonProperty("errorMessage")
    private String message;

    public static ErrorResponse from(ErrorCode errorCode) {
        return ErrorResponse
            .builder()
            .code(errorCode.getCode())
            .message(errorCode.getMessage())
            .build();
    }

    public void changeMessage(String message) {
        this.message = message;
    }

}
```
</details>


<br/>

### 🧪 테스트 코드
- 각 기능들의 동작 여부를 확인하기 위해 테스트 코드를 작성하였습니다. 
- Given-When-Then 패턴을 활용하여 테스트 코드를 작성하였습니다.
- @DataJpaTest를 활용하여 JPA 기능만 로드하여 테스트를 진행하였습니다.
- 테스트 성공 상황 이외의 예외 상황을 고려한 테스트 코드를 작성하였습니다.
- when(), verify()를 사용하여 메소드 호출 여부를 검증하였습니다.

<br/>

**💻 Book Test code**
<details>
<summary> BookCommentLikeRepositoryTest.java </summary>

``` java
package com.dodream.book.repository;

import static org.junit.jupiter.api.Assertions.*;

import com.dodream.book.entity.Book;
import com.dodream.book.entity.BookComment;
import com.dodream.book.entity.BookCommentLike;
import com.dodream.common.enumtype.Category;
import com.dodream.user.entity.User;
import com.dodream.user.repository.UserRepository;
import java.time.LocalDateTime;
import java.util.List;
import java.util.Optional;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.jdbc.AutoConfigureTestDatabase;
import org.springframework.boot.test.autoconfigure.jdbc.AutoConfigureTestDatabase.Replace;
import org.springframework.boot.test.autoconfigure.orm.jpa.DataJpaTest;
import org.springframework.data.domain.PageRequest;

@DataJpaTest
@AutoConfigureTestDatabase(replace = Replace.NONE)
class BookCommentLikeRepositoryTest {

    @Autowired
    private BookCommentLikeRepository bookCommentLikeRepository;

    @Autowired
    private BookCommentRepository bookCommentRepository;

    @Autowired
    private UserRepository userRepository;

    @Autowired
    private BookRepository bookRepository;

    private User user;
    private Book book;
    private BookComment comment;

    @BeforeEach
    public void setUp() {
        // 테스트에 필요한 User와 Book을 생성 및 저장
        user = User.builder()
            .username("testUser")
            .provider("provider1")
            .providerId("1")
            .build();
        userRepository.save(user);

        book = Book.builder()
            .title("Test Book")
            .category(Category.CATEGORY_ETC)
            .secret(false)
            .user(user)
            .build();
        bookRepository.save(book);

        comment = BookComment.builder()
            .comment("comment 1")
            .user(user)
            .book(book)
            .createdAt(LocalDateTime.now().minusDays(1))
            .build();
        bookCommentRepository.save(comment);
    }

    @DisplayName("좋아요 수 카운트 테스트")
    @Test
    public void countByCommentIdAndIsDeletedFalseTest() {
        // given
        BookCommentLike like1 = BookCommentLike.builder()
            .user(user)
            .commentId(comment)
            .isDeleted(false)
            .build();
        BookCommentLike like2 = BookCommentLike.builder()
            .user(user)
            .commentId(comment)
            .isDeleted(false)
            .build();
        bookCommentLikeRepository.save(like1);
        bookCommentLikeRepository.save(like2);

        // when
        long count = bookCommentLikeRepository.countByCommentIdAndIsDeletedFalse(comment);

        // then
        assertEquals(2, count);
    }

    @DisplayName("좋아요 유저 ID로 찾기")
    @Test
    public void findByUserIdAndIsDeletedFalseOrderByCommentId_CreatedAtDescTest() {
        // given
        BookCommentLike like = BookCommentLike.builder()
            .user(user)
            .commentId(comment)
            .isDeleted(false)
            .build();
        bookCommentLikeRepository.save(like);

        // when
        List<BookCommentLike> likes = bookCommentLikeRepository.findByUserIdAndIsDeletedFalseOrderByCommentId_CreatedAtDesc(
            user.getId(), PageRequest.of(0, 10)).getContent();

        // then
        assertFalse(likes.isEmpty());
        assertEquals(1, likes.size());
        assertEquals(like.getId(), likes.get(0).getId());
    }

    @DisplayName("좋아요 조회 테스트")
    @Test
    public void findByUserAndCommentIdTest() {
        // given
        BookCommentLike like = BookCommentLike.builder()
            .user(user)
            .commentId(comment)
            .isDeleted(false)
            .build();
        bookCommentLikeRepository.save(like);

        // when
        Optional<BookCommentLike> foundLike = bookCommentLikeRepository.findByUserAndCommentId(user, comment);

        // then
        assertTrue(foundLike.isPresent());
        assertEquals(like.getId(), foundLike.get().getId());
    }

    @DisplayName("취소된 좋아요는 카운트하지 않는다")
    @Test
    public void countByCommentIdAndIsDeletedFalseShouldNotCountDeletedTest() {
        // given
        BookCommentLike like1 = BookCommentLike.builder()
            .user(user)
            .commentId(comment)
            .isDeleted(false)
            .build();
        BookCommentLike like2 = BookCommentLike.builder()
            .user(user)
            .commentId(comment)
            .isDeleted(true)
            .build();
        bookCommentLikeRepository.save(like1);
        bookCommentLikeRepository.save(like2);

        // when
        long count = bookCommentLikeRepository.countByCommentIdAndIsDeletedFalse(comment);

        // then
        assertEquals(1, count);
    }

    @DisplayName("좋아요 삭제 테스트")
    @Test
    public void deleteByCommentIdTest() {
        // given
        BookCommentLike like = BookCommentLike.builder()
            .user(user)
            .commentId(comment)
            .isDeleted(false)
            .build();
        bookCommentLikeRepository.save(like);

        // when
        bookCommentLikeRepository.deleteByCommentId(comment);

        // then
        long count = bookCommentLikeRepository.countByCommentIdAndIsDeletedFalse(comment);
        assertEquals(0, count); // 좋아요가 삭제되어야 하므로 카운트는 0이어야 함
    }
}
```
</details>

<details>
<summary> BookCommentRepositoryTest.java </summary>

``` java
package com.dodream.book.repository;

import static org.assertj.core.api.Assertions.assertThat;
import static org.junit.jupiter.api.Assertions.assertEquals;

import com.dodream.book.entity.Book;
import com.dodream.book.entity.BookComment;
import com.dodream.common.enumtype.Category;
import com.dodream.user.entity.User;
import com.dodream.user.repository.UserRepository;
import java.time.LocalDateTime;
import java.util.List;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.jdbc.AutoConfigureTestDatabase;
import org.springframework.boot.test.autoconfigure.jdbc.AutoConfigureTestDatabase.Replace;
import org.springframework.boot.test.autoconfigure.orm.jpa.DataJpaTest;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageRequest;

@DataJpaTest
@AutoConfigureTestDatabase(replace = Replace.NONE)
class BookCommentRepositoryTest {

    @Autowired
    private BookCommentRepository bookCommentRepository;

    @Autowired
    private BookRepository bookRepository;

    @Autowired
    private UserRepository userRepository;

    @DisplayName("문제집 ID로 최신순 댓글 조회")
    @Test
    public void findByBookIdOrderByCreatedAtDescTest() {
        // Given
        User user = User.builder()
            .username("testUser")
            .provider("provider1")
            .providerId("1")
            .build();
        userRepository.save(user);

        Book book = Book.builder()
            .title("Test Book")
            .user(user)
            .category(Category.CATEGORY_CS)
            .secret(false)
            .createdAt(LocalDateTime.now())
            .build();
        bookRepository.save(book);

        BookComment comment1 = BookComment.builder()
            .comment("First comment")
            .user(user)
            .book(book)
            .createdAt(LocalDateTime.now().minusDays(1)) // 1일 전
            .build();
        BookComment comment2 = BookComment.builder()
            .comment("Second comment")
            .user(user)
            .book(book)
            .createdAt(LocalDateTime.now()) // 현재 시간
            .build();
        bookCommentRepository.save(comment2); // 최신 댓글 먼저 저장
        bookCommentRepository.save(comment1); // 그 다음에 오래된 댓글 저장

        // When
        Page<BookComment> comments = bookCommentRepository.findByBookIdOrderByCreatedAtDesc(
            PageRequest.of(0, 5), book.getId());

        // Then
        assertThat(comments.getContent()).hasSize(2);
        assertThat(comments.getContent().get(0).getComment()).isEqualTo("Second comment");
        assertThat(comments.getContent().get(1).getComment()).isEqualTo("First comment");
    }

    @DisplayName("유저 ID로 댓글 조회")
    @Test
    public void findByUserIdOrderByCreatedAtDescTest() {
        // Given
        User user = User.builder()
            .username("testUser")
            .provider("provider1")
            .providerId("1")
            .build();
        userRepository.save(user);

        Book book = Book.builder()
            .title("Test Book")
            .user(user)
            .category(Category.CATEGORY_CS)
            .secret(false)
            .createdAt(LocalDateTime.now())
            .build();
        bookRepository.save(book);

        BookComment comment1 = BookComment.builder()
            .comment("Comment 1")
            .user(user)
            .book(book)
            .createdAt(LocalDateTime.now())
            .build();
        BookComment comment2 = BookComment.builder()
            .comment("Comment 2")
            .user(user)
            .book(book)
            .createdAt(LocalDateTime.now())
            .build();
        bookCommentRepository.save(comment1);
        bookCommentRepository.save(comment2);

        // When
        Page<BookComment> commentsPage = bookCommentRepository.findByUserIdOrderByCreatedAtDesc(user.getId(), PageRequest.of(0, 10));

        // Then
        assertThat(commentsPage.getContent()).hasSize(2);
        assertThat(commentsPage.getContent()).extracting("comment").containsExactlyInAnyOrder("Comment 1", "Comment 2");
    }

    @DisplayName("좋아요순 댓글 전체 조회")
    @Test
    public void findByBookIdOrderByLikeCountDescTest() {
        // Given
        User user = User.builder()
            .username("testUser")
            .provider("provider1")
            .providerId("1")
            .build();
        userRepository.save(user);

        Book book = Book.builder()
            .title("Test Book")
            .user(user)
            .category(Category.CATEGORY_CS)
            .secret(false)
            .createdAt(LocalDateTime.now())
            .build();
        bookRepository.save(book);

        BookComment comment1 = BookComment.builder()
            .comment("Comment with likes")
            .user(user)
            .book(book)
            .createdAt(LocalDateTime.now())
            .build();
        BookComment comment2 = BookComment.builder()
            .comment("Another comment")
            .user(user)
            .book(book)
            .createdAt(LocalDateTime.now())
            .build();
        bookCommentRepository.save(comment1);
        bookCommentRepository.save(comment2);

        // When
        Page<BookComment> comments = bookCommentRepository.findByBookIdOrderByLikeCountDesc(PageRequest.of(0, 10), book.getId());

        // Then
        assertThat(comments).isNotEmpty();
    }

    @DisplayName("문제집 ID로 댓글 삭제")
    @Test
    public void deleteByBookIdTest() {
        // Given
        User user = User.builder()
            .username("testUser")
            .provider("provider1")
            .providerId("1")
            .build();
        userRepository.save(user);

        Book book = Book.builder()
            .title("Test Book")
            .user(user)
            .category(Category.CATEGORY_CS)
            .secret(false)
            .createdAt(LocalDateTime.now())
            .build();
        bookRepository.save(book);

        BookComment comment1 = BookComment.builder()
            .comment("First comment")
            .user(user)
            .book(book)
            .createdAt(LocalDateTime.now())
            .build();
        BookComment comment2 = BookComment.builder()
            .comment("Second comment")
            .user(user)
            .book(book)
            .createdAt(LocalDateTime.now())
            .build();
        bookCommentRepository.save(comment1);
        bookCommentRepository.save(comment2);

        // When
        bookCommentRepository.deleteByBookId(book.getId());

        // Then
        List<BookComment> comments = bookCommentRepository.findByBookIdOrderByCreatedAtDesc(PageRequest.of(0, 5), book.getId()).getContent();
        assertThat(comments).isEmpty(); // 모든 댓글이 삭제되어야 함
    }
}
```
</details>

<details>
<summary> BookmarkRepositoryTest.java </summary>

``` java
package com.dodream.book.repository;

import static org.assertj.core.api.Assertions.assertThat;
import static org.junit.jupiter.api.Assertions.assertEquals;

import com.dodream.book.entity.Book;
import com.dodream.book.entity.Bookmark;
import com.dodream.common.enumtype.Category;
import com.dodream.user.entity.User;
import com.dodream.user.repository.UserRepository;
import java.util.Optional;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.jdbc.AutoConfigureTestDatabase;
import org.springframework.boot.test.autoconfigure.jdbc.AutoConfigureTestDatabase.Replace;
import org.springframework.boot.test.autoconfigure.orm.jpa.DataJpaTest;
import org.springframework.data.domain.PageRequest;

@DataJpaTest
@AutoConfigureTestDatabase(replace = Replace.NONE)
class BookmarkRepositoryTest {

    @Autowired
    private BookmarkRepository bookmarkRepository;

    @Autowired
    private UserRepository userRepository;

    @Autowired
    private BookRepository bookRepository;

    private User user;
    private Book book;

    @BeforeEach
    public void setUp() {
        // 테스트에 필요한 User와 Book을 생성 및 저장
        user = User.builder()
            .username("testUser")
            .provider("provider1")
            .providerId("1")
            .build();
        userRepository.save(user);

        book = Book.builder()
            .title("Test Book")
            .category(Category.CATEGORY_ETC)
            .secret(false)
            .user(user)
            .build();
        bookRepository.save(book);
    }

    @DisplayName("북마크 수 카운트 테스트")
    @Test
    public void countByBookAndIsDeletedFalseTest() {
        // given
        Bookmark bookmark1 = Bookmark.builder()
            .user(user)
            .book(book)
            .isDeleted(false)
            .build();
        Bookmark bookmark2 = Bookmark.builder()
            .user(user)
            .book(book)
            .isDeleted(false)
            .build();
        bookmarkRepository.save(bookmark1);
        bookmarkRepository.save(bookmark2);

        // when
        long count = bookmarkRepository.countByBookAndIsDeletedFalse(book);

        // then
        assertThat(count).isEqualTo(2);
    }

    @DisplayName("북마크 조회 테스트")
    @Test
    public void findByUserAndBookTest() {
        // given
        Bookmark bookmark = Bookmark.builder()
            .user(user)
            .book(book)
            .isDeleted(false)
            .build();
        bookmarkRepository.save(bookmark);

        // when
        Optional<Bookmark> foundBookmark = bookmarkRepository.findByUserAndBook(user, book);

        // then
        assertThat(foundBookmark).isPresent();
        assertThat(foundBookmark.get()).isEqualTo(bookmark);
    }

    @DisplayName("삭제된 북마크는 카운트되지 않아야 한다")
    @Test
    public void countByBookAndIsDeletedFalseShouldNotCountDeletedBookmarks() {
        // given
        Bookmark deletedBookmark = Bookmark.builder()
            .user(user)
            .book(book)
            .isDeleted(true)
            .build();
        bookmarkRepository.save(deletedBookmark);

        // when
        long count = bookmarkRepository.countByBookAndIsDeletedFalse(book);

        // then
        assertThat(count).isEqualTo(0);
    }

    @DisplayName("유저 북마크 목록 조회 테스트")
    @Test
    public void findByUserIdOrderByBookCreatedAtDescTest() {
        // given
        Bookmark bookmark1 = Bookmark.builder()
            .user(user)
            .book(book)
            .isDeleted(false)
            .build();
        Bookmark bookmark2 = Bookmark.builder()
            .user(user)
            .book(book)
            .isDeleted(false)
            .build();
        bookmarkRepository.save(bookmark1);
        bookmarkRepository.save(bookmark2);

        // when
        var bookmarksPage = bookmarkRepository.findByUserIdAndIsDeletedFalseOrderByBookCreatedAtDesc(user.getId(), PageRequest.of(0, 10));

        // then
        assertThat(bookmarksPage.getContent()).hasSize(2);
    }

    @DisplayName("문제집으로 북마크 삭제 테스트")
    @Test
    public void deleteByBookTest() {
        // given
        Bookmark bookmark1 = Bookmark.builder()
            .user(user)
            .book(book)
            .isDeleted(false)
            .build();
        Bookmark bookmark2 = Bookmark.builder()
            .user(user)
            .book(book)
            .isDeleted(false)
            .build();
        bookmarkRepository.save(bookmark1);
        bookmarkRepository.save(bookmark2);

        // when
        bookmarkRepository.deleteByBook(book);

        // then
        long count = bookmarkRepository.countByBookAndIsDeletedFalse(book);
        assertThat(count).isEqualTo(0); // 모든 북마크가 삭제되어야 함
    }
}
```
</details>

<details>
<summary> BookRepositoryTest.java </summary>

``` java
package com.dodream.book.repository;

import static org.assertj.core.api.Assertions.assertThat;
import static org.junit.jupiter.api.Assertions.*;

import com.dodream.book.entity.Book;
import com.dodream.common.enumtype.Category;
import com.dodream.user.entity.User;
import com.dodream.user.repository.UserRepository;
import jakarta.transaction.Transactional;
import java.time.LocalDateTime;
import java.util.List;
import java.util.Optional;
import org.assertj.core.api.Assertions;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.jdbc.AutoConfigureTestDatabase;
import org.springframework.boot.test.autoconfigure.jdbc.AutoConfigureTestDatabase.Replace;
import org.springframework.boot.test.autoconfigure.orm.jpa.DataJpaTest;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageRequest;
import org.springframework.data.domain.Sort;
import org.springframework.test.context.junit.jupiter.SpringExtension;

@ExtendWith(SpringExtension.class)
@DataJpaTest
@AutoConfigureTestDatabase(replace = Replace.NONE)
class BookRepositoryTest {

    @Autowired
    private BookRepository bookRepository;

    @Autowired
    private UserRepository userRepository;

    private User user;
    private List<Book> books;

    @BeforeEach
    public void setUp() {
        user = User.builder().username("hello").provider("provider1").providerId("1").build();
        userRepository.save(user); // 사용자 저장

        LocalDateTime now = LocalDateTime.now();

        books = List.of(
            Book.builder().title("Test Book1").user(user).category(Category.CATEGORY_CS)
                .secret(false).createdAt(now.minusDays(4)).build(), // 4일 전
            Book.builder().title("Test Book2").user(user).category(Category.CATEGORY_ETC)
                .secret(false).createdAt(now.minusDays(3)).build(), // 3일 전
            Book.builder().title("Test Book3").user(user).category(Category.CATEGORY_CS)
                .secret(false).createdAt(now.minusDays(2)).build(), // 2일 전
            Book.builder().title("Test Book4").user(user).category(Category.CATEGORY_CERT)
                .secret(false).createdAt(now.minusDays(1)).build(), // 1일 전
            Book.builder().title("Test Book5").user(user).category(Category.CATEGORY_ETC)
                .secret(true).createdAt(now).build(), // 오늘
            Book.builder().title("Test Book6").user(user).category(Category.CATEGORY_CERT)
                .secret(false).createdAt(now.plusDays(1)).build() // 내일
        );

        bookRepository.saveAll(books); // 모든 책 저장
    }

    @DisplayName("전체 문제집 최신순 조회 - 페이지네이션")
    @Test
    public void getAllBooksWithPaginationTest() {
        // given (사전 준비)
        PageRequest pageable = PageRequest.of(0, 3, Sort.by("createdAt").descending());

        // when
        Page<Book> resultBooks = bookRepository.findAllBySecretFalseOrderByCreatedAtDesc(pageable);

        // then
        assertThat(resultBooks).isNotNull();
        assertThat(resultBooks.getContent()).isNotEmpty();
        assertThat(resultBooks.getTotalElements()).isEqualTo(5); // 공개 문제집 5개
        assertThat(resultBooks.getTotalPages()).isEqualTo(2); // 2 페이지
        assertThat(resultBooks.getContent().size()).isEqualTo(3); // 첫 페이지는 3개
        assertThat(resultBooks.getContent().get(0).getTitle()).isEqualTo("Test Book6"); // 최신순 검증
    }

    @DisplayName("특정 카테고리별로 문제집 최신순 조회 - 페이지네이션")
    @Test
    public void getCategoryBooksWithPaginationTest() {
        // given (사전 준비)
        PageRequest pageable = PageRequest.of(0, 1, Sort.by("createdAt").descending());

        // when
        Page<Book> resultBooks = bookRepository.findAllByCategoryAndSecretFalseOrderByCreatedAtDesc(
            Category.CATEGORY_CS, pageable);

        // then
        assertThat(resultBooks).isNotNull();
        assertThat(resultBooks.getContent()).isNotEmpty();
        assertThat(resultBooks.getTotalElements()).isEqualTo(2); // 공개 문제집 2개
        assertThat(resultBooks.getContent().get(0).getTitle()).isEqualTo("Test Book3"); // 최신순 검증
        assertThat(resultBooks.getTotalPages()).isEqualTo(2); // 2 페이지
    }

    @DisplayName("문제집 제목으로 검색 - 페이지네이션")
    @Test
    public void searchByBookTitleWithPaginationTest() {
        // given (사전 준비)
        PageRequest pageable = PageRequest.of(0, 1, Sort.by("createdAt").descending());

        // when
        Page<Book> resultBooks = bookRepository.findAllByTitleContainingAndSecretFalseOrderByCreatedAtDesc(
            "Book", pageable);

        // then
        assertThat(resultBooks).isNotNull();
        assertThat(resultBooks.getContent()).isNotEmpty();
        assertThat(resultBooks.getContent().size()).isEqualTo(1); // 제목에 "Book"이 포함된 문제집 1개
    }

    @DisplayName("문제집 생성하기")
    @Test
    public void addBookTest() {
        // given (사전 준비)
        user = User.builder().username("hello").provider("provider1").providerId("1").build();
        userRepository.save(user); // 사용자 저장

        Book book = Book.builder()
            .title("add test book")
            .user(user)
            .category(Category.CATEGORY_CERT)
            .secret(false)
            .build();

        // when (테스트 진행할 범위)
        Book savedBook = bookRepository.save(book);

        // then (범위에 대한 결과 검증)
        assertThat(savedBook).isNotNull(); // null 이 아닌가?
        assertThat(savedBook.getId()).isNotNull();
        assertThat(savedBook.getTitle()).isEqualTo("add test book");
        assertThat(savedBook.getUser().getUsername()).isEqualTo("hello");
        assertThat(savedBook.getCategory()).isEqualTo(Category.CATEGORY_CERT);
    }

    @DisplayName("문제집 삭제하기")
    @Test
    public void deleteBookTest() {
        // given (사전 준비)
        Long bookId = 1L; // 존재하는 문제집 ID

        // when (테스트 진행할 범위)
        bookRepository.deleteById(bookId);

        // then (범위에 대한 결과 검증)
        Optional<Book> findBook = bookRepository.findById(bookId);
        assertThat(findBook).isNotPresent();
    }

}
```
</details>

<details>
<summary> QuestionRepositoryTest.java </summary>

``` java
package com.dodream.book.repository;

import static org.assertj.core.api.Assertions.assertThat;

import com.dodream.book.entity.Book;
import com.dodream.book.entity.Question;
import com.dodream.common.enumtype.Category;
import com.dodream.user.entity.User;
import com.dodream.user.repository.UserRepository;
import java.time.LocalDateTime;
import java.util.List;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.jdbc.AutoConfigureTestDatabase;
import org.springframework.boot.test.autoconfigure.jdbc.AutoConfigureTestDatabase.Replace;
import org.springframework.boot.test.autoconfigure.orm.jpa.DataJpaTest;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageRequest;
import org.springframework.data.domain.Pageable;
import org.springframework.test.context.junit.jupiter.SpringExtension;

@ExtendWith(SpringExtension.class)
@DataJpaTest
@AutoConfigureTestDatabase(replace = Replace.NONE)
class QuestionRepositoryTest {

    @Autowired
    private QuestionRepository questionRepository;

    @Autowired
    private BookRepository bookRepository;

    @Autowired
    private UserRepository userRepository;

    private Book book;

    @BeforeEach
    void setUp() {
        User user = User.builder().username("hello").provider("provider1").providerId("1").build();
        userRepository.save(user); // 사용자 저장

        book = Book
            .builder()
            .title("add test book")
            .user(user)
            .category(Category.CATEGORY_CERT)
            .secret(false)
            .build();
        bookRepository.save(book);
    }

    @DisplayName("최신순으로 전체 문제 조회 성공")
    @Test
    void findByBookIdOrderByCreatedAtDesc() {
        // Given: 샘플 Question 엔티티 생성 및 저장
        Question question1 = Question.builder()
            .question("Question 1")
            .modelAnswer("Answer 1")
            .book(book)
            .createdAt(LocalDateTime.now().minusDays(2))
            .build();
        Question question2 = Question.builder()
            .question("Question 2")
            .modelAnswer("Answer 2")
            .book(book)
            .createdAt(LocalDateTime.now())
            .build();
        questionRepository.save(question1);
        questionRepository.save(question2);

        Pageable pageable = PageRequest.of(0, 5); // 첫 페이지, 페이지당 5개

        // When: 지정한 bookId로 최신순으로 문제 조회
        Page<Question> questionPage = questionRepository.findByBookIdOrderByCreatedAtDesc(pageable, book.getId());

        // Then: 조회된 질문의 수 및 최신순 확인
        List<Question> questions = questionPage.getContent();
        assertThat(questions).hasSize(2);
        assertThat(questions.get(0).getQuestion()).isEqualTo("Question 2"); // 최신 질문
        assertThat(questions.get(1).getQuestion()).isEqualTo("Question 1"); // 이전 질문
    }

    @DisplayName("제목으로 문제 검색 성공")
    @Test
    void findByBookIdAndQuestionContaining() {
        // Given: 샘플 Question 엔티티 생성 및 저장
        Question question1 = Question.builder()
            .question("What is Question 1?")
            .modelAnswer("Answer 1")
            .book(book)
            .createdAt(LocalDateTime.now().minusDays(1))
            .build();
        Question question2 = Question.builder()
            .question("What is Question 2?")
            .modelAnswer("Answer 2")
            .book(book)
            .createdAt(LocalDateTime.now())
            .build();
        questionRepository.save(question1);
        questionRepository.save(question2);

        Pageable pageable = PageRequest.of(0, 5); // 첫 페이지, 페이지당 5개

        // When: 지정한 bookId로 제목에 특정 문자열이 포함된 문제 조회
        Page<Question> questionPage = questionRepository.findByBookIdAndQuestionContainingOrderByCreatedAtDesc(book.getId(), "Question", pageable);

        // Then: 조회된 질문의 수 및 내용 확인
        List<Question> questions = questionPage.getContent();
        assertThat(questions).hasSize(2); // 제목에 "Question"이 포함된 질문 2개
        assertThat(questions.get(0).getQuestion()).isEqualTo("What is Question 2?"); // 최신 질문
        assertThat(questions.get(1).getQuestion()).isEqualTo("What is Question 1?"); // 이전 질문
    }
}
```
</details>

<details>
<summary> UserAnswerRepositoryTest.java </summary>

``` java
package com.dodream.book.repository;

import static org.junit.jupiter.api.Assertions.*;

import com.dodream.book.entity.Book;
import com.dodream.book.entity.Question;
import com.dodream.book.entity.UserAnswer;
import com.dodream.book.enumtype.Evaluation;
import com.dodream.common.enumtype.Category;
import com.dodream.user.entity.User;
import com.dodream.user.repository.UserRepository;
import java.time.LocalDateTime;
import java.util.Arrays;
import java.util.List;
import java.util.Optional;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.jdbc.AutoConfigureTestDatabase;
import org.springframework.boot.test.autoconfigure.jdbc.AutoConfigureTestDatabase.Replace;
import org.springframework.boot.test.autoconfigure.orm.jpa.DataJpaTest;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageRequest;
import org.springframework.data.domain.Pageable;

@DataJpaTest
@AutoConfigureTestDatabase(replace = Replace.NONE)
class UserAnswerRepositoryTest {
    @Autowired
    private QuestionRepository questionRepository;

    @Autowired
    private BookRepository bookRepository;

    @Autowired
    private UserRepository userRepository;

    @Autowired
    private UserAnswerRepository userAnswerRepository;

    private Book book;
    private Question question;
    private User user; // 사용자 객체를 클래스 수준에서 선언

    @BeforeEach
    void setUp() {
        user = User.builder().username("hello").provider("provider1").providerId("1").build();
        user = userRepository.save(user); // 사용자 저장 후 객체를 다시 할당

        book = Book
            .builder()
            .title("add test book")
            .user(user)
            .category(Category.CATEGORY_CERT)
            .secret(false)
            .build();
        bookRepository.save(book);

        question = Question
            .builder()
            .question("test question?")
            .modelAnswer("answer")
            .build();
        questionRepository.save(question);
    }

    @DisplayName("사용자가 특정 질문에 대한 답변을 저장하고 조회할 수 있다.")
    @Test
    public void testFindByUserAndQuestion() {
        // given (사전 준비)
        UserAnswer userAnswer = UserAnswer.builder()
            .user(user)
            .question(question)
            .answer("test answer")
            .evaluation(Evaluation.EVALUATION_BEFORE)
            .build();
        userAnswerRepository.save(userAnswer); // 답변 저장

        // when (테스트 진행할 범위)
        Optional<UserAnswer> foundAnswer = userAnswerRepository.findByUserAndQuestion(user, question);

        // then (범위에 대한 결과 검증)
        assertTrue(foundAnswer.isPresent());
        assertEquals("test answer", foundAnswer.get().getAnswer());
    }

    @DisplayName("사용자가 특정 질문을 푼 기록을 조회할 수 있다.")
    @Test
    public void testFindByUserIdAndQuestionId() {
        // given (사전 준비)
        UserAnswer userAnswer = UserAnswer.builder()
            .user(user)
            .question(question)
            .answer("test answer")
            .evaluation(Evaluation.EVALUATION_SOSO)
            .build();
        userAnswerRepository.save(userAnswer); // 답변 저장

        // when (테스트 진행할 범위)
        UserAnswer foundAnswer = userAnswerRepository.findByUserIdAndQuestionId(user.getId(), question.getId());

        // then (범위에 대한 결과 검증)
        assertNotNull(foundAnswer);
        assertEquals(userAnswer.getAnswer(), foundAnswer.getAnswer());
    }

    @DisplayName("사용자가 푼 문제 목록을 페이지로 조회할 수 있다.")
    @Test
    public void testFindByUserIdOrderByCreatedAtDesc() {
        // given (사전 준비)
        UserAnswer userAnswer1 = UserAnswer.builder()
            .user(user)
            .question(question)
            .answer("first answer")
            .evaluation(Evaluation.EVALUATION_SOSO)
            .createdAt(LocalDateTime.now().minusDays(1)) // 1일 전
            .build();
        userAnswerRepository.save(userAnswer1); // 첫 번째 답변 저장

        UserAnswer userAnswer2 = UserAnswer.builder()
            .user(user)
            .question(question)
            .answer("second answer")
            .evaluation(Evaluation.EVALUATION_SOSO)
            .createdAt(LocalDateTime.now()) // 현재 시간
            .build();
        userAnswerRepository.save(userAnswer2); // 두 번째 답변 저장

        // when (테스트 진행할 범위)
        Pageable pageable = PageRequest.of(0, 10);
        Page<UserAnswer> answersPage = userAnswerRepository.findByUserIdOrderByCreatedAtDesc(user.getId(), pageable);

        // then (범위에 대한 결과 검증)
        assertFalse(answersPage.isEmpty());
        assertEquals(2, answersPage.getTotalElements());
        assertEquals("first answer", answersPage.getContent().get(0).getAnswer()); // 최근 답변이 첫 번째
    }

    @DisplayName("사용자가 특정 질문에 대한 평가별 문제 목록을 조회할 수 있다.")
    @Test
    public void testFindByUserIdAndEvaluationOrderByCreatedAtDesc() {
        // given (사전 준비)
        UserAnswer userAnswer1 = UserAnswer.builder()
            .user(user)
            .question(question)
            .answer("first answer")
            .evaluation(Evaluation.EVALUATION_BEFORE)
            .build();
        userAnswerRepository.save(userAnswer1); // 첫 번째 답변 저장

        UserAnswer userAnswer2 = UserAnswer.builder()
            .user(user)
            .question(question)
            .answer("second answer")
            .evaluation(Evaluation.EVALUATION_SOSO)
            .build();
        userAnswerRepository.save(userAnswer2); // 두 번째 답변 저장

        // when (테스트 진행할 범위)
        Pageable pageable = PageRequest.of(0, 10);
        Page<UserAnswer> answersPage = userAnswerRepository.findByUserIdAndEvaluationOrderByCreatedAtDesc(user.getId(), Evaluation.EVALUATION_BEFORE, pageable);

        // then (범위에 대한 결과 검증)
        assertFalse(answersPage.isEmpty());
        assertEquals(1, answersPage.getTotalElements());
        assertEquals("first answer", answersPage.getContent().get(0).getAnswer()); // 평가가 EVALUATION_BEFORE인 답변이 조회되어야 함
    }

    @DisplayName("사용자가 특정 질문의 답변을 삭제할 수 있다.")
    @Test
    public void testDeleteByQuestionId() {
        // given (사전 준비)
        UserAnswer userAnswer = UserAnswer.builder()
            .user(user)
            .question(question)
            .answer("test answer")
            .evaluation(Evaluation.EVALUATION_SOSO)
            .build();
        userAnswerRepository.save(userAnswer); // 답변 저장

        // when (테스트 진행할 범위)
        userAnswerRepository.deleteByQuestionId(question.getId());

        // then (범위에 대한 결과 검증)
        Optional<UserAnswer> foundAnswer = userAnswerRepository.findByUserAndQuestion(user, question);
        assertFalse(foundAnswer.isPresent()); // 답변이 삭제되었으므로 조회할 수 없어야 함
    }

    @DisplayName("사용자가 푼 문제의 평가 목록을 조회할 수 있다.")
    @Test
    public void testFindByUserIdAndQuestionIdIn() {
        // given (사전 준비)
        Question question2 = Question.builder()
            .question("second question?")
            .modelAnswer("answer2")
            .build();
        questionRepository.save(question2);

        UserAnswer userAnswer1 = UserAnswer.builder()
            .user(user)
            .question(question)
            .answer("first answer")
            .evaluation(Evaluation.EVALUATION_SOSO)
            .build();
        userAnswerRepository.save(userAnswer1); // 첫 번째 답변 저장

        UserAnswer userAnswer2 = UserAnswer.builder()
            .user(user)
            .question(question2)
            .answer("second answer")
            .evaluation(Evaluation.EVALUATION_SOSO)
            .build();
        userAnswerRepository.save(userAnswer2); // 두 번째 답변 저장

        List<Long> questionIds = Arrays.asList(question.getId(), question2.getId());

        // when (테스트 진행할 범위)
        List<UserAnswer> answers = userAnswerRepository.findByUserIdAndQuestionIdIn(user.getId(), questionIds);

        // then (범위에 대한 결과 검증)
        assertEquals(2, answers.size()); // 두 개의 질문에 대한 답변이 조회되어야 함
    }
}
```
</details>

<details>
<summary> UserBookRepositoryTest.java </summary>

``` java
package com.dodream.book.repository;

import static org.junit.jupiter.api.Assertions.*;

import com.dodream.book.entity.Book;
import com.dodream.book.entity.Question;
import com.dodream.book.entity.UserAnswer;
import com.dodream.book.enumtype.Evaluation;
import com.dodream.common.enumtype.Category;
import com.dodream.user.entity.User;
import com.dodream.user.repository.UserRepository;
import java.time.LocalDateTime;
import java.util.Optional;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.jdbc.AutoConfigureTestDatabase;
import org.springframework.boot.test.autoconfigure.jdbc.AutoConfigureTestDatabase.Replace;
import org.springframework.boot.test.autoconfigure.orm.jpa.DataJpaTest;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageRequest;
import org.springframework.data.domain.Pageable;

@DataJpaTest
@AutoConfigureTestDatabase(replace = Replace.NONE)
class UserBookRepositoryTest {

    @Autowired
    private QuestionRepository questionRepository;

    @Autowired
    private BookRepository bookRepository;

    @Autowired
    private UserRepository userRepository;

    @Autowired
    private UserAnswerRepository userAnswerRepository;

    private Book book;
    private Question question;
    private User user; // 사용자 객체를 클래스 수준에서 선언

    @BeforeEach
    void setUp() {
        user = User.builder().username("hello").provider("provider1").providerId("1").build();
        user = userRepository.save(user); // 사용자 저장 후 객체를 다시 할당

        book = Book
            .builder()
            .title("add test book")
            .user(user)
            .category(Category.CATEGORY_CERT)
            .secret(false)
            .build();
        bookRepository.save(book);

        question = Question
            .builder()
            .question("test question?")
            .modelAnswer("answer")
            .build();
        questionRepository.save(question);
    }

    @DisplayName("사용자가 특정 질문에 대한 답변을 저장하고 조회할 수 있다.")
    @Test
    public void testFindByUserAndQuestion() {
        // given (사전 준비)
        UserAnswer userAnswer = UserAnswer.builder()
            .user(user)
            .question(question)
            .answer("test answer")
            .evaluation(Evaluation.EVALUATION_BEFORE)
            .build();
        userAnswerRepository.save(userAnswer); // 답변 저장

        // when (테스트 진행할 범위)
        Optional<UserAnswer> foundAnswer = userAnswerRepository.findByUserAndQuestion(user, question);

        // then (범위에 대한 결과 검증)
        assertTrue(foundAnswer.isPresent());
        assertEquals("test answer", foundAnswer.get().getAnswer());
    }

    @DisplayName("사용자가 특정 질문을 푼 기록을 조회할 수 있다.")
    @Test
    public void testFindByUserIdAndQuestionId() {
        // given (사전 준비)
        UserAnswer userAnswer = UserAnswer.builder()
            .user(user)
            .question(question)
            .answer("test answer")
            .evaluation(Evaluation.EVALUATION_SOSO)
            .build();
        userAnswerRepository.save(userAnswer); // 답변 저장

        // when (테스트 진행할 범위)
        UserAnswer foundAnswer = userAnswerRepository.findByUserIdAndQuestionId(user.getId(), question.getId());

        // then (범위에 대한 결과 검증)
        assertNotNull(foundAnswer);
        assertEquals(userAnswer.getAnswer(), foundAnswer.getAnswer());
    }

    @DisplayName("사용자가 푼 문제 목록을 페이지로 조회할 수 있다.")
    @Test
    public void testFindByUserIdOrderByCreatedAtDesc() {
        // given (사전 준비)
        UserAnswer userAnswer1 = UserAnswer.builder()
            .user(user)
            .question(question)
            .answer("first answer")
            .evaluation(Evaluation.EVALUATION_SOSO)
            .createdAt(LocalDateTime.now().minusDays(1)) // 1일 전
            .build();
        userAnswerRepository.save(userAnswer1); // 첫 번째 답변 저장

        UserAnswer userAnswer2 = UserAnswer.builder()
            .user(user)
            .question(question)
            .answer("second answer")
            .evaluation(Evaluation.EVALUATION_SOSO)
            .createdAt(LocalDateTime.now()) // 현재 시간
            .build();
        userAnswerRepository.save(userAnswer2); // 두 번째 답변 저장

        // when (테스트 진행할 범위)
        Pageable pageable = PageRequest.of(0, 10);
        Page<UserAnswer> answersPage = userAnswerRepository.findByUserIdOrderByCreatedAtDesc(user.getId(), pageable);

        // then (범위에 대한 결과 검증)
        assertFalse(answersPage.isEmpty());
        assertEquals(2, answersPage.getTotalElements());
        assertEquals("first answer", answersPage.getContent().get(0).getAnswer()); // 최근 답변이 첫 번째
    }
}
```
</details>

<br/>

<details>
<summary> BookCommentLikeServiceTest.java </summary>

``` java
package com.dodream.book.service;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertFalse;
import static org.junit.jupiter.api.Assertions.assertNotNull;
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.junit.jupiter.api.Assertions.assertTrue;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.never;
import static org.mockito.Mockito.times;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;

import com.dodream.book.domain.BookCommentLikeResponse;
import com.dodream.book.entity.BookComment;
import com.dodream.book.entity.BookCommentLike;
import com.dodream.book.repository.BookCommentLikeRepository;
import com.dodream.book.repository.BookCommentRepository;
import com.dodream.common.exception.BaseException;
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
public class BookCommentLikeServiceTest {

    @InjectMocks
    private BookCommentLikeServiceImpl bookCommentLikeService;

    @Mock
    private BookCommentLikeRepository bookCommentLikeRepository;

    @Mock
    private BookCommentRepository bookCommentRepository;

    private User user;
    private BookComment comment;

    @BeforeEach
    public void setUp() {
        user = User.builder().id(1L).username("testUser").build();
        comment = BookComment.builder().id(1L).build();
    }

    @DisplayName("좋아요 없을 때 좋아요 생성")
    @Test
    public void testCreateCommentLike() {
        // given (사전 준비)
        when(bookCommentRepository.findById(comment.getId())).thenReturn(Optional.of(comment));
        when(bookCommentLikeRepository.findByUserAndCommentId(user, comment)).thenReturn(Optional.empty());

        // when (테스트 진행할 범위)
        BookCommentLikeResponse response = bookCommentLikeService.toggleCommentLike(user, comment.getId());

        // then (범위에 대한 결과 검증)
        assertNotNull(response);
        assertFalse(response.isDeleted());
        assertEquals(user.getId(), response.getUserId());
        assertEquals(comment.getId(), response.getCommentId());

        verify(bookCommentLikeRepository, times(1)).save(any(BookCommentLike.class));
    }

    @DisplayName("좋아요 있을 때 좋아요 토글(생성/취소)")
    @Test
    public void testToggleCommentLike() {
        // given (사전 준비)
        BookCommentLike existingLike = BookCommentLike.builder().id(1L).user(user).commentId(comment).isDeleted(false).build();
        when(bookCommentRepository.findById(comment.getId())).thenReturn(Optional.of(comment));
        when(bookCommentLikeRepository.findByUserAndCommentId(user, comment)).thenReturn(Optional.of(existingLike));

        // when (테스트 진행할 범위)
        BookCommentLikeResponse response = bookCommentLikeService.toggleCommentLike(user, comment.getId());

        // then (범위에 대한 결과 검증)
        assertNotNull(response);
        assertTrue(response.isDeleted());
        assertEquals(existingLike.getId(), response.getId());
        assertEquals(user.getId(), response.getUserId());
        assertEquals(comment.getId(), response.getCommentId());

        verify(bookCommentLikeRepository, times(1)).save(any(BookCommentLike.class));
    }

    @DisplayName("존재하지 않는 댓글에 좋아요를 생성할 때")
    @Test
    public void testLikeNonExistentComment() {
        // given (사전 준비)
        when(bookCommentRepository.findById(comment.getId())).thenReturn(Optional.empty());

        // when / then (예외 발생 검증)
        assertThrows(
            BaseException.class, () -> bookCommentLikeService.toggleCommentLike(user, comment.getId()));
        verify(bookCommentLikeRepository, never()).save(any(BookCommentLike.class));
    }
}
```
</details>

<details>
<summary> BookCommentServiceTest.java </summary>

``` java
package com.dodream.book.service;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.ArgumentMatchers.*;
import static org.mockito.Mockito.*;

import com.dodream.book.domain.BookCommentRequest;
import com.dodream.book.domain.BookCommentResponse;
import com.dodream.book.domain.BookCommentUpdateRequest;
import com.dodream.book.domain.BookCommentUpdateResponse;
import com.dodream.book.entity.Book;
import com.dodream.book.entity.BookComment;
import com.dodream.book.repository.BookCommentLikeRepository;
import com.dodream.book.repository.BookCommentRepository;
import com.dodream.book.repository.BookRepository;
import com.dodream.common.enumtype.Category;
import com.dodream.common.exception.BaseException;
import com.dodream.common.exception.ErrorCode;
import com.dodream.user.entity.User;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageImpl;
import org.springframework.data.domain.PageRequest;
import org.springframework.data.domain.Pageable;

import java.time.LocalDateTime;
import java.util.Arrays;
import java.util.Optional;

@ExtendWith(MockitoExtension.class)
class BookCommentServiceTest {

    @InjectMocks
    private BookCommentServiceImpl bookCommentService;

    @Mock
    private BookCommentRepository bookCommentRepository;

    @Mock
    private BookCommentLikeRepository bookCommentLikeRepository;

    @Mock
    private BookRepository bookRepository;

    private User user;
    private Book book;

    @BeforeEach
    void setUp() {
        user = User.builder()
            .id(1L)
            .username("testUser")
            .build();

        book = Book.builder()
            .id(1L)
            .title("Test Book")
            .user(user)
            .category(Category.CATEGORY_CS)
            .secret(false)
            .createdAt(LocalDateTime.now().minusDays(1))
            .build();
    }

    @DisplayName("문제집 전체 댓글 조회 성공")
    @Test
    void getCommentList_ShouldReturnPageOfBookCommentResponse() {
        // Given
        BookComment comment1 = BookComment.builder()
            .id(1L)
            .comment("comment 1")
            .user(user)
            .book(book)
            .createdAt(LocalDateTime.now().minusDays(2))
            .build();

        BookComment comment2 = BookComment.builder()
            .id(2L)
            .comment("comment 2")
            .user(user)
            .book(book)
            .createdAt(LocalDateTime.now())
            .build();

        // Mocking the repository responses
        when(bookRepository.existsById(book.getId())).thenReturn(true);
        when(bookCommentRepository.findByBookIdOrderByCreatedAtDesc(any(Pageable.class), eq(book.getId())))
            .thenReturn(new PageImpl<>(Arrays.asList(comment1, comment2))); // Ensure both comments are returned
        when(bookCommentLikeRepository.countByCommentIdAndIsDeletedFalse(comment1)).thenReturn(5L);
        when(bookCommentLikeRepository.countByCommentIdAndIsDeletedFalse(comment2)).thenReturn(10L);

        Pageable pageable = PageRequest.of(0, 5);
        boolean isSortByLikes = false;

        // When
        Page<BookCommentResponse> commentsPage = bookCommentService.getCommentList(pageable, book.getId(), isSortByLikes, user);

        // Then
        assertEquals(2, commentsPage.getTotalElements()); // Check total number of elements
        assertEquals(2, commentsPage.getContent().size()); // Check content size
        assertEquals(comment1.getId(), commentsPage.getContent().get(0).getId()); // Ensure the comments are sorted correctly
        assertEquals(comment2.getId(), commentsPage.getContent().get(1).getId());
    }

    @DisplayName("문제집 ID가 존재하지 않을 때")
    @Test
    void getCommentList_ShouldThrowBaseException_WhenBookIdNotFound() {
        // Given
        Long nonExistentBookId = 999L;
        when(bookRepository.existsById(nonExistentBookId)).thenReturn(false);

        // When & Then
        BaseException exception = assertThrows(BaseException.class, () -> {
            bookCommentService.getCommentList(PageRequest.of(0, 5), nonExistentBookId, false, user);
        });

        assertEquals(ErrorCode.BOOK_ID_NOT_FOUND, exception.getErrorCode());
    }

//    @DisplayName("문제집에 댓글 생성 성공")
//    @Test
//    void addComment_ShouldReturnBookCommentResponse() {
//        // Given
//        BookCommentRequest commentRequest = new BookCommentRequest();
//        commentRequest.setComment("This is a comment.");
//
//        when(bookRepository.findById(book.getId())).thenReturn(Optional.of(book));
//        when(bookCommentRepository.save(any(BookComment.class))).thenAnswer(invocation -> invocation.getArgument(0));
//
//        // When
//        BookCommentResponse response = bookCommentService.addComment(book.getId(), user, commentRequest);
//
//        // Then
//        assertEquals("This is a comment.", response.getComment());
//        assertEquals("testUser", response.getUsername());
//        assertEquals(book.getId(), response.getBookId());
//        assertEquals(0L, response.getLikeCount());
//    }

    @DisplayName("존재하지 않는 문제집에 댓글 추가 시 예외 발생")
    @Test
    void addComment_WhenBookNotFound_ShouldThrowException() {
        // Given
        BookCommentRequest commentRequest = new BookCommentRequest();
        commentRequest.setComment("This is a comment.");

        when(bookRepository.findById(book.getId())).thenReturn(Optional.empty());

        // When & Then
        BaseException exception = assertThrows(BaseException.class, () ->
            bookCommentService.addComment(book.getId(), user, commentRequest));

        assertEquals(ErrorCode.BOOK_NOT_FOUND, exception.getErrorCode());
    }

    @DisplayName("문제집 댓글 수정 성공")
    @Test
    void updateComment_ShouldReturnUpdatedResponse() {
        // Given
        BookComment existingComment = BookComment.builder()
            .id(1L)
            .comment("Existing comment")
            .user(user)
            .book(book)
            .createdAt(LocalDateTime.now())
            .build();

        BookCommentUpdateRequest updateRequest = new BookCommentUpdateRequest();
        updateRequest.setComment("Updated comment");

        when(bookCommentRepository.findById(anyLong())).thenReturn(Optional.of(existingComment));

        // When
        BookCommentUpdateResponse response = bookCommentService.updateComment(1L, user, updateRequest);

        // Then
        assertEquals("Updated comment", response.getComment());
        assertEquals("Updated comment", existingComment.getComment()); // Ensure the comment is updated
        verify(bookCommentRepository).findById(1L);
    }

    @DisplayName("댓글 수정 시 댓글이 존재하지 않을 때 예외 발생")
    @Test
    void updateComment_WhenCommentNotFound_ShouldThrowException() {
        // Given
        BookCommentUpdateRequest updateRequest = new BookCommentUpdateRequest();
        updateRequest.setComment("Updated comment");

        when(bookCommentRepository.findById(anyLong())).thenReturn(Optional.empty());

        // When & Then
        BaseException exception = assertThrows(BaseException.class, () -> {
            bookCommentService.updateComment(1L, user, updateRequest);
        });

        assertEquals(ErrorCode.BOOK_COMMENT_NOT_FOUND, exception.getErrorCode());
    }

    @DisplayName("댓글 수정 시 작성자가 다를 때 예외 발생")
    @Test
    void updateComment_WhenUserIsNotAuthor_ShouldThrowException() {
        // Given
        User differentUser = User.builder().id(2L).username("differentUser").build();
        BookComment existingComment = BookComment.builder()
            .id(1L)
            .comment("Existing comment")
            .user(differentUser)
            .book(book)
            .createdAt(LocalDateTime.now())
            .build();

        BookCommentUpdateRequest updateRequest = new BookCommentUpdateRequest();
        updateRequest.setComment("Updated comment");

        when(bookCommentRepository.findById(anyLong())).thenReturn(Optional.of(existingComment));

        // When & Then
        BaseException exception = assertThrows(BaseException.class, () -> {
            bookCommentService.updateComment(1L, user, updateRequest);
        });

        assertEquals(ErrorCode.ACCESS_DENIED, exception.getErrorCode());
    }

    @DisplayName("문제집 댓글 삭제 성공")
    @Test
    void deleteComment_ShouldSucceed() {
        // Given
        BookComment existingComment = BookComment.builder()
            .id(1L)
            .comment("Existing comment")
            .user(user)
            .book(book)
            .createdAt(LocalDateTime.now())
            .build();

        when(bookCommentRepository.findById(anyLong())).thenReturn(Optional.of(existingComment));

        // When
        bookCommentService.deleteComment(1L, user);

        // Then
        verify(bookCommentRepository).delete(existingComment);
    }

    @DisplayName("댓글 삭제 시 존재하지 않을 때 예외 발생")
    @Test
    void deleteComment_WhenCommentNotFound_ShouldThrowException() {
        // Given
        when(bookCommentRepository.findById(anyLong())).thenReturn(Optional.empty());

        // When & Then
        BaseException exception = assertThrows(BaseException.class, () -> {
            bookCommentService.deleteComment(1L, user);
        });

        assertEquals(ErrorCode.BOOK_COMMENT_NOT_FOUND, exception.getErrorCode());
    }
}
```
</details>

<details>
<summary> BookmarkServiceTest.java </summary>

``` java
package com.dodream.book.service;

import static org.assertj.core.api.Assertions.assertThat;
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.when;

import com.dodream.book.domain.BookmarkResponse;
import com.dodream.book.entity.Book;
import com.dodream.book.entity.Bookmark;
import com.dodream.book.repository.BookRepository;
import com.dodream.book.repository.BookmarkRepository;
import com.dodream.common.exception.BaseException;
import com.dodream.common.exception.ErrorCode;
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
class BookmarkServiceTest {

    @InjectMocks
    private BookmarkServiceImpl bookmarkService;

    @Mock
    private BookmarkRepository bookmarkRepository;

    @Mock
    private BookRepository bookRepository;

    private User user;
    private Book book;

    @BeforeEach
    void setUp() {
        user = User.builder()
            .id(1L)
            .username("testUser")
            .provider("provider1")
            .providerId("1")
            .build();
        book = Book.builder()
            .id(1L)
            .title("Test Book")
            .build();
    }

    @DisplayName("북마크 없을 때, 새로운 북마크 생성")
    @Test
    public void testCreateBookmark() {
        // given (사전 준비)
        when(bookRepository.findById(1L)).thenReturn(Optional.of(book));
        when(bookmarkRepository.findByUserAndBook(user, book)).thenReturn(Optional.empty());
        when(bookmarkRepository.save(any(Bookmark.class))).thenAnswer(invocation -> invocation.getArgument(0));

        // when (테스트 진행할 범위)
        BookmarkResponse response = bookmarkService.toggleBookmark(user, 1L);

        // then (범위에 대한 결과 검증)
        assertThat(response).isNotNull();
        assertThat(response.getUserId()).isEqualTo(user.getId());
        assertThat(response.getBookId()).isEqualTo(book.getId());
        assertThat(response.isDeleted()).isFalse(); // 기본값이 false인지 확인
    }

    @DisplayName("북마크 있을 때, 북마크 토글")
    @Test
    public void testToggleBookmark() {
        // given (사전 준비)
        Bookmark existingBookmark = Bookmark.builder()
            .id(1L)
            .user(user)
            .book(book)
            .isDeleted(false) // 기존 북마크는 삭제되지 않은 상태
            .build();

        when(bookRepository.findById(1L)).thenReturn(Optional.of(book));
        when(bookmarkRepository.findByUserAndBook(user, book)).thenReturn(Optional.of(existingBookmark));
        when(bookmarkRepository.save(any(Bookmark.class))).thenAnswer(invocation -> invocation.getArgument(0));

        // when (테스트 진행할 범위)
        BookmarkResponse response = bookmarkService.toggleBookmark(user, 1L);

        // then (범위에 대한 결과 검증)
        assertThat(response).isNotNull();
        assertThat(response.getUserId()).isEqualTo(user.getId());
        assertThat(response.getBookId()).isEqualTo(book.getId());
        assertThat(response.isDeleted()).isTrue(); // 삭제된 상태로 변경되었는지 확인
    }

    @DisplayName("존재하지 않는 책에 대한 북마크 시도")
    @Test
    public void testBookmarkNonExistentBook() {
        // given (사전 준비)
        when(bookRepository.findById(1L)).thenReturn(Optional.empty());

        // when & then (테스트 진행 및 결과 검증)
        BaseException exception = assertThrows(BaseException.class, () -> bookmarkService.toggleBookmark(user, 1L));
        assertThat(exception.getErrorCode()).isEqualTo(ErrorCode.BOOK_NOT_FOUND);
    }
}
```
</details>

<details>
<summary> BookServiceTest.java </summary>

``` java
package com.dodream.book.service;

import static org.assertj.core.api.Assertions.assertThat;
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;

import com.dodream.book.domain.BookRequest;
import com.dodream.book.domain.BookResponse;
import com.dodream.book.domain.BookUpdateRequest;
import com.dodream.book.domain.BookUpdateResponse;
import com.dodream.book.entity.Book;
import com.dodream.book.repository.BookCommentRepository;
import com.dodream.book.repository.BookRepository;
import com.dodream.book.repository.BookmarkRepository;
import com.dodream.common.enumtype.Category;
import com.dodream.common.exception.BaseException;
import com.dodream.common.exception.ErrorCode;
import com.dodream.user.entity.User;
import com.dodream.user.repository.UserRepository;
import java.time.LocalDateTime;
import java.util.Collections;
import java.util.List;
import java.util.Optional;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageImpl;
import org.springframework.data.domain.PageRequest;
import org.springframework.data.domain.Pageable;
import org.springframework.data.domain.Sort;

@ExtendWith(MockitoExtension.class)
class BookServiceTest {

    @Mock
    private BookRepository bookRepository;

    @Mock
    private BookmarkRepository bookmarkRepository;

    @InjectMocks
    private BookServiceImpl bookService;

    @Mock
    private BookCommentRepository bookCommentRepository;

    private User user;
    private BookRequest bookRequest;
    private Pageable pageable;

    @BeforeEach
    void setUp() {
        user = User.builder().id(1L).username("testuser").provider("provider1").providerId("1").build();
        bookRequest = new BookRequest();
        bookRequest.setTitle("Sample Book");
        bookRequest.setCategory(Category.CATEGORY_CS);
        bookRequest.setSecret(false);

        // Pageable 설정
        pageable = PageRequest.of(0, 12, Sort.by("createdAt").descending());
    }

    @DisplayName("문제집 조회 성공")
    @Test
    void testGetBooks() {
        // given
        Book book = Book.builder()
            .id(1L)
            .title("Sample Book")
            .user(user)
            .category(Category.CATEGORY_CS)
            .secret(false)
            .build();

        when(bookRepository.findAllBySecretFalseOrderByCreatedAtDesc(pageable))
            .thenReturn(new PageImpl<>(Collections.singletonList(book)));

        // when
        Page<BookResponse> responses = bookService.getBooks(null, pageable, false, user);

        // then
        assertThat(responses).isNotNull();
        assertThat(responses.getContent()).hasSize(1);
        assertThat(responses.getContent().get(0).getTitle()).isEqualTo("Sample Book");
    }

    @DisplayName("카테고리별 문제집 조회 성공")
    @Test
    void testGetBooksByCategory() {
        // given
        Book book = Book.builder()
            .id(1L)
            .title("Sample Book")
            .user(user)
            .category(Category.CATEGORY_CS)
            .secret(false)
            .build();

        when(bookRepository.findAllByCategoryAndSecretFalseOrderByCreatedAtDesc(Category.CATEGORY_CS, pageable))
            .thenReturn(new PageImpl<>(Collections.singletonList(book)));

        // when
        Page<BookResponse> responses = bookService.getBooks("CATEGORY_CS", pageable, false, user); // call the correct method here

        // then
        assertThat(responses).isNotNull();
        assertThat(responses.getContent()).hasSize(1);
        assertThat(responses.getContent().get(0).getTitle()).isEqualTo("Sample Book");
    }


    @DisplayName("문제집 제목으로 검색 성공")
    @Test
    void testSearchBooksByKeyword() {
        // given
        Book book = Book.builder()
            .id(1L)
            .title("Sample Book")
            .user(user)
            .category(Category.CATEGORY_CS)
            .secret(false)
            .build();

        when(bookRepository.findAllByTitleContainingAndSecretFalseOrderByCreatedAtDesc("Sample", pageable))
            .thenReturn(new PageImpl<>(Collections.singletonList(book)));

        // when
        Page<BookResponse> responses = bookService.searchBooksByKeyword("Sample", pageable, user); // user를 인자로 넘김

        // then
        assertThat(responses).isNotNull();
        assertThat(responses.getContent()).hasSize(1);
        assertThat(responses.getContent().get(0).getTitle()).isEqualTo("Sample Book");
    }

    @DisplayName("문제집 생성 성공")
    @Test
    void testAddBook() {
        // given
        Book book = Book.builder()
            .id(1L)
            .title("Sample Book")
            .user(user)
            .category(Category.CATEGORY_CS)
            .secret(false)
            .build();

        when(bookRepository.save(any(Book.class))).thenReturn(book);

        // when
        BookResponse response = bookService.addBook(user, bookRequest);

        // then
        assertThat(response).isNotNull();
        assertThat(response.getTitle()).isEqualTo("Sample Book");
        assertThat(response.getUsername()).isEqualTo("testuser");
    }

    @DisplayName("문제집 수정 성공")
    @Test
    void testUpdateBook() {
        // given
        Book existingBook = Book.builder()
            .id(1L)
            .title("Old Title")
            .user(user)
            .category(Category.CATEGORY_CS)
            .secret(false)
            .build();

        BookUpdateRequest updateRequest = new BookUpdateRequest();
        updateRequest.setTitle("New Title");
        updateRequest.setCategory("CATEGORY_CS");

        when(bookRepository.findById(1L)).thenReturn(Optional.of(existingBook)); // Relevant mock

        // when
        BookUpdateResponse response = bookService.updateBook(user, 1L, updateRequest);

        // then
        assertThat(response).isNotNull();
        assertThat(response.getTitle()).isEqualTo("New Title");
    }


    @DisplayName("문제집 수정 시 소유자 확인 실패")
    @Test
    void testUpdateBook_AccessDenied() {
        // given
        Book existingBook = Book.builder()
            .id(1L)
            .title("Old Title")
            .user(User.builder().id(2L).build())
            .category(Category.CATEGORY_CS)
            .secret(false)
            .build();

        when(bookRepository.findById(1L)).thenReturn(Optional.of(existingBook));

        // when & then
        BaseException exception = assertThrows(BaseException.class, () -> {
            bookService.updateBook(user, 1L, new BookUpdateRequest());
        });
        assertThat(exception.getErrorCode()).isEqualTo(ErrorCode.ACCESS_DENIED);
    }

    @DisplayName("문제집 삭제 성공")
    @Test
    void testDeleteBook() {
        // given
        Book existingBook = Book.builder()
            .id(1L)
            .title("Book to be deleted")
            .user(user)
            .category(Category.CATEGORY_CS)
            .secret(false)
            .build();

        when(bookRepository.findById(1L)).thenReturn(Optional.of(existingBook));

        // when
        bookService.deleteBook(1L, user);

        // then
        verify(bookCommentRepository).deleteByBookId(existingBook.getId()); // Comment 삭제 검증 추가
        verify(bookRepository).delete(existingBook);
    }

    @DisplayName("문제집 삭제 시 소유자 확인 실패")
    @Test
    void testDeleteBook_AccessDenied() {
        // given
        Book existingBook = Book.builder()
            .id(1L)
            .title("Book to be deleted")
            .user(User.builder().id(2L).build())
            .category(Category.CATEGORY_CS)
            .secret(false)
            .build();

        when(bookRepository.findById(1L)).thenReturn(Optional.of(existingBook));

        // when & then
        BaseException exception = assertThrows(BaseException.class, () -> {
            bookService.deleteBook(1L, user);
        });
        assertThat(exception.getErrorCode()).isEqualTo(ErrorCode.ACCESS_DENIED);
    }

    @DisplayName("문제집 개별 조회 성공")
    @Test
    void testGetBook_Success() {
        // given
        Book book = Book.builder()
            .id(1L)
            .title("Sample Book")
            .user(user)
            .category(Category.CATEGORY_CS)
            .secret(false)
            .createdAt(LocalDateTime.now())
            .build();

        when(bookRepository.findById(1L)).thenReturn(Optional.of(book));
        when(bookmarkRepository.countByBookAndIsDeletedFalse(book)).thenReturn(0L);

        // when
        BookResponse response = bookService.getBook(1L, user);

        // then
        assertThat(response).isNotNull();
        assertThat(response.getTitle()).isEqualTo("Sample Book");
        assertThat(response.getUsername()).isEqualTo("testuser");
    }

    @DisplayName("문제집 개별 조회 시 존재하지 않는 문제집")
    @Test
    void testGetBook_NotFound() {
        // given
        when(bookRepository.findById(1L)).thenReturn(Optional.empty());

        // when & then
        BaseException exception = assertThrows(BaseException.class, () -> {
            BookResponse response = bookService.getBook(1L, user);
        });
        assertThat(exception.getErrorCode()).isEqualTo(ErrorCode.BOOK_NOT_FOUND);
    }

}
```
</details>

<details>
<summary> QuestionServiceImplTest.java </summary>

``` java
package com.dodream.book.service;

import com.dodream.book.domain.AddToMyBooksRequest;
import com.dodream.book.domain.AddToMyBooksResponse;
import com.dodream.book.domain.QuestionListResponse;
import com.dodream.book.domain.QuestionRequest;
import com.dodream.book.domain.QuestionResponse;
import com.dodream.book.entity.Book;
import com.dodream.book.entity.Question;
import com.dodream.book.repository.BookRepository;
import com.dodream.book.repository.QuestionRepository;
import com.dodream.book.repository.UserAnswerRepository;
import com.dodream.book.repository.UserBookRepository;
import com.dodream.study.repository.StudyUserAnswerRepository;
import com.dodream.user.entity.User;
import java.util.List;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.mockito.ArgumentCaptor;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.MockitoAnnotations;

import java.time.LocalDateTime;
import java.util.Optional;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageImpl;
import org.springframework.data.domain.Pageable;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.*;

class QuestionServiceImplTest {

    @InjectMocks
    private QuestionServiceImpl questionService;

    @Mock
    private QuestionRepository questionRepository;

    @Mock
    private BookRepository bookRepository;

    @Mock
    private UserBookRepository userBookRepository;

    @Mock
    private UserAnswerRepository userAnswerRepository;

    @Mock
    private StudyUserAnswerRepository studyUserAnswerRepository;

    private User user;
    private Book book;
    private Question question;
    private QuestionRequest questionRequest;

    @BeforeEach
    void setUp() {
        MockitoAnnotations.openMocks(this);

        // Initialize user and book objects
        user = User.builder().id(1L).username("testuser").provider("provider1").providerId("1").build();

        book = new Book();
        book.setId(1L);
        book.setUser(user); // Set the book owner

        question = Question.builder()
            .id(1L)
            .question("Sample question")
            .createdAt(LocalDateTime.now())
            .book(book)
            .build();
    }

    @DisplayName("문제 생성 성공")
    @Test
    void testAddQuestion_Success() {
        // Given
        when(bookRepository.findById(1L)).thenReturn(Optional.of(book));

        QuestionRequest questionRequest = new QuestionRequest();
        questionRequest.setQuestion("Sample question");
        questionRequest.setModelAnswer("Sample answer");

        when(questionRepository.save(any(Question.class))).thenAnswer(invocation -> {
            Question question = invocation.getArgument(0);
            return Question.builder()
                .id(1L) // Set saved question ID
                .question(question.getQuestion())
                .modelAnswer(question.getModelAnswer())
                .book(book)
                .createdAt(LocalDateTime.now()) // Set creation date
                .build();
        });

        // When
        QuestionResponse response = questionService.addQuestion(1L, user, questionRequest);

        // Then
        assertNotNull(response);
        assertEquals("Sample question", response.getQuestion());
        assertEquals("Sample answer", response.getModelAnswer());
        assertEquals(1L, response.getBookId());
        assertNotNull(response.getCreatedAt());

        ArgumentCaptor<Question> captor = ArgumentCaptor.forClass(Question.class);
        verify(questionRepository).save(captor.capture());
        assertEquals("Sample question", captor.getValue().getQuestion());
        assertEquals(book, captor.getValue().getBook());
    }

    @DisplayName("문제 수정 성공")
    @Test
    void testUpdateQuestion_Success() {
        // Given
        QuestionRequest updateRequest = new QuestionRequest();
        updateRequest.setQuestion("Updated question");
        updateRequest.setModelAnswer("Updated answer");

        when(bookRepository.findById(1L)).thenReturn(Optional.of(book));
        when(questionRepository.findById(1L)).thenReturn(Optional.of(question));

        // When
        QuestionResponse response = questionService.updateQuestion(1L, 1L, updateRequest, user);

        // Then
        assertNotNull(response);
        assertEquals("Updated question", response.getQuestion());
        assertEquals("Updated answer", response.getModelAnswer());
        assertEquals(1L, response.getBookId());
        assertNotNull(response.getCreatedAt());
    }

    @DisplayName("문제 삭제 성공")
    @Test
    void testDeleteQuestion_Success() {
        // Given
        when(bookRepository.findById(1L)).thenReturn(Optional.of(book));
        when(questionRepository.findById(1L)).thenReturn(Optional.of(question));

        // When
        questionService.deleteQuestion(1L, 1L, user);

        // Then
        verify(questionRepository, times(1)).delete(question);
        verify(userAnswerRepository, times(1)).deleteByQuestionId(1L);
        verify(studyUserAnswerRepository, times(1)).deleteByUserAnswerId(1L);
        verify(userBookRepository, times(1)).deleteByQuestionId(question);
    }

    @DisplayName("문제 검색 성공")
    @Test
    void testSearchQuestions_Success() {
        // Given
        String keyword = "Sample";

        Question question = Question.builder()
            .id(1L)
            .question("Sample question")
            .createdAt(LocalDateTime.now())
            .build();

        List<Question> questionList = List.of(question);
        Page<Question> questionPage = new PageImpl<>(questionList);

        when(questionRepository.findByBookIdAndQuestionContainingOrderByCreatedAtDesc(1L, keyword, Pageable.unpaged()))
            .thenReturn(questionPage);

        // When
        Page<QuestionListResponse> response = questionService.searchQuestions(1L, keyword, Pageable.unpaged());

        // Then
        assertNotNull(response);
        assertFalse(response.isEmpty());
        assertEquals(1, response.getTotalElements());

        QuestionListResponse questionResponse = response.getContent().get(0);
        assertEquals("Sample question", questionResponse.getQuestion());
        assertNotNull(questionResponse.getCreatedAt());
    }


    @DisplayName("문제집에 문제 추가 성공")
    @Test
    void testAddQuestionToBooks_Success() {
        // Given
        AddToMyBooksRequest request = new AddToMyBooksRequest();
        request.setBookIds(List.of(1L));
        when(bookRepository.findById(1L)).thenReturn(Optional.of(book));
        when(questionRepository.findById(1L)).thenReturn(Optional.of(question));

        // When
        AddToMyBooksResponse response = questionService.addQuestionToBooks(1L, 1L, request, user);

        // Then
        assertNotNull(response);
        assertEquals(1L, response.getQuestionId());
        assertTrue(response.getAddedToBooks().contains(1L));  // Assert the question is added to the book.
    }
}
```
</details>

<details>
<summary> UserAnswerServiceTest.java </summary>

``` java
package com.dodream.book.service;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertNotNull;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.ArgumentMatchers.anyLong;
import static org.mockito.Mockito.mock;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;

import com.dodream.book.domain.AnswerDetailsResponse;
import com.dodream.book.domain.UserAnswerRequest;
import com.dodream.book.domain.UserAnswerResponse;
import com.dodream.book.entity.Question;
import com.dodream.book.entity.UserAnswer;
import com.dodream.book.enumtype.Evaluation;
import com.dodream.book.repository.QuestionRepository;
import com.dodream.book.repository.UserAnswerRepository;
import com.dodream.study.entity.Study;
import com.dodream.study.entity.StudyUserAnswer;
import com.dodream.study.repository.StudyRepository;
import com.dodream.study.repository.StudyUserAnswerRepository;
import com.dodream.user.entity.User;
import com.dodream.user.repository.UserRepository;
import java.util.List;
import java.util.Optional;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.mockito.ArgumentCaptor;
import org.mockito.InjectMocks;
import org.mockito.Mock;

public class UserAnswerServiceTest {

    @InjectMocks
    private UserAnswerServiceImpl userAnswerService;

    @Mock
    private UserAnswerRepository userAnswerRepository;

    @Mock
    private QuestionRepository questionRepository;

    @Mock
    private StudyRepository studyRepository;

    @Mock
    private StudyUserAnswerRepository studyUserAnswerRepository;

    private User user;
    private Question question;

    @BeforeEach
    void setUp() {
        userAnswerRepository = mock(UserAnswerRepository.class);
        questionRepository = mock(QuestionRepository.class);
        studyRepository = mock(StudyRepository.class);
        studyUserAnswerRepository = mock(StudyUserAnswerRepository.class);

        userAnswerService = new UserAnswerServiceImpl(userAnswerRepository, questionRepository,
            studyRepository, studyUserAnswerRepository);

        user = User.builder().id(1L).build();
        question = Question.builder().id(1L).modelAnswer("Sample answer").question("Sample question").build();
    }

    @DisplayName("문제 풀기 성공")
    @Test
    void testSolveQuestion_Success() {
        UserAnswerRequest request = new UserAnswerRequest();
        request.setAnswer("My answer");

        when(questionRepository.findById(anyLong())).thenReturn(Optional.of(question));
        when(userAnswerRepository.findByUserIdAndQuestionId(anyLong(), anyLong())).thenReturn(null);
        when(userAnswerRepository.save(any(UserAnswer.class))).thenAnswer(invocation -> {
            UserAnswer answer = invocation.getArgument(0);
            return UserAnswer.builder()
                .id(1L)  // Set the ID here
                .user(answer.getUser())
                .question(answer.getQuestion())
                .answer(answer.getAnswer())
                .evaluation(answer.getEvaluation())
                .build();
        });

        UserAnswerResponse response = userAnswerService.solveQuestion(1L, 1L, user, request);

        assertNotNull(response);
        assertEquals(1L, response.getId());
        assertEquals("My answer", response.getAnswer());
        assertEquals("EVALUATION_BEFORE", response.getEvaluation());
    }

    @DisplayName("답안 평가 성공")
    @Test
    void testEvaluateAnswer_Success() {
        UserAnswer userAnswer = UserAnswer.builder()
            .id(1L)
            .user(user)
            .question(question)
            .answer("My answer")
            .evaluation(Evaluation.EVALUATION_BEFORE)
            .build();

        when(userAnswerRepository.findById(anyLong())).thenReturn(Optional.of(userAnswer));

        UserAnswerResponse response = userAnswerService.evaluateAnswer(1L, "EVALUATION_DONE");

        assertNotNull(response);
        assertEquals(1L, response.getId());
        assertEquals("My answer", response.getAnswer());
        assertEquals("EVALUATION_DONE", response.getEvaluation());
    }

    @DisplayName("답안 세부정보 조회 성공")
    @Test
    void testGetAnswerDetails_Success() {
        UserAnswer userAnswer = UserAnswer.builder()
            .id(1L)
            .user(user)
            .question(question)
            .answer("My answer")
            .build();

        when(questionRepository.findById(anyLong())).thenReturn(Optional.of(question));
        when(userAnswerRepository.findById(anyLong())).thenReturn(Optional.of(userAnswer));

        AnswerDetailsResponse response = userAnswerService.getAnswerDetails(1L, 1L, 1L, user);

        assertNotNull(response);
        assertEquals("Sample question", response.getQuestion());
        assertEquals("Sample answer", response.getModelAnswer());
        assertEquals("My answer", response.getUserAnswer());
    }

    @DisplayName("문제를 스터디에 추가하기 성공")
    @Test
    void testAddQuestionToMyStudies_Success() {
        UserAnswer userAnswer = UserAnswer.builder()
            .id(1L)
            .user(user)
            .question(question)
            .answer("My answer")
            .build();

        when(questionRepository.findById(anyLong())).thenReturn(Optional.of(question));
        when(userAnswerRepository.findByUserAndQuestion(any(User.class), any(Question.class)))
            .thenReturn(Optional.of(userAnswer));

        Study study = Study.builder().id(1L).build();
        when(studyRepository.findById(anyLong())).thenReturn(Optional.of(study));

        userAnswerService.addQuestionToMyStudies(user, 1L, List.of(1L));

        ArgumentCaptor<List<StudyUserAnswer>> captor = ArgumentCaptor.forClass(List.class);
        verify(studyUserAnswerRepository).saveAll(captor.capture());

        List<StudyUserAnswer> savedAnswers = captor.getValue();
        assertEquals(1, savedAnswers.size());
        assertEquals(1L, savedAnswers.get(0).getUserAnswer().getId());
        assertEquals(1L, savedAnswers.get(0).getStudy().getId());
    }

}
```
</details>


<br/>


**💻 MyPage Test code**

<details>
<summary> MyPageMeServiceImplTest.java </summary>

``` java
package com.dodream.mypage.service;

import static org.assertj.core.api.Assertions.assertThat;
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.mockito.Mockito.lenient;
import static org.mockito.Mockito.mock;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;

import com.dodream.book.domain.BookResponse;
import com.dodream.book.domain.BookUpdateResponse;
import com.dodream.book.entity.Book;
import com.dodream.book.entity.BookComment;
import com.dodream.book.entity.Question;
import com.dodream.book.entity.UserAnswer;
import com.dodream.book.enumtype.Evaluation;
import com.dodream.book.repository.BookCommentRepository;
import com.dodream.book.repository.BookRepository;
import com.dodream.book.repository.BookmarkRepository;
import com.dodream.book.repository.UserAnswerRepository;
import com.dodream.common.exception.BaseException;
import com.dodream.common.exception.ErrorCode;
import com.dodream.mypage.domain.BookCommentResponse;
import com.dodream.mypage.domain.GetUserAnswerResponse;
import com.dodream.mypage.domain.UserInfoResponse;
import com.dodream.mypage.service.MyPageMeServiceImpl;
import com.dodream.user.entity.User;
import com.dodream.user.repository.UserRepository;
import java.util.List;
import java.util.Optional;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageImpl;
import org.springframework.data.domain.PageRequest;
import org.springframework.data.domain.Pageable;
import org.springframework.security.core.Authentication;
import org.springframework.security.core.context.SecurityContext;
import org.springframework.security.core.context.SecurityContextHolder;

@ExtendWith(MockitoExtension.class)
class MyPageMeServiceImplTest {

    @InjectMocks
    private MyPageMeServiceImpl myPageMeService;

    @Mock
    private UserRepository userRepository;

    @Mock
    private BookRepository bookRepository;

    @Mock
    private BookCommentRepository bookCommentRepository;

    @Mock
    private UserAnswerRepository userAnswerRepository;

    @Mock
    private BookmarkRepository bookmarkRepository;

    private User testUser;

    @BeforeEach
    void start() {
        testUser = User.builder()
            .id(1L)
            .username("testUser")
            .profileImage("testProfile.jpg")
            .build();

        SecurityContext securityContext = mock(SecurityContext.class);
        Authentication authentication = mock(Authentication.class);
        when(securityContext.getAuthentication()).thenReturn(authentication);
        when(authentication.getPrincipal()).thenReturn(testUser);
        SecurityContextHolder.setContext(securityContext);
    }

    @DisplayName("마이페이지 유저 정보 조회")
    @Test
    public void testGetUserProfileSuccess() {
        // given (사전 준비)
        when(userRepository.findById(1L)).thenReturn(Optional.of(testUser));

        // when (테스트 진행할 행위)
        UserInfoResponse result = myPageMeService.getUserProfile();

        // then (행위에 대한 결과 검증)
        assertThat(result).isNotNull();
        assertThat(result.getUserName()).isEqualTo("testUser");
        assertThat(result.getProfileImage()).isEqualTo("testProfile.jpg");
        verify(userRepository).findById(1L);

        // Reset SecurityContext to avoid side effects in other tests;
        SecurityContextHolder.clearContext();
    }

    @DisplayName("마이페이지 유저 정보 조회 실패")
    @Test
    void testGetUserProfileUserNotFound() {
        // given (사전 준비)
        when(userRepository.findById(1L)).thenReturn(Optional.empty());
        BaseException exception = assertThrows(BaseException.class, myPageMeService::getUserProfile);

        // when & then
        assertThat(exception.getErrorCode()).isEqualTo(ErrorCode.USER_NOT_FOUND);
        verify(userRepository).findById(1L);
    }

    @DisplayName("마이페이지 모든 문제집 불러오기")
    @Test
    public void testGetUserBooksAll() {
        // given (사전 준비)
        Pageable pageable = PageRequest.of(0, 10);
        Book testBook = Book.builder()
            .id(1L)
            .title("Test Book")
            .user(testUser)
            .build();

        Page<Book> bookPage = new PageImpl<>(List.of(testBook), pageable, 1);
        when(bookRepository.findByUserIdOrderByCreatedAtDesc(testUser.getId(), pageable)).thenReturn(bookPage);

        // when (테스트 진행할 행위)
        Page<BookResponse> result = myPageMeService.getUserBooksAll(pageable);

        // then (행위에 대한 결과 검증)
        assertThat(result).isNotNull();
        assertThat(result.getContent()).hasSize(1);
        assertThat(result.getContent().get(0).getTitle()).isEqualTo("Test Book");
        verify(bookRepository).findByUserIdOrderByCreatedAtDesc(testUser.getId(), pageable);

        SecurityContextHolder.clearContext();
    }

    @DisplayName("마이페이지 공개/비공개 테스트")
    @Test
    public void testUpdateSecret() {
        // given (사전 준비)
        Book testBook = Book.builder()
            .id(1L)
            .title("Test Book")
            .user(testUser)
            .secret(false)
            .build();

        when(bookRepository.findById(1L)).thenReturn(Optional.of(testBook));

        // when (테스트 진행할 행위)
        BookUpdateResponse response = myPageMeService.updateSecret(1L);
        testBook.setSecret(true);

        // then (행위에 대한 결과 검증)
        assertThat(response).isNotNull();
        assertThat(testBook.isSecret()).isTrue();
        verify(bookRepository).findById(1L);
        verify(bookRepository).save(testBook);

        SecurityContextHolder.clearContext();
    }

    @DisplayName("유저별 댓글 조회")
    @Test
    public void testGetUserComment() {
        // given (사전 준비)
        Pageable pageable = PageRequest.of(0, 10);
        Book testBook = Book.builder()
            .id(1L)
            .title("Test Book")
            .build();

        BookComment testComment = BookComment.builder()
            .id(1L)
            .comment("Test Comment")
            .user(testUser)
            .book(testBook)
            .build();

        Page<BookComment> commentPage = new PageImpl<>(List.of(testComment), pageable, 1L);
        when(bookCommentRepository.findByUserIdOrderByCreatedAtDesc(testUser.getId(), pageable)).thenReturn(commentPage);

        // when (테스트 진행할 행위)
        Page<BookCommentResponse> result = myPageMeService.getUserComment(pageable);

        // then (행위에 대한 결과 검증)
        assertThat(result).isNotNull();
        assertThat(result.getContent()).hasSize(1);
        assertThat(result.getContent().get(0).getComment()).isEqualTo("Test Comment");
        assertThat(result.getContent().get(0).getBookId()).isEqualTo(1L);
        verify(bookCommentRepository).findByUserIdOrderByCreatedAtDesc(testUser.getId(), pageable);

        SecurityContextHolder.clearContext();
    }

    @Test
    @DisplayName("유저별 댓글 조회 - 댓글 없음 예외")
    public void testGetUserCommentNotFound() {
        Pageable pageable = PageRequest.of(0, 10);
        when(bookCommentRepository.findByUserIdOrderByCreatedAtDesc(testUser.getId(), pageable)).thenReturn(Page.empty());

        BaseException exception = assertThrows(BaseException.class, () -> myPageMeService.getUserComment(pageable));

        assertThat(exception.getErrorCode()).isEqualTo(ErrorCode.BOOK_COMMENT_NOT_FOUND);
        verify(bookCommentRepository).findByUserIdOrderByCreatedAtDesc(testUser.getId(), pageable);
    }

    @DisplayName("답안별 평가이력 조회")
    @Test
    public void testGetUserAnswerByEvaluation() {
        // given (사전 준비)
        Pageable pageable = PageRequest.of(0, 10);

        Book testBook = Book.builder()
            .id(1L)
            .title("Test Book")
            .build();

        Question question = Question.builder()
            .id(1L)
            .question("테스트 문제")
            .modelAnswer("테스트 답변")
            .book(testBook)
            .build();

        UserAnswer testAnswer = UserAnswer.builder()
            .id(1L)
            .evaluation(Evaluation.EVALUATION_BEFORE)
            .question(question)
            .user(testUser)
            .build();

        Page<UserAnswer> answerPage = new PageImpl<>(List.of(testAnswer), pageable, 1);

        // lenient 설정을 추가하거나 필요 없는 경우 제거
        lenient().when(userAnswerRepository.findByUserIdAndEvaluationOrderByCreatedAtDesc(
            testUser.getId(), Evaluation.EVALUATION_BEFORE, pageable)).thenReturn(answerPage);

        // when (테스트 진행할 행위)
        Page<GetUserAnswerResponse> result = myPageMeService.getUserAnswerByEvaluation(
            "EVALUATION_BEFORE", pageable);

        // then (행위에 대한 결과 검증)
        assertThat(result).isNotNull();
        assertThat(result.getContent()).hasSize(1);
        assertThat(result.getContent().get(0).getEvaluation()).isEqualTo("EVALUATION_BEFORE");
        verify(userAnswerRepository).findByUserIdAndEvaluationOrderByCreatedAtDesc(
            testUser.getId(), Evaluation.EVALUATION_BEFORE, pageable);

        SecurityContextHolder.clearContext();
    }

    @DisplayName("답안별 평가이력 조회 - 실패 (데이터 없음)")
    @Test
    public void testGetUserAnswerByEvaluationNoDataFound() {
        // given (사전 준비)
        Pageable pageable = PageRequest.of(0, 10);
        when(userAnswerRepository.findByUserIdAndEvaluationOrderByCreatedAtDesc(
            testUser.getId(), Evaluation.EVALUATION_BEFORE, pageable)).thenReturn(Page.empty());

        // when (테스트 진행할 행위)
        BaseException exception = assertThrows(BaseException.class, () -> {
            myPageMeService.getUserAnswerByEvaluation("EVALUATION_BEFORE", pageable);
        });

        // then (행위에 대한 결과 검증)
        assertThat(exception.getErrorCode()).isEqualTo(ErrorCode.USER_ANSWER_NOT_FOUND);
    }

}
```
</details>

<details>
<summary> MyPageServiceImplTest.java </summary>

``` java
package com.dodream.mypage.service;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertNotNull;
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.mockito.Mockito.times;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;

import com.dodream.common.exception.BaseException;
import com.dodream.common.exception.ErrorCode;
import com.dodream.mypage.domain.UserInfoResponse;
import com.dodream.user.entity.User;
import com.dodream.user.repository.UserRepository;
import java.util.Optional;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

@ExtendWith(MockitoExtension.class)
class MyPageServiceImplTest {

    @InjectMocks
    private MyPageServiceImpl myPageService;

    @Mock
    private UserRepository userRepository;

    private User testUser;

    @BeforeEach
    void setUp() {
        testUser = User.builder()
            .id(1L)
            .username("testUser")
            .profileImage("https://s3.amazonaws.com/test-bucket/old-profile.jpg")
            .build();
    }

    @DisplayName("마이페이지 유저 정보 조회")
    @Test
    public void getUserInfo() {
        // given (사전 준비)
        when(userRepository.findById(1L)).thenReturn(Optional.of(testUser));

        // when (테스트 진행할 행위)
        UserInfoResponse response = myPageService.getUserInfo(1L);

        // then (행위에 대한 결과 검증)
        assertNotNull(response);
        assertEquals("testUser", response.getUserName());
        verify(userRepository, times(1)).findById(1L);
    }

    @DisplayName("마이페이지 유저 정보 조회 - 예외 케이스 (유저가 존재하지 않는 경우)")
    @Test
    public void getUserInfoUserNotFound() {
        // given
        when(userRepository.findById(1L)).thenReturn(Optional.empty());

        // when & then
        BaseException exception = assertThrows(BaseException.class,
            () -> myPageService.getUserInfo(1L));
        assertEquals(ErrorCode.USER_NOT_FOUND, exception.getErrorCode());
    }

}
```
</details>

<br/>

**💻 Jwt Test Code**

<details>
<summary> JwtFactory.java </summary>

``` java
package com.dodream.security;

import static java.util.Collections.emptyMap;

import io.jsonwebtoken.Jwts;
import io.jsonwebtoken.security.Keys;
import java.time.Duration;
import java.util.Date;
import java.util.Map;
import lombok.Builder;
import lombok.Getter;

@Getter
public class JwtFactory {

    private String subject = "codesche";
    private Date issuedAt = new Date();
    private Date expiration = new Date(new Date().getTime() + Duration.ofDays(14).toMillis());
    private Map<String, Object> claims = emptyMap();

    // 빌더 패턴 활용하여 설정이 필요한 데이터만 선택 설정
    @Builder
    public JwtFactory(String subject, Date issuedAt, Date expiration,
        Map<String, Object> claims) {
        this.subject = subject != null ? subject : this.subject;
        this.issuedAt = issuedAt != null ? issuedAt : this.issuedAt;
        this.expiration = expiration != null ? expiration : this.expiration;
        this.claims = claims != null ? claims : this.claims;
    }

    public static JwtFactory withDefaultValues() {
        return JwtFactory.builder().build();
    }

    // jjwt 라이브러리를 사용해 JWT 토큰 생성
    public String createToken(JwtProperties jwtProperties) {
        // JWT 타입을 명시
        // 발행자 정보 설정
        // 발행일시 설정
        // 만료 시간 설정
        // 토큰의 주제(Subject) 설정
        return Jwts.builder()
            .header().add("typ", "JWT") // JWT 타입을 명시
            .and()
            .issuer(jwtProperties.getIssuer())          // 발행자 정보 설정
            .issuedAt(new Date())                       // 발행일시 설정
            .expiration(expiration)                     // 만료 시간 설정
            .subject(subject)                           // 토큰의 주제(Subject) 설정
            .claim("username", subject)
            .signWith(Keys.hmacShaKeyFor(jwtProperties.getSecretKey().getBytes()), Jwts.SIG.HS256) // 비밀키와 해시 알고리즘 사용하여 토큰 설명값 설정
            .compact(); // 토큰 정보들을 최종적으로 압축해서 문자열로 반환
    }

}
```
</details>

<details>
<summary> JwtProviderTest.java </summary>

``` java
package com.dodream.security;

import static org.assertj.core.api.Assertions.assertThat;

import com.dodream.user.entity.User;
import com.dodream.user.repository.UserRepository;
import io.jsonwebtoken.Claims;
import io.jsonwebtoken.Jwts;
import io.jsonwebtoken.security.Keys;
import java.time.Duration;
import java.util.Date;
import java.util.Map;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.junit.jupiter.MockitoExtension;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;

@ExtendWith(MockitoExtension.class)
@SpringBootTest
class JwtProviderTest {

    @Autowired
    private JwtProvider jwtProvider;

    @Autowired
    private UserRepository userRepository;

    @Autowired
    private JwtProperties jwtProperties;

    @DisplayName("유저 정보와 만료 기간을 전달해 토큰을 만들 수 있다.")
    @Test
    public void generateToken() {
        // given (사전 준비)
        User testUser = userRepository.save(User.builder()
                                .username("codesche")
                                .providerId("37114854051234567")
                                .provider("kakao")
                                .profileImage("https://lh3.googleusercontent.com/a/13124125dsafasfdasdfsaasf")
                                .build());

        // when (테스트 진행할 행위)
        String token = jwtProvider.generateAccessToken(testUser);

        // then (행위에 대한 결과 검증)
        Claims claims = Jwts.parser()
                .verifyWith(Keys.hmacShaKeyFor(jwtProperties.getSecretKey().getBytes()))
                .build()
                .parseSignedClaims(token)       // 서명된 클레임을 파싱..
                .getPayload();                  // 파싱된 클레임에서 페이로드(실제 클레임)를 반환

        assertThat(claims.get("sub", String.class)).isEqualTo(testUser.getUsername());
    }

    @DisplayName("만료된 토큰인 경우 유효성 검증 실패한다.")
    @Test
    public void validTokenFail() {
        // given (사전 준비)
        String token = JwtFactory.builder()
            .expiration(new Date(new Date().getTime() - Duration.ofDays(7).toMillis()))
            .build()
            .createToken(jwtProperties);

        // when (테스트 진행할 행위)
        boolean result = jwtProvider.validateToken(token);

        // then (행위에 대한 결과 검증)
        assertThat(result).isFalse();
    }

    @DisplayName("유효한 토큰인 경우 유효성 검증에 성공한다.")
    @Test
    public void validTokenSuccess() {
        // given (사전 준비)
        String token = JwtFactory.withDefaultValues()
                .createToken(jwtProperties);

        // when (테스트 진행할 행위)
        boolean result = jwtProvider.validateToken(token);

        // then (행위에 대한 결과 검증)
        assertThat(result).isTrue();
    }

    @DisplayName("토큰 기반으로 유저명을 가져올 수 있다.")
    @Test
    public void getUsername() {
        // given (사전 준비)
        String username = "codesche";
        String token = JwtFactory.builder()
                    .claims(Map.of("codesche", username))
                    .build()
                    .createToken(jwtProperties);

        // when (테스트 진행할 행위)
        String usernameByToken = jwtProvider.getUserIdByToken(token);

        // then (행위에 대한 결과 검증)
        assertThat(usernameByToken).isEqualTo(username);
    }

}
```
</details>


<br/>


**💻 Study Test Code**
<details>
<summary> NoticeCommentLikeRepositoryTest.java </summary>

``` java
package com.dodream.study.repository;

import static org.junit.jupiter.api.Assertions.assertEquals;

import com.dodream.study.entity.NoticeComment;
import com.dodream.study.entity.NoticeCommentLike;
import com.dodream.user.entity.User;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.jdbc.AutoConfigureTestDatabase;
import org.springframework.boot.test.autoconfigure.jdbc.AutoConfigureTestDatabase.Replace;
import org.springframework.boot.test.autoconfigure.orm.jpa.DataJpaTest;
import org.springframework.test.context.junit.jupiter.SpringExtension;

@ExtendWith(SpringExtension.class)
@DataJpaTest
@AutoConfigureTestDatabase(replace = Replace.NONE)
class NoticeCommentLikeRepositoryTest {

    @Autowired
    private NoticeCommentLikeRepository noticeCommentLikeRepository;

    private User user;
    private NoticeComment noticeComment;
    private NoticeCommentLike noticeCommentLike;

    @BeforeEach
    public void setup() {
        user = new User();
        user.setId(1L);
        user.setUsername("testUser");

        noticeComment = NoticeComment.builder()
            .id(1L)
            .content("Test Comment")
            .build();

        noticeCommentLike = NoticeCommentLike.builder()
            .noticeCommentId(noticeComment)
            .user(user)
            .isDeleted(false)
            .build();

        noticeCommentLikeRepository.save(noticeCommentLike);
    }

    @DisplayName("공지사항 댓글 좋아요 조회")
    @Test
    public void testGetNoticeCommentLike() {
        // given (사전 준비)
        // when (테스트 진행할 행위)
        long likeCount = noticeCommentLikeRepository.countByNoticeCommentIdAndIsDeletedFalse(noticeComment);

        // then (행위에 대한 결과 검증)
        assertEquals(1L, likeCount);
    }

    @DisplayName("공지사항 댓글 좋아요 조회 - 좋아요 취소 후 확인")
    @Test
    public void testGetNoticeCommentLikeIsDeleted() {
        // given (사전 준비)
        noticeCommentLike = NoticeCommentLike.builder()
            .noticeCommentId(noticeComment)
            .user(user)
            .isDeleted(true)
            .build();

        noticeCommentLikeRepository.save(noticeCommentLike);

        // when (테스트 진행할 행위)
        long likeCount = noticeCommentLikeRepository.countByNoticeCommentIdAndIsDeletedFalse(noticeComment);

        // then (행위에 대한 결과 검증)
        assertEquals(1L, likeCount);
    }

}
```
</details>

<details>
<summary> NoticeCommentRepositoryTest.java </summary>

``` java
package com.dodream.study.repository;

import static org.assertj.core.api.Assertions.assertThat;
import static org.junit.jupiter.api.Assertions.assertEquals;

import com.dodream.common.enumtype.Category;
import com.dodream.study.entity.Notice;
import com.dodream.study.entity.NoticeComment;
import com.dodream.study.entity.NoticeCommentLike;
import com.dodream.study.entity.Study;
import com.dodream.user.entity.User;
import com.dodream.user.repository.UserRepository;
import java.time.LocalDateTime;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.jdbc.AutoConfigureTestDatabase;
import org.springframework.boot.test.autoconfigure.jdbc.AutoConfigureTestDatabase.Replace;
import org.springframework.boot.test.autoconfigure.orm.jpa.DataJpaTest;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageRequest;

@DataJpaTest
@AutoConfigureTestDatabase(replace = Replace.NONE)
class NoticeCommentRepositoryTest {

    @Autowired
    private NoticeCommentRepository noticeCommentRepository;

    @Autowired
    private NoticeRepository noticeRepository;

    @Autowired
    private NoticeCommentLikeRepository noticeCommentLikeRepository;

    @Autowired
    private UserRepository userRepository;

    private User testUser;
    private Notice testNotice;

    @BeforeEach
    void setUp() {
        testUser = User.builder()
            .username("testUser")
            .provider("provider1")
            .providerId("1")
            .build();
        userRepository.save(testUser);

        Study testStudy = Study.builder()
            .id(1L)
            .title("Test Study")
            .user(testUser)
            .category(Category.CATEGORY_ETC)
            .description("Study Description")
            .build();

        testNotice = Notice.builder()
            .content("Test Notice")
            .study(testStudy)
            .isDeleted(false)
            .createdAt(LocalDateTime.now())
            .updatedAt(LocalDateTime.now())
            .build();

        noticeRepository.save(testNotice);
    }

    @DisplayName("공지사항 댓글 추가")
    @Test
    public void testAddNoticeComment() {
        // given (사전 준비)
        NoticeComment comment = NoticeComment.builder()
            .content("Test Comment")
            .user(testUser)
            .notice(testNotice)
            .build();

        NoticeComment savedComment = noticeCommentRepository.save(comment);

        // when (테스트 진행할 행위)
        // then (행위에 대한 결과 검증)
        assertThat(savedComment).isNotNull();
        assertEquals("Test Comment", savedComment.getContent());
        assertEquals(testUser, savedComment.getUser());
        assertEquals(testNotice, savedComment.getNotice());
    }

    @DisplayName("좋아요 수 기준으로 공지사항 댓글 조회")
    @Test
    public void testGetNoticeCommentOrderByLikeCountDesc() {
        // given (사전 준비)
        NoticeComment comment1 = NoticeComment.builder()
            .content("Comment 1")
            .user(testUser)
            .notice(testNotice)
            .build();

        NoticeComment comment2 = NoticeComment.builder()
            .content("Comment 2")
            .user(testUser)
            .notice(testNotice)
            .build();

        comment1 = noticeCommentRepository.save(comment1);
        comment2 = noticeCommentRepository.save(comment2);

        noticeCommentLikeRepository.save(NoticeCommentLike.builder()
                .noticeCommentId(comment1)
                .user(testUser)
                .isDeleted(false)
                .build());

        noticeCommentLikeRepository.save(NoticeCommentLike.builder()
                .noticeCommentId(comment2)
                .user(testUser)
                .isDeleted(false)
                .build());

        // when (테스트 진행할 행위)
        Page<NoticeComment> result = noticeCommentRepository.findByNoticeIdOrderByLikeCountDesc(
            PageRequest.of(0, 10), testNotice.getId());

        // then (행위에 대한 결과 검증)
        assertThat(result.getContent().size()).isGreaterThanOrEqualTo(2);
        assertEquals(comment1.getId(), result.getContent().get(0).getId());
    }

    @DisplayName("생성일자 기준 공지사항 조회")
    @Test
    public void testGetNoticeCommentOrderByCreatedAtDesc() {
        // given (사전 준비)
        NoticeComment comment1 = NoticeComment.builder()
            .content("이전 댓글")
            .user(testUser)
            .notice(testNotice)
            .build();

        NoticeComment comment2 = NoticeComment.builder()
            .content("새로운 댓글")
            .user(testUser)
            .notice(testNotice)
            .build();

        noticeCommentRepository.save(comment1);
        noticeCommentRepository.save(comment2);

        // when (테스트 진행할 행위)
        Page<NoticeComment> result = noticeCommentRepository.findByNoticeIdOrderByCreatedAtDesc(
            PageRequest.of(0, 10), testNotice.getId());

        // then (행위에 대한 결과 검증)
        assertEquals(comment2.getId(), result.getContent().get(0).getId());
        assertEquals(comment1.getId(), result.getContent().get(1).getId());
    }


}
```
</details>

<details>
<summary> NoticeRepositoryTest.java </summary>

``` java
package com.dodream.study.repository;

import static org.assertj.core.api.Assertions.assertThat;

import com.dodream.common.enumtype.Category;
import com.dodream.study.entity.Notice;
import com.dodream.study.entity.Study;
import com.dodream.user.entity.User;
import java.util.Optional;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.jdbc.AutoConfigureTestDatabase;
import org.springframework.boot.test.autoconfigure.jdbc.AutoConfigureTestDatabase.Replace;
import org.springframework.boot.test.autoconfigure.orm.jpa.DataJpaTest;

@DataJpaTest
@AutoConfigureTestDatabase(replace = Replace.NONE)
class NoticeRepositoryTest {

    @Autowired
    private NoticeRepository noticeRepository;

    @Autowired
    private StudyRepository studyRepository;

    private Study study;

    @BeforeEach
    void setup() {
        study = Study.builder()
            .user(new User(1L))
            .description("TEST DESCRIPTION")
            .title("TEST STUDY")
            .category(Category.CATEGORY_CS)
            .build();

        study = studyRepository.save(study);
    }

    @DisplayName("스터디별 공지사항 조회")
    @Test
    public void getNotice() {
        // given (사전 준비)
        Notice notice = Notice.builder()
            .study(study)
            .content("Test Content")
            .isDeleted(false)
            .build();

        Notice savedNotice = noticeRepository.save(notice);

        // when (테스트 진행할 행위)
        Optional<Notice> foundNotice = noticeRepository.findByStudyIdAndNoticeId(study.getId(),
            savedNotice.getId());

        // then (행위에 대한 결과 검증)
        assertThat(foundNotice).isPresent();
        assertThat(foundNotice.get().getContent()).isEqualTo("Test Content");
        assertThat(foundNotice.get().isDeleted()).isFalse();
    }

    @DisplayName("스터디별 공지사항 조회가 안 되는 경우")
    @Test
    public void NotFoundGetNotice() {
        // when (테스트 진행할 행위) & then (행위에 대한 결과 검증)
        Optional<Notice> foundNotice = noticeRepository.findByStudyIdAndNoticeId(study.getId(), 10L);
        assertThat(foundNotice).isNotPresent();
    }

    @DisplayName("공지사항 삭제 후 검증")
    @Test
    public void testDeletedEmptyContentNoticeByStudyId() {
        // given (사전 준비)
        Notice deletedNotice = Notice.builder()
            .study(study)
            .content("")
            .isDeleted(true)
            .build();

        noticeRepository.save(deletedNotice);

        // when (테스트 진행할 행위)
        Optional<Notice> foundNotice = noticeRepository.findDeletedEmptyContentNoticeByStudyId(study.getId());

        // then (행위에 대한 결과 검증)
        assertThat(foundNotice).isPresent();
        assertThat(foundNotice.get().isDeleted()).isTrue();
        assertThat(foundNotice.get().getContent()).isEmpty();
    }

    @DisplayName("삭제된 공지사항을 찾지 못한 경우 - 공지사항이 존재하는 경우")
    @Test
    public void testFindDeletedEmptyContent() {
        // given (사전 준비)
        Notice savedNotice = Notice.builder()
            .study(study)
            .content("테스트 공지사항")
            .isDeleted(false)
            .build();

        noticeRepository.save(savedNotice);

        // when (테스트 진행할 행위)
        Optional<Notice> foundNotice = noticeRepository.findDeletedEmptyContentNoticeByStudyId(study.getId());

        // then (행위에 대한 결과 검증)
        assertThat(foundNotice).isNotPresent();
    }

    @DisplayName("삭제된 공지사항 조회")
    @Test
    public void testFindDeleted() {
        // given (사전 준비)
        Notice deletedNoticeWithContent = Notice.builder()
            .study(study)
            .content("비어있지 않은 내용")
            .isDeleted(true)
            .build();

        noticeRepository.save(deletedNoticeWithContent);

        // when (테스트 진행할 행위)
        Optional<Notice> foundNotice = noticeRepository.findDeletedEmptyContentNoticeByStudyId(study.getId());

        // then (행위에 대한 결과 검증)
        assertThat(foundNotice).isNotPresent();
    }


}
```
</details>

<details>
<summary> StudyRepositoryTest.java </summary>

``` java
package com.dodream.study.repository;

import static org.assertj.core.api.Assertions.assertThat;
import static org.junit.jupiter.api.Assertions.*;

import com.dodream.common.enumtype.Category;
import com.dodream.study.entity.Study;
import com.dodream.study.enumtype.RoleEnum;
import com.dodream.user.entity.User;
import java.util.List;
import java.util.Objects;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.mockito.Mock;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.jdbc.AutoConfigureTestDatabase;
import org.springframework.boot.test.autoconfigure.jdbc.AutoConfigureTestDatabase.Replace;
import org.springframework.boot.test.autoconfigure.orm.jpa.DataJpaTest;

@DataJpaTest
@AutoConfigureTestDatabase(replace = Replace.NONE)
class StudyRepositoryTest {

    @Autowired
    private StudyRepository studyRepository;

    @DisplayName("스터디 등록")
    @Test
    public void savedStudy() {
        // given (사전 준비)
        Study study = Study.builder()
            .title("TEST Study")
            .category(Category.CATEGORY_CS)
            .description("CS 스터디 입니다.")
            .user(new User(1L))
            .build();

        // when (테스트 진행할 행위)
        Study savedStudy = studyRepository.save(study);

        // then (행위에 대한 결과 검증)
        assertThat(savedStudy).isNotNull();
        assertThat(savedStudy.getId()).isNotNull();
        assertThat(savedStudy.getTitle()).isEqualTo("TEST Study");
        assertThat(savedStudy.getDescription()).isEqualTo("CS 스터디 입니다.");
        assertThat(savedStudy.getCategory()).isEqualByComparingTo(Category.CATEGORY_CS);
    }

    @DisplayName("스터디 전체 조회")
    @Test
    public void findAllStudy() {
        // given (사전 준비)
        Study study1 = Study.builder()
            .title("TEST Study 1")
            .category(Category.CATEGORY_CERT)
            .description("자격증 스터디 입니다.")
            .user(new User(1L))
            .build();
        studyRepository.save(study1);

        Study study2 = Study.builder()
            .title("TEST Study 2")
            .category(Category.CATEGORY_ETC)
            .description("삼성전자 면접 스터디 입니다.")
            .user(new User(2L))
            .build();
        studyRepository.save(study2);

        // when (테스트 진행할 행위)
        List<Study> studyList = studyRepository.findAll();

        // then (행위에 대한 결과 검증)
        assertThat(studyList).isNotNull();
        assertThat(studyList.size()).isGreaterThanOrEqualTo(2);
        assertThat(
            studyList.stream().anyMatch(study -> study.getTitle().equals("TEST Study 1"))).isTrue();
        assertThat(studyList.stream()
            .anyMatch(study -> study.getDescription().equals("삼성전자 면접 스터디 입니다."))).isTrue();
    }

    @DisplayName("특정 스터디(CATEGORY) 조회")
    @Test
    public void findByCategoryTest() {
        // given (사전 준비)
        Study study = Study.builder()
            .title("TEST Study 1")
            .category(Category.CATEGORY_CERT)
            .description("자격증 스터디 입니다.")
            .user(new User(1L))
            .build();

        Study savedStudy = studyRepository.save(study);

        // when (테스트 진행할 행위)
        Study foundStudy = studyRepository.findByCategory(savedStudy.getCategory());

        // then (행위에 대한 결과 검증)
        assertThat(foundStudy).isNotNull();
        assertThat(foundStudy.getId()).isEqualTo(savedStudy.getId());
        assertThat(foundStudy.getTitle()).isEqualTo(savedStudy.getTitle());
        assertThat(foundStudy.getDescription()).isEqualTo(savedStudy.getDescription());
    }

    @DisplayName("특정 스터디 삭제")
    @Test
    public void deleteStudyById() {
        // given (사전 준비)
        int originSize = studyRepository.findAll().size();
        Study study = Study.builder()
            .title("TEST Study 1")
            .category(Category.CATEGORY_CERT)
            .description("자격증 스터디 입니다.")
            .user(new User(1L))
            .build();

        Study savedStudy = studyRepository.save(study);

        // when (테스트 진행할 행위)
        try {
            if (Objects.equals(RoleEnum.ROLE_LEADER.getRole(), "ROLE_LEADER")) {
                studyRepository.deleteById(savedStudy.getId());
            }
        } catch (Exception e) {
            e.printStackTrace();
        }

        int newSize = studyRepository.findAll().size();

        // then (행위에 대한 결과 검증)
        assertThat(originSize).isEqualTo(newSize);
    }

    @DisplayName("제목 또는 내용 검색")
    @Test
    public void searchByTitleOrDescription() {
        // given (사전 준비)
        Study study1 = Study.builder()
            .title("삼전 면접 스터디")
            .category(Category.CATEGORY_ETC)
            .description("삼전 check it out")
            .user(new User(1L))
            .build();

        Study savedStudy1 = studyRepository.save(study1);

        Study study2 = Study.builder()
            .title("삼전 온라인 면접 스터디")
            .category(Category.CATEGORY_ETC)
            .description("삼전 면접 빡세게 준비.")
            .user(new User(2L))
            .build();

        Study savedStudy2 = studyRepository.save(study2);
        String keyword = "면접";

        // when (테스트 진행할 행위)
        List<Study> studyList = studyRepository
            .findByTitleContainsOrDescriptionContainsOrderByTitleAsc(
                keyword, keyword);

        // then (행위에 대한 결과 검증)
        assertThat(studyList.indexOf(savedStudy2)).isGreaterThan(studyList.indexOf(savedStudy1));
        assertThat(studyList.stream().allMatch(
            study -> study.getTitle().contains(keyword) || study.getDescription()
                .contains(keyword))).isTrue();
    }

}
```
</details>


<details>
<summary> NoticeCommentLikeServiceTest.java </summary>

``` java
package com.dodream.study.service;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertFalse;
import static org.junit.jupiter.api.Assertions.assertNotNull;
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.junit.jupiter.api.Assertions.assertTrue;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.never;
import static org.mockito.Mockito.times;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;

import com.dodream.common.exception.BaseException;
import com.dodream.common.exception.ErrorCode;
import com.dodream.study.domain.NoticeCommentLikeResponse;
import com.dodream.study.entity.NoticeComment;
import com.dodream.study.entity.NoticeCommentLike;
import com.dodream.study.repository.NoticeCommentLikeRepository;
import com.dodream.study.repository.NoticeCommentRepository;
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
class NoticeCommentLikeServiceTest {

    @Mock
    private NoticeCommentLikeRepository noticeCommentLikeRepository;

    @Mock
    private NoticeCommentRepository noticeCommentRepository;

    @InjectMocks
    private NoticeCommentLikeServiceImpl noticeCommentLikeService;

    private User user;

    private NoticeComment noticeComment;


    @BeforeEach
    void setUp() {
        user = User.builder()
            .username("testUser")
            .provider("provider1")
            .providerId("1")
            .build();

        noticeComment = NoticeComment.builder()
            .id(1L)
            .content("Test comment")
            .user(user)
            .build();
    }

    @DisplayName("공지사항 댓글 좋아요 클릭 - 좋아요 없을 때 좋아요 생성")
    @Test
    public void testToggleNoticeCommentLike() {
        // given (사전 준비)
        when(noticeCommentRepository.findById(1L)).thenReturn(Optional.of(noticeComment));
        when(noticeCommentLikeRepository.findByUserAndNoticeCommentId(user, noticeComment))
            .thenReturn(Optional.empty());

        // when (테스트 진행할 행위)
        NoticeCommentLikeResponse response = noticeCommentLikeService.toggleNoticeCommentLike(user, 1L);

        // then (행위에 대한 결과 검증)
        assertNotNull(response);
        assertEquals(user.getId(), response.getUserId());
        assertEquals(noticeComment.getId(), response.getNoticeCommentId());
        assertFalse(response.isDeleted());

        verify(noticeCommentRepository).findById(1L);
        verify(noticeCommentLikeRepository).findByUserAndNoticeCommentId(user, noticeComment);
        verify(noticeCommentLikeRepository, times(1)).save(any(NoticeCommentLike.class));
    }

    @DisplayName("좋아요 있을 때 좋아요 토글(생성/취소)")
    @Test
    public void testToggleNoticeCommentLikeAlreadyExists() {
        // given (사전 준비)
        NoticeCommentLike existingLike = NoticeCommentLike.builder()
            .id(1L)
            .user(user)
            .noticeCommentId(noticeComment)
            .isDeleted(false)
            .build();

        when(noticeCommentRepository.findById(1L)).thenReturn(Optional.of(noticeComment));
        when(noticeCommentLikeRepository.findByUserAndNoticeCommentId(user, noticeComment))
            .thenReturn(Optional.of(existingLike));

        // when (테스트 진행할 행위)
        NoticeCommentLikeResponse response = noticeCommentLikeService.toggleNoticeCommentLike(user, 1L);

        // then (행위에 대한 결과 검증)
        assertNotNull(response);
        assertEquals(user.getId(), response.getUserId());
        assertEquals(noticeComment.getId(), response.getNoticeCommentId());
        assertTrue(response.isDeleted());

        verify(noticeCommentRepository).findById(1L);
        verify(noticeCommentLikeRepository).findByUserAndNoticeCommentId(user, noticeComment);
        verify(noticeCommentLikeRepository, times(1)).save(any(NoticeCommentLike.class));
    }

    @DisplayName("존재하지 않는 댓글에 좋아요를 생성할 때 ")
    @Test
    public void testLikeNonExistNoticeComment() {
        // given (사전 준비)
        when(noticeCommentRepository.findById(1L)).thenReturn(Optional.empty());

        // when (테스트 진행할 행위)
        BaseException exception = assertThrows(BaseException.class, () ->
            noticeCommentLikeService.toggleNoticeCommentLike(user, 1L)
        );

        // then (행위에 대한 결과 검증)
        assertEquals(ErrorCode.NOTICE_COMMENT_NOT_FOUND, exception.getErrorCode());
        verify(noticeCommentRepository).findById(1L);
        verify(noticeCommentLikeRepository, never()).findByUserAndNoticeCommentId(any(), any());
        verify(noticeCommentLikeRepository, never()).save(any());
    }


}
```
</details>

<details>
<summary> NoticeCommentServiceTest.java </summary>

``` java
package com.dodream.study.service;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertNotNull;
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.times;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;

import com.dodream.common.exception.BaseException;
import com.dodream.common.exception.ErrorCode;
import com.dodream.study.domain.NoticeCommentRequest;
import com.dodream.study.domain.NoticeCommentResponse;
import com.dodream.study.domain.NoticeCommentUpdateRequest;
import com.dodream.study.domain.NoticeCommentUpdateResponse;
import com.dodream.study.entity.Notice;
import com.dodream.study.entity.NoticeComment;
import com.dodream.study.repository.NoticeCommentRepository;
import com.dodream.study.repository.NoticeRepository;
import com.dodream.user.entity.User;
import com.dodream.user.repository.UserRepository;
import java.util.Collections;
import java.util.Optional;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageImpl;
import org.springframework.data.domain.PageRequest;
import org.springframework.data.domain.Pageable;

@ExtendWith(MockitoExtension.class)
class NoticeCommentServiceTest {
    @Mock
    private NoticeCommentRepository noticeCommentRepository;

    @Mock
    private NoticeRepository noticeRepository;

    @Mock
    private UserRepository userRepository;

    @InjectMocks
    private NoticeCommentServiceImpl noticeCommentService;

    private User user;
    private Notice notice;
    private NoticeComment noticeComment;

    @BeforeEach
    public void setup() {
        user = User.builder()
            .id(1L)
            .username("testUser")
            .provider("provider1")
            .providerId("1")
            .build();
        userRepository.save(user);

        notice = Notice.builder()
            .id(1L)
            .content("Test Notice")
            .isDeleted(false)
            .build();

        noticeRepository.save(notice);

        noticeComment = NoticeComment.builder()
            .id(1L)
            .user(user)
            .content("Test NoticeComment")
            .notice(notice)
            .build();
    }

    @DisplayName("공지사항 댓글 추가")
    @Test
    public void testAddNoticeComment() {
        // given (사전 준비)
        // when (테스트 진행할 행위)
        when(noticeRepository.findById(1L)).thenReturn(Optional.of(notice));
        when(noticeCommentRepository.save(any(NoticeComment.class))).thenReturn(noticeComment);

        NoticeCommentRequest request = new NoticeCommentRequest();
        request.setContent("Test Comment");

        NoticeCommentResponse response = noticeCommentService.addNoticeComment(1L, user, request);

        // then (행위에 대한 결과 검증)
        assertNotNull(response);
        assertEquals("Test NoticeComment", response.getContent());
        assertEquals("testUser", response.getUsername());
        assertEquals(0, response.getLikeCount());
    }

    @DisplayName("좋아요 순으로 조회")
    @Test
    public void testGetNoticeCommentOrderByLikesDesc() {
        // given (사전 준비)
        Pageable pageable = PageRequest.of(0, 10);

        // when (테스트 진행할 행위)
        when(noticeRepository.existsById(1L)).thenReturn(true);
        when(noticeCommentRepository.findByNoticeIdOrderByLikeCountDesc(pageable, 1L))
            .thenReturn(new PageImpl<>(Collections.singletonList(noticeComment)));
        Page<NoticeCommentResponse> responsePage = noticeCommentService.getNoticeCommentList(
            pageable, 1L, user, false);

        // then (행위에 대한 결과 검증)
        assertNotNull(responsePage);
        assertEquals(1, responsePage.getTotalElements());
        assertEquals("Test NoticeComment", responsePage.getContent().get(0).getContent());
    }

    @DisplayName("생성일자 순으로 조회")
    @Test
    public void testGetNoticeCommentOrderByCreatedAtDesc() {
        // given (사전 준비)
        Pageable pageable = PageRequest.of(0, 10);

        // when (테스트 진행할 행위)
        when(noticeRepository.existsById(1L)).thenReturn(true);
        when(noticeCommentRepository.findByNoticeIdOrderByCreatedAtDesc(pageable, 1L))
            .thenReturn(new PageImpl<>(Collections.singletonList(noticeComment)));
        Page<NoticeCommentResponse> responsePage = noticeCommentService.getNoticeCommentList(
            pageable, 1L, user, false);

        // then (행위에 대한 결과 검증)
        assertNotNull(responsePage);
        assertEquals(1, responsePage.getTotalElements());
        assertEquals("Test NoticeComment", responsePage.getContent().get(0).getContent());
    }

    @DisplayName("공지사항 댓글 삭제")
    @Test
    public void testDeleteNoticeComment() {
        // given (사전 준비)
        // when (테스트 진행할 행위)
        when(noticeCommentRepository.findById(1L)).thenReturn(Optional.of(noticeComment));
        noticeCommentService.deleteNoticeComment(1L, user);

        // then (행위에 대한 결과 검증)
        verify(noticeCommentRepository, times(1)).delete(noticeComment);
    }

    @DisplayName("공지사항 댓글 삭제 안 됨 - 권한 없음")
    @Test
    public void testDeleteNoticeCommentAccessDenied() {
        // given (사전 준비)
        User otherUser = new User();
        otherUser.setId(2L);

        // when (테스트 진행할 행위)
        when(noticeCommentRepository.findById(1L)).thenReturn(Optional.of(noticeComment));

        // then (행위에 대한 결과 검증)
        BaseException exception = assertThrows(BaseException.class, () ->
            noticeCommentService.deleteNoticeComment(1L, otherUser));
        assertEquals(ErrorCode.ACCESS_DENIED, exception.getErrorCode());
    }

    @DisplayName("공지사항 댓글 업데이트")
    @Test
    public void testUpdateNoticeComment() {
        // given (사전 준비)
        // when (테스트 진행할 행위)
        when(noticeCommentRepository.findById(1L)).thenReturn(Optional.of(noticeComment));
        NoticeCommentUpdateRequest updateRequest = new NoticeCommentUpdateRequest();
        updateRequest.setContent("공지사항 댓글 업데이트 완료");
        NoticeCommentUpdateResponse response =
            noticeCommentService.updateNoticeComment(1L, user, updateRequest);

        // then (행위에 대한 결과 검증)
        assertNotNull(response);
        assertEquals("공지사항 댓글 업데이트 완료", response.getContent());
    }

    @DisplayName("공지사항 댓글 업데이트 안 됨 - 권한 없음")
    @Test
    public void testUpdateNoticeCommentAccessDenied() {
        // given (사전 준비)
        User otherUser = new User();
        otherUser.setId(2L);

        // when (테스트 진행할 행위)
        when(noticeCommentRepository.findById(1L)).thenReturn(Optional.of(noticeComment));
        NoticeCommentUpdateRequest updateRequest = new NoticeCommentUpdateRequest();
        updateRequest.setContent("공지사항 댓글 업데이트 완료");

        BaseException exception = assertThrows(BaseException.class, () ->
            noticeCommentService.updateNoticeComment(1L, otherUser, updateRequest));

        // then (행위에 대한 결과 검증)
        assertEquals(ErrorCode.ACCESS_DENIED, exception.getErrorCode());
    }

}
```
</details>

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

<details>
<summary> StudyServiceImplTest.java </summary>

``` java
package com.dodream.study.service;

import static org.assertj.core.api.Assertions.assertThat;
import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.ArgumentMatchers.anyLong;
import static org.mockito.ArgumentMatchers.eq;
import static org.mockito.Mockito.never;
import static org.mockito.Mockito.times;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;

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
import java.util.Arrays;
import java.util.Collections;
import java.util.List;
import java.util.Optional;
import org.assertj.core.api.Assertions;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageImpl;
import org.springframework.data.domain.PageRequest;
import org.springframework.data.domain.Pageable;

@ExtendWith(MockitoExtension.class)
class StudyServiceImplTest {
    @Mock
    private StudyRepository studyRepository;

    @Mock
    private StudyMemberRepository studyMemberRepository;

    @InjectMocks
    private StudyServiceImpl studyService;

    private User testUser;
    private Study testStudy;

    @BeforeEach
    void setUp() {
        testUser = User.builder()
            .id(1L)
            .username("testUser")
            .provider("provider1")
            .providerId("1")
            .build();

        testStudy = Study.builder()
            .id(1L)
            .title("Test Study")
            .user(testUser)
            .category(Category.CATEGORY_ETC)
            .description("Study Description")
            .build();
    }

    @DisplayName("스터디 추가")
    @Test
    public void testAddStudy() {
        // given (사전 준비)
        StudyRequest studyRequest = StudyRequest.builder()
            .title("새로운 스터디")
            .username("테스트유저")
            .category(Category.CATEGORY_ETC)
            .description("Study Description")
            .build();

        when(studyRepository.save(any(Study.class))).thenReturn(testStudy);

        // when (테스트 진행할 행위)
        StudyResponse response = studyService.addStudy(testUser, studyRequest);

        // then (행위에 대한 결과 검증)
        assertEquals(testStudy.getId(), response.getId());
        assertEquals(testStudy.getTitle(), response.getTitle());
        assertEquals(testStudy.getUser().getUsername(), response.getUsername());
        assertEquals(testStudy.getCategory(), response.getCategory());
        assertEquals(testStudy.getDescription(), response.getDescription());
        verify(studyRepository, times(1)).save(any(Study.class));
    }

    @DisplayName("스터디 삭제")
    @Test
    public void testDeleteStudy() {
        // given (사전 준비)
        when(studyRepository.findById(1L)).thenReturn(Optional.of(testStudy));

        // when (테스트 진행할 행위)
        studyService.deleteStudy(testUser, 1L);

        // then (행위에 대한 결과 검증)
        verify(studyRepository, times(1)).delete(testStudy);
    }

    @DisplayName("유효하지 않은 사용자가 스터디 삭제")
    @Test
    public void testDeleteStudyAccessDenied() {
        // given (사전 준비)
        User invalidUser = User.builder()
            .id(2L)
            .build();

        when(studyRepository.findById(anyLong())).thenReturn(Optional.of(testStudy));

        // when (테스트 진행할 행위) + then (행위에 대한 결과 검증)
        BaseException exception = assertThrows(BaseException.class, () -> {
            studyService.deleteStudy(invalidUser, 1L);
        });

        assertEquals(ErrorCode.ACCESS_DENIED, exception.getErrorCode());
        verify(studyRepository, never()).delete(testStudy);
    }

    @DisplayName("나의 스터디 조회")
    @Test
    public void testGetMyStudy() {
        // given (사전 준비)
        PageRequest pageable = PageRequest.of(0, 12);

        Page<StudyResponse> page = new PageImpl<>(List.of(
            new StudyResponse(testStudy.getId(), testStudy.getTitle(), testUser.getUsername(),
                testUser.getProfileImage(), testStudy.getDescription(), testStudy.getCategory(), 5L,
                testStudy.getUpdatedAt(), testStudy.getCreatedAt())
        ));
        when(studyMemberRepository.findByUserAndRoleIn(pageable, testUser,
            List.of(RoleEnum.ROLE_MEMBER, RoleEnum.ROLE_LEADER)))
            .thenReturn(page);

        // when (테스트 진행할 행위)
        Page<StudyResponse> studyList = studyService.getMyStudyList(pageable, testUser);

        // then (행위에 대한 결과 검증)
        assertNotNull(studyList);
        assertEquals(1, studyList.getTotalElements());
        assertEquals(testStudy.getTitle(), studyList.getContent().get(0).getTitle());
        verify(studyMemberRepository, times(1))
            .findByUserAndRoleIn(pageable, testUser, List.of(RoleEnum.ROLE_MEMBER, RoleEnum.ROLE_LEADER));
    }

    @DisplayName("스터디 전체 조회")
    @Test
    public void testGetStudyList() {
        // given (사전 준비)
        Pageable pageable = PageRequest.of(0, 12);
        Page<StudyResponse> studyPage = new PageImpl<>(List.of(new StudyResponse(testStudy)));

        when(studyRepository.findAllStudy(any(Pageable.class))).thenReturn(studyPage);

        // when (테스트 진행할 행위)
        Page<StudyResponse> result = studyService.getStudyList(testUser, pageable, null);

        // then (행위에 대한 결과 검증)
        assertEquals(1, result.getContent().size());
        verify(studyRepository).findAllStudy(any(Pageable.class));
    }

    @DisplayName("검색어 조회 - 제목 + 내용 or 작성자")
    @Test
    public void testSearchStudyKeyword() {
        // given (사전 준비)
        String keyword = "Test";
        List<String> roles = Arrays.asList(RoleEnum.ROLE_MEMBER.getRole(), RoleEnum.ROLE_LEADER.getRole());
        Pageable pageable = PageRequest.of(0, 12);  // 첫 번째 페이지, 10개의 스터디를 조회
        List<StudyResponse> studyResponseList = List.of(new StudyResponse(testStudy));
        Page<StudyResponse> studyPage = new PageImpl<>(studyResponseList,
            pageable, studyResponseList.size());

        when(studyRepository.findStudiesByTitleDescriptionOrUsername(pageable, keyword, roles))
            .thenReturn(studyPage);

        // when (테스트 진행할 행위)
        Page<StudyResponse> result = studyService.searchStudiesByKeyword(pageable, testUser, keyword);

        // then (행위에 대한 결과 검증)
        assertEquals(1, result.getTotalElements());
        assertEquals("Test Study", result.getContent().get(0).getTitle());
        verify(studyRepository).findStudiesByTitleDescriptionOrUsername(pageable, keyword, roles);
    }

    @DisplayName("매칭되는 검색어가 없는 경우 (스터디가 없는 경우)")
    @Test
    public void testSearchStudyKeywordWhenNoMatches() {
        // given (사전 준비)
        String keyword = "Java";
        List<String> roles = Arrays.asList(RoleEnum.ROLE_MEMBER.getRole(), RoleEnum.ROLE_LEADER.getRole());
        Pageable pageable = PageRequest.of(0, 12);
        Page<StudyResponse> emptyPage = new PageImpl<>(Collections.emptyList(), pageable, 0);

        when(studyRepository.findStudiesByTitleDescriptionOrUsername(pageable, keyword, roles))
            .thenReturn(emptyPage);

        // when (테스트 진행할 행위)
        Page<StudyResponse> result = studyService.searchStudiesByKeyword(pageable, testUser, keyword);

        // then (행위에 대한 결과 검증)
        assertTrue(result.getContent().isEmpty());
        verify(studyRepository).findStudiesByTitleDescriptionOrUsername(pageable, keyword, roles);
    }

    @DisplayName("스터디 검색어 찾는 과정에서 예외 발생")
    @Test
    public void testSearchStudyKeywordOccurException() {
        // given (사전 준비)
        String keyword = "유효하지 않은 키워드...";
        List<String> roles = Arrays.asList(RoleEnum.ROLE_MEMBER.getRole(), RoleEnum.ROLE_LEADER.getRole());
        Pageable pageable = PageRequest.of(0, 12);

        when(studyRepository.findStudiesByTitleDescriptionOrUsername(pageable, keyword, roles))
            .thenThrow(IllegalArgumentException.class);

        // when (테스트 진행할 행위) + then (행위에 대한 결과 검증)
        BaseException exception = assertThrows(BaseException.class, () ->
            studyService.searchStudiesByKeyword(pageable, testUser, keyword)
        );

        assertEquals(ErrorCode.STUDY_SEARCH_NOT_FOUND, exception.getErrorCode());
        verify(studyRepository).findStudiesByTitleDescriptionOrUsername(pageable, keyword, roles);
    }

    @DisplayName("스터디 카테고리별 조회")
    @Test
    public void testGetCategoryStudyList() {
        // given (사전 준비)
        Pageable pageable = PageRequest.of(0, 12);
        String validCategory = "CATEGORY_CS"; // 유효한 카테고리
        List<String> roles = Arrays.asList(RoleEnum.ROLE_MEMBER.getRole(), RoleEnum.ROLE_LEADER.getRole());
        Page<StudyResponse> studyPage = new PageImpl<>(List.of(new StudyResponse(testStudy)));

        when(studyRepository.findByStudyCategory(any(Pageable.class), eq(Category.CATEGORY_CS), roles))
            .thenReturn(studyPage);

        // when (테스트 진행할 행위)
        Page<StudyResponse> result =
            studyService.getStudyList(testUser, pageable, validCategory);

        // then (행위에 대한 결과 검증)
        assertEquals(1, result.getContent().size());
        assertEquals("Test Study", result.getContent().get(0).getTitle());
        verify(studyRepository).findByStudyCategory(any(Pageable.class), eq(Category.CATEGORY_CS), roles);
    }

    @DisplayName("알 수 없는 스터디 카테고리 조회")
    @Test
    public void testGetInvalidCategoryStudyList() {
        // given (사전 준비)
        Pageable pageable = PageRequest.of(0, 12);

        // when (테스트 진행할 행위)
        BaseException exception = assertThrows(BaseException.class, () ->
            studyService.getStudyList(testUser, pageable, "INVALID_CATEGORY")
        );

        // then (행위에 대한 결과 검증)
        assertEquals(ErrorCode.STUDY_CATEGORY_ERROR, exception.getErrorCode());
    }

    @DisplayName("스터디 수정")
    @Test
    public void testUpdateStudy() {
        // given (사전 준비)
        StudyUpdateRequest updateRequest = new StudyUpdateRequest();
        updateRequest.setTitle("새로운 제목으로 수정");
        updateRequest.setDescription("새로운 설명으로 업데이트");

        when(studyRepository.findById(1L)).thenReturn(Optional.of(testStudy));

        // when (테스트 진행할 행위)
        StudyUpdateResponse response = studyService.updateStudy(testUser, 1L, updateRequest);

        // then (행위에 대한 결과 검증)
        assertThat(response.getTitle()).isEqualTo("새로운 제목으로 수정");
        verify(studyRepository).findById(1L);
    }

    @DisplayName("유효하지 않은 사용자가 스터디 수정")
    @Test
    public void testUpdateStudyAccessDenied() {
        // given (사전 준비)
        User otherUser = User.builder()
            .id(2L)
            .build();

        StudyUpdateRequest updateRequest = new StudyUpdateRequest();
        updateRequest.setTitle("새로운 제목");
        updateRequest.setDescription("새로운 설명");

        when(studyRepository.findById(1L)).thenReturn(Optional.of(testStudy));

        // when (테스트 진행할 행위) + then (행위에 대한 결과 검증)
        BaseException exception = assertThrows(BaseException.class, () ->
            studyService.updateStudy(otherUser, 1L, updateRequest)
        );

        assertEquals(ErrorCode.ACCESS_DENIED, exception.getErrorCode());
        verify(studyRepository).findById(1L);
        verify(studyRepository, never()).save(any(Study.class));
    }

    @DisplayName("수정하려는 스터디가 없는 경우")
    @Test
    public void testUpdateStudyNotFound() {
        // given (사전 준비)
        StudyUpdateRequest updateRequest = new StudyUpdateRequest();
        updateRequest.setTitle("새로운 제목");
        updateRequest.setDescription("새로운 설명");

        when(studyRepository.findById(1L)).thenReturn(Optional.empty());

        // when (테스트 진행할 행위) + then (행위에 대한 결과 검증)
        BaseException exception = assertThrows(BaseException.class, () ->
            studyService.updateStudy(testUser, 1L, updateRequest)
        );

        assertEquals(ErrorCode.STUDY_NOT_FOUND, exception.getErrorCode());
        verify(studyRepository).findById(1L);
    }

}
```
</details>
