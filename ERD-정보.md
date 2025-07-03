## 목차
- [ERD](https://github.com/DoDreamTeam/Backend/wiki/ER-%EB%8B%A4%EC%9D%B4%EC%96%B4%EA%B7%B8%EB%9E%A8#erd)
- [사용자(users) + 알림(notifications)](https://github.com/DoDreamTeam/Backend/wiki/ER-%EB%8B%A4%EC%9D%B4%EC%96%B4%EA%B7%B8%EB%9E%A8#%EC%82%AC%EC%9A%A9%EC%9E%90users--%EC%95%8C%EB%A6%BCnotifications)
- [문제집(book) + 문제집 북마크(bookmark)](https://github.com/DoDreamTeam/Backend/wiki/ER-%EB%8B%A4%EC%9D%B4%EC%96%B4%EA%B7%B8%EB%9E%A8#%EB%AC%B8%EC%A0%9C%EC%A7%91book--%EB%AC%B8%EC%A0%9C%EC%A7%91-%EB%B6%81%EB%A7%88%ED%81%ACbookmark)
- [문제집 댓글(book_comment) + 문제집 댓글 좋아요(book_comment_like)](https://github.com/DoDreamTeam/Backend/wiki/ER-%EB%8B%A4%EC%9D%B4%EC%96%B4%EA%B7%B8%EB%9E%A8#%EB%AC%B8%EC%A0%9C%EC%A7%91-%EB%8C%93%EA%B8%80book_comment--%EB%AC%B8%EC%A0%9C%EC%A7%91-%EB%8C%93%EA%B8%80-%EC%A2%8B%EC%95%84%EC%9A%94book_comment_like)
- [사용자의 문제집(user_book) + 문제(question)](https://github.com/DoDreamTeam/Backend/wiki/ER-%EB%8B%A4%EC%9D%B4%EC%96%B4%EA%B7%B8%EB%9E%A8#%EC%82%AC%EC%9A%A9%EC%9E%90%EC%9D%98-%EB%AC%B8%EC%A0%9C%EC%A7%91user_book--%EB%AC%B8%EC%A0%9Cquestion)
- [사용자가 푼 문제들(user_answer)](https://github.com/DoDreamTeam/Backend/wiki/ER-%EB%8B%A4%EC%9D%B4%EC%96%B4%EA%B7%B8%EB%9E%A8#%EC%82%AC%EC%9A%A9%EC%9E%90%EA%B0%80-%ED%91%BC-%EB%AC%B8%EC%A0%9C%EB%93%A4user_answer)
- [문제 댓글(question_comment) + 문제 댓글 좋아요(question_comment_like)](https://github.com/DoDreamTeam/Backend/wiki/ER-%EB%8B%A4%EC%9D%B4%EC%96%B4%EA%B7%B8%EB%9E%A8#%EB%AC%B8%EC%A0%9C-%EB%8C%93%EA%B8%80question_comment--%EB%AC%B8%EC%A0%9C-%EB%8C%93%EA%B8%80-%EC%A2%8B%EC%95%84%EC%9A%94question_comment_like)
- [스터디(study) + 스터디 멤버(studyMember)](https://github.com/DoDreamTeam/Backend/wiki/ER-%EB%8B%A4%EC%9D%B4%EC%96%B4%EA%B7%B8%EB%9E%A8#%EC%8A%A4%ED%84%B0%EB%94%94study--%EC%8A%A4%ED%84%B0%EB%94%94-%EB%A9%A4%EB%B2%84studymember)
- [공지사항(notice) + 공지사항 댓글(notice_comment)](https://github.com/DoDreamTeam/Backend/wiki/ER-%EB%8B%A4%EC%9D%B4%EC%96%B4%EA%B7%B8%EB%9E%A8#%EA%B3%B5%EC%A7%80%EC%82%AC%ED%95%ADnotice--%EA%B3%B5%EC%A7%80%EC%82%AC%ED%95%AD-%EB%8C%93%EA%B8%80notice_comment)
- [공지사항 댓글 좋아요(notice_comment_like) + 문제 추가(study_user_answer)](https://github.com/DoDreamTeam/Backend/wiki/ER-%EB%8B%A4%EC%9D%B4%EC%96%B4%EA%B7%B8%EB%9E%A8#%EA%B3%B5%EC%A7%80%EC%82%AC%ED%95%AD-%EB%8C%93%EA%B8%80-%EC%A2%8B%EC%95%84%EC%9A%94notice_comment_like--%EB%AC%B8%EC%A0%9C-%EC%B6%94%EA%B0%80study_user_answer)

<br/>

## ERD
|ERD|
|:---:|
|<img width="1000" alt="image" src="https://github.com/user-attachments/assets/15aa0ab2-95a4-4a53-ab96-438e197af493" />|<img width="600" alt="image" src="https://github.com/user-attachments/assets/a7284e4e-4b62-4090-9e39-b1a3acd8d97c" />|
- 총 17개 테이블로 구성했으며, 기본적으로 한 테이블에 많은 필드를 추가하지 않는 방향으로 DB 설계를 하였습니다.

<br/>

## 사용자(users) + 알림(notifications) 
|users|notifications|
|:---:|:---:|
|<img width="500" alt="image" src="https://github.com/user-attachments/assets/669b8f24-0fe2-4047-9f35-d09e7b02bf52" />|<img width="500" alt="image" src="https://github.com/user-attachments/assets/7fce1f63-55de-410d-bf91-e378e0f3139a" />|
- users 테이블
  - 사용자 정보를 관리하며, `refresh_token`을 포함하여 `OAuth` 기반 로그인 기능을 지원할 수 있도록 설계하였습니다.
  - `provider_id`와 `provider` 필드를 통해 소셜 로그인(Google, Kakao, Naver 등)을 연동할 수 있도록 설계하였습니다.
  - 여러 다른 테이블과 연결되어 사용자의 활동(문제집, 문제, 댓글, 스터디 등)을 추적할 수 있도록 구성하였습니다.
- notifications 테이블
  - `user_id` 를 통해 특정 사용자에게 알림을 제공하도록 설계하였습니다.
  - 특정 이벤트(문제집 댓글 추가, 스터디 문제 댓글 추가, 스터디 가입 신청 등)발생 시 사용자에게 알림을 제공할 수 있도록 설계하였습니다.
  - 알림 유형(`type`), 내용(`content`), 알림 발신자(`toName`), 알림 발생 이벤트 구분을 위한 api url(`URL`) 등의 정보를 확인할 수 있도록 설계하였습니다.

<br/>

## 문제집(book) + 문제집 북마크(bookmark)
|book|bookmark|
|:---:|:---:|
|<img width="500" alt="image" src="https://github.com/user-attachments/assets/97d2d9fc-a204-46cf-b186-dea73d9957e2" />|<img width="500" alt="image" src="https://github.com/user-attachments/assets/182e66c7-3a7f-4f0d-aee4-86b46e8ed91c" />|
- book 테이블
  - 문제집 정보를 저장하며 `user_id`를 통해 문제집을 생성한 사용자를 나타내도록 설계하였습니다.
  - 문제집 비공개/공개 설정을 할 수 있도록 `secret` 필드를 활용하였습니다.
- bookmark 테이블
  - 문제집의 북마크 기능을 통해 마이페이지에서 북마크한 문제집을 볼 수 있도록 설계하였습니다.
  - `user_id`, `book_id`를 통해 특정 문제집을 즐겨찾기할 수 있도록 설계하였습니다.
  - `is_deleted` 필드를 통해 soft delete 방식을 지원합니다.

<br/>

## 문제집 댓글(book_comment) + 문제집 댓글 좋아요(book_comment_like)
|book_comment|book_comment_like|
|:---:|:---:|
|<img width="500" alt="image" src="https://github.com/user-attachments/assets/fb9fef85-8ec2-4dd1-be0f-3674d5ff16da" />|<img width="500" alt="image" src="https://github.com/user-attachments/assets/95d5a864-e528-4332-8149-aa5e79dcabfb" />|
- book_comment 테이블
  - 문제집에 대한 댓글 정보를 관리하는 테이블입니다.
- book_comment_like 테이블
  - 문제집 댓글의 좋아요/취소를 관리하는 테이블입니다.


<br/>

## 사용자의 문제집(user_book) + 문제(question)
|user_book|question|
|:---:|:---:|
|<img width="500" alt="image" src="https://github.com/user-attachments/assets/63e0e7f7-8f39-4d21-971a-47d7e759a563" />|<img width="500" alt="image" src="https://github.com/user-attachments/assets/0aa9ed6c-0c28-4046-a7b1-2d6d512b211d" />|
- user_book 테이블
  - 사용자가 문제집의 문제를 푼 이후 자신만의 문제집을 조회할 수 있는 기능이 필요하여 설계하였습니다.
  - `book`과 `question` 테이블의 정보 조회를 유연하게 해주는 역할을 수행합니다.
- question 테이블
  - 문제집의 문제와 연관된 정보를 관리할 수 있는 테이블입니다.
  - `model_answer` 필드를 통해 모범 답안을 확인할 수 있습니다.

<br/>

## 사용자가 푼 문제들(user_answer)
|user_answer|
|:---:|
|<img width="800" alt="image" src="https://github.com/user-attachments/assets/4ce055b7-12e9-45ef-9e45-463c6aa825bc" />|
- 문제풀이에 대한 사용자의 답변을 저장하며 `evaluation` 필드를 통해 사용자의 문제 평가에 대한 데이터를 확인할 수 있습니다.
- `answer` 필드를 통해 사용자의 답변 확인이 가능합니다.

<br/>

## 문제 댓글(question_comment) + 문제 댓글 좋아요(question_comment_like)
|question_comment|question_comment_like|
|:---:|:---:|
|<img width="500" alt="image" src="https://github.com/user-attachments/assets/cb6b9e9b-6873-406c-8288-e108b14f7cd5" />|<img width="500" alt="image" src="https://github.com/user-attachments/assets/f8f7739e-d00f-44cc-9a1f-ae3fcd31c33a" />|
- question_comment 테이블
  - 문제집의 문제 댓글 정보를 관리하는 테이블입니다.
- question_comment_like 테이블
  - 문제집의 문제 댓글의 좋아요/취소를 관리하는 테이블입니다.

<br/>

## 스터디(study) + 스터디 멤버(studyMember)
|study|studyMember|
|:---:|:---:|
|<img width="500" alt="image" src="https://github.com/user-attachments/assets/8d3c6810-c3e1-49c8-9961-b77f622d9965" />|<img width="500" alt="image" src="https://github.com/user-attachments/assets/72dabd29-2efb-4c10-89f6-8ebdf042b3e2" />|
- study 테이블
  - `user_id`를 통해 스터디를 생성한 사용자 확인이 가능하도록 설계하였습니다.
  - 스터디 설명(`description`), 스터디 제목(`title`), 스터디 카테고리(`category`) 등을 포함하여 스터디를 개설하고 관리하는 기능을 제공합니다.
- studyMember 테이블
  - 스터디에 참여하는 사용자들의 정보를 관리하기 위한 테이블입니다.
  - `role` 필드를 통해 스터디 관리자/스터디 멤버에 대한 구분이 가능합니다.

<br/>

## 공지사항(notice) + 공지사항 댓글(notice_comment)
|notice|notice_comment|
|:---:|:---:|
|<img width="500" alt="image" src="https://github.com/user-attachments/assets/ad8f3033-3bf5-42cc-bd50-d824b10470da" />|<img width="500" alt="image" src="https://github.com/user-attachments/assets/f1405d65-e928-4fe5-9c8f-08fa8505eede" />|
- notice 테이블
  - 스터디의 공지를 알리기 위한 공지사항 정보를 관리하는 테이블입니다.
- notice_comment 테이블
  - 스터디 공지사항의 댓글 정보를 관리하는 테이블입니다.

<br/>

## 공지사항 댓글 좋아요(notice_comment_like) + 문제 추가(study_user_answer)
|notice_comment_like|study_user_answer|
|:---:|:---:|
|<img width="500" alt="image" src="https://github.com/user-attachments/assets/971adb45-085c-415d-8c6b-a7ea589b916f" />|<img width="500" alt="image" src="https://github.com/user-attachments/assets/3e12443a-0165-4abb-a52e-9eb91403f8a5" />|
- notice_comment_like 테이블
  - 스터디 공지사항의 댓글 좋아요/취소 정보를 관리하는 테이블입니다.
- study_user_answer 테이블
  - study의 `study_id`와 user_answer의 `user_answer_id`를 연결하여 스터디에서 개별 사용자의 문제에 대한 답안을 확인할 수 있도록 중간 역할을 해주는 테이블입니다.
