## Wanna-V Git Branch 전략

### Branch Type

- Git Branch 전략 사용

```
1) main: 운영 환경에 배포하여 제품으로 출시될 수 있는 브랜치
2) develop: 다음 출시 버전을 개발하는 브랜치 (main 브랜치로 merge)
3) feature: 기능을 개발하는 브랜치 (develop 브랜치로 merge)
```

### Branch Naming
- `develop` 브랜치 내에서 feature 브랜치를 생성할 것
```
- Convention: feature/{feature-name}
- Example: feature/review
```

### PR Rules
- PR을 올린 후 `1명 이상의 승인`이 필요합니다.
- 매일 18시 회의로 통해 승인된 PR을 확인 후 merge 합니다. (팀장에게 최우선 권한)
- 긴급한 경우 개별적으로 merge 요청이 가능합니다.
- UI 작업 시 PR에 `변경된 UI의 스크릿샷`을 포함하도록 합니다.