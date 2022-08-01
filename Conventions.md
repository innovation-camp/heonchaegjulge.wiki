
# Rules
![Screen Shot 2022-08-01 at 3 53 34 PM](https://user-images.githubusercontent.com/60090391/182089742-6ba0f07b-985f-468d-9232-02ad2372d854.png)
- `develop` 브랜치가 `default`입니다. (`main`에 바로 PR 날리는 것을 방지하기 위함)
- 2명 이상의 **코드리뷰**와 approve를 받아야 머지가 가능합니다.
- merge 이후 기존 브랜치는 자동으로 삭제됩니다. (안쓰는 브랜치는 바로 삭제하여 관리해주는 것이 좋습니다.)
- 커밋 메세지는 최대한 자세하게 씁니다.
- 관련된 코드만 올리도록 합니다.
- PR은 최대한 자세히 씁니다.


# Branch strategy
- `main` : 릴리즈 가능한 브랜치
  - `develop` : 개발 브랜치
    - `feature/{기능 구현}`
    - `fix/{버그 수정}`
    - `refactor/{기능 개선}`