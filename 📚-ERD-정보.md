
## 참고링크
https://www.erdcloud.com/d/yaPt9pbNcR5wxhGp6

<img width="1200" height="650" alt="image" src="https://github.com/user-attachments/assets/43fc8783-d081-400f-a078-bbfedd86aabe" />


## Member

-   **연관 관계**
    -   인증(Authentication), 프로필(Member_Profile),
        감정(Member_Emotion)과 1:N 관계
    -   Post, Review, Chat_Room_Member, Recent_Book_Views 등과 연계

## Book

-   **연관 관계**
    -   Review, Bookmark, Recent_Book_Views, Book_Count와 연결
    -   Post(도서 기반 모임)와 연계

## Chat_Room

-   **연관 관계**
    -   Chat_Room_Member(다대다)로 Member와 연결
    -   Post와 연계 (독서 모임 기능)

## Notification

-   **연관 관계**
    -   Member와 연결
-   **알림 타입**
    -   가입 신청, 승인, 거절

## Recent_Book_Views

-   **구조**
    -   Member + Book 조합
-   **특징**
    -   최근 본 책 순으로 조회 가능 (viewed_at 기준)

## Spring Batch 관련 테이블

-   BATCH_JOB_INSTANCE, BATCH_JOB_EXECUTION 등 기본 스키마




