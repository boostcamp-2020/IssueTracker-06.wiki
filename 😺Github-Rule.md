## 깃허브 규칙

### ZeroCho님 Git workflow 참고

제로초님의 git workflow를 참고했지만 많은 협업 과정을 경험하기 위해 하나의 기능을 여러 개발자가 분업할 수 있도록 `feature`브랜치에서도 각각 `user`브랜치를 추가함

![Untitled Diagram](https://user-images.githubusercontent.com/37282087/97261279-d8048000-1861-11eb-86c0-746d8ab69db1.png)

#### 브랜치별 기능

- `master`: 언제든지 배포가 가능한 상태만을 관리하는 브랜치
- `develop`: 평소에는 이 브랜치를 기반으로 개발을 진행하며 테스트를 완료한 후 `master`브랜치로 병합
- `feature`: 기능을 개발하는 브랜치로 기능 개발을 완료하면 `develop`로 병합
- `user`: 기능을 담당하는 유저의 브랜치로 `feature` 브랜치에서 분기해 유저별 기능 개발 후 `feature` 브랜치로 병합
- `hotfix`: 배포한 버전에서 긴급하게 수정해야 할 필요가 있을 경우 `master`브랜치에서 분기 하여 버그 수정 후 병합