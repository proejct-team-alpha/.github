# HMS 기여 가이드

이 가이드는 `proejct-team-alpha` 조직의 모든 레포에 적용됩니다.

## 브랜치 전략

- `master` — 항상 배포 가능한 상태
- `feat/<short-name>` — 신규 기능
- `fix/<short-name>` — 버그 수정
- `docs/<short-name>` — 문서·ADR
- `chore/<short-name>` — 빌드·CI·잡일

## 커밋 컨벤션 (Conventional Commits)

```
<type>(<scope>): <subject>

[optional body]
```

**type**: `feat` · `fix` · `docs` · `chore` · `refactor` · `test` · `style`
**scope** 예시: `reservation` · `treatment` · `inventory` · `llm` · `auth` · `profile`

예시:
- `feat(reservation): add non-member symptom-based booking`
- `fix(llm): handle empty symptom input`
- `docs(decisions): ADR-0002 Why Hybrid AI`

## PR 규칙

1. 1 PR = 1 목적. 5개 파일 넘으면 분할 검토.
2. PR 본문은 자동 채워지는 템플릿(`PULL_REQUEST_TEMPLATE.md`)을 따른다.
3. 모든 PR은 머지 전 최소 1인 리뷰 통과.
4. 테스트가 깨진 PR은 머지 금지.

## 이슈 작성

- 버그: `bug_report.yml` 폼 사용
- 신기능 제안: `feature_request.yml` 폼 사용
- 빈 이슈는 비활성화. 질문·아이디어 단계는 PR 본문이나 Discussions 사용.

## 로컬 개발 (`hms` 레포 기준)

```bash
# 백엔드
./gradlew bootRun
# Python LLM (별도 터미널)
cd python-llm && uvicorn app.main:app --reload
```

자세한 설정은 [hms/README.md](https://github.com/proejct-team-alpha/hms) 참조.
