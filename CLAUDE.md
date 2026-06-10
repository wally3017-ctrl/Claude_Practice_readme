# CLAUDE.md

## 프로젝트 개요

Git과 GitHub 실습 프로젝트입니다. 브랜치 전략, 커밋 컨벤션, PR 워크플로우 등 Git/GitHub 사용법을 익히는 것이 목적입니다.

## 작업 규칙

- 브랜치명은 `feature/설명` 형식 사용

## 커밋 컨벤션

커밋 작성 시 [docs/Commit_convention.md](docs/Commit_convention.md) 규칙을 따릅니다.

- type은 앞뒤로 대괄호(`[]`)로 감싸서 작성
- subject는 50자 이내로 간결하게 작성
- 마침표 없이 끝내기
- 한국어로 작성

예시:
```
[feat]: 로그인 기능 추가
[fix]: 버튼 클릭 시 오류 수정
[docs]: README 설치 방법 업데이트
```

## Claude에게

- 커밋 메시지 작성 시 반드시 위 컨벤션 형식 적용
- Git 명령어 제안 시 PowerShell 문법 기준으로 작성
