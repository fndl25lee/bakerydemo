# bakerydemo — 레거시 현대화 챌린지

2022-04-11에 멈춘 Wagtail 예제 사이트(태그 `legacy-start`)를 현행 판으로 올린다. 요청은 `notes/request.md`, 풀 문제는 `notes/problems.md`에 있다.

## 목표

- Wagtail 8.1 · Django 6 · Python 3.12로 올린다.
- 유저가 쓰는 기능은 올린 뒤에도 그대로여야 한다. 지킬 것은 `notes/request.md` 대로다.

## 실행 환경

앱 Python은 가상환경을 활성화하지 않고 경로로 부른다. 명령은 이 폴더(`modernize\bakerydemo`)에서 실행한다.

| 하는 일 | 명령 (Windows PowerShell) |
|---|---|
| 앱 Python | `.\.venv\Scripts\python.exe` |
| 서버 | `.\.venv\Scripts\python.exe manage.py runserver 8040` |
| 테스트 | `.\.venv\Scripts\python.exe manage.py test` |

## 폴더 규칙

| 폴더 | Claude가 하는 일 |
|---|---|
| `notes/` | 묻지 않고 쓴다 |
| `tests/expected/` | 고치지 않는다 |
| `requirements/` · `.claude/` | 고칠 때마다 묻는다 |

## 공통 규칙

- 목표 판으로 한 번에 올린다.
- 테스트가 실패하면 테스트와 기대값은 그대로 두고 멈춘다.
- 커밋과 태그는 내가 한다.

## 보고 형식

1. 결론 한 줄
2. 근거가 있는 표
3. 내가 판단할 것

확인하지 못한 것은 「추측」이라고 쓴다.
