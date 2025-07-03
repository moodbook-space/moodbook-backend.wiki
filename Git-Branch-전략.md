## Git Branch

### Branch Role

- `main` : 기준이 되는 브랜치로, 배포 서버의 버전과 일치하도록 유지한다.
- `dev`: 다음 출시 버전을 개발하는 브랜치.
- `dev` 브랜치는 개발서버에서 테스트.
- 배포 후 버전은 태그를 이용해 저장.

### Git Flow

- `main` 브랜치로부터 `dev` 브랜치 분기.
- dev의 하위(`feature`, `design` 등) 브랜치에서 기능개발 후 `dev` 브랜치에 `Pull Request` 작성.
  - 예를 들어 기능 구현이 있는 경우 `dev` 브랜치에서 `feature` 브랜치 분기.
- `dev 브랜치 분기 후 → dev/분기 브랜치명/#이슈번호`
- PR 진행 후 Merge 되면 분기 브랜치는 자동 삭제 처리
- 하위 브랜치와 커밋 메시지 양식 매칭 리스트

![image](https://github.com/user-attachments/assets/d2262063-23be-4f7e-a8d2-df41c9424397)

