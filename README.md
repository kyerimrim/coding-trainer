# coding-trainer

학습 노트나 예제 파일을 읽고, 주석으로 작성 순서만 알려 주는 **빈칸형 코딩 실습 파일**을 만들어 주는 Claude Code 스킬입니다. 코드는 직접 쓰고, 막히면 정답 파일과 테스트로 확인합니다.

## 설치

저장소를 전역 스킬 폴더에 `coding-trainer`라는 이름으로 내려받습니다.

```bash
git clone https://github.com/kyerimrim/coding-trainer.git ~/.claude/skills/coding-trainer
```

Windows에서는 `C:\Users\<사용자>\.claude\skills\coding-trainer\`에 `SKILL.md`가 놓이면 됩니다. 설치 후 새 세션을 열면 `/coding-trainer`가 목록에 나타납니다.

## 사용법

실습 파일을 만들고 싶은 작업 경로로 이동한 뒤 실행합니다.

```
/coding-trainer <파일 경로> [초급|중급]
```

예시:

```
/coding-trainer notes/groq.md 중급
```

- 난이도를 생략하면 `초급`입니다.
- 경로가 없거나 파일을 찾을 수 없으면 만들지 않고 되묻습니다.
- 한 파일에 주제가 여러 개면 한 번에 하나만 실습으로 만들고, 나머지는 후보로 알려 줍니다.
- 이 스킬은 `/coding-trainer`로 직접 부를 때만 실행됩니다.

## 난이도

| 항목 | 초급 | 중급 |
|---|---|---|
| 단계 주석 | 5~6개, 함수명과 인자까지 힌트 | 3~4개, 함수명은 생략 |
| 코드 분량 | 함수 1~2개 | 함수 2~3개, 오류 처리 포함 |
| 테스트 | 정상 동작만 확인 | 정상 동작과 오류 상황(mock) 확인 |

## 만들어지는 파일

현재 작업 경로 아래에 `coding_trainer/` 폴더가 생깁니다.

```
coding_trainer/
├─ README.md                      # 실습 목표와 실행 명령어를 누적 기록
├─ training_01_주제.py             # 실습 파일 (빈칸형)
├─ training_01_주제_solution.py    # 정답 파일
└─ tests/
   └─ test_training_01_주제.py     # pytest 테스트 (외부 API는 mock)
```

번호는 기존 파일을 보고 이어서 매기며, 기존 파일은 덮어쓰지 않습니다.

## 참고

- 생성한 파일의 실행과 `pytest` 검증은 스킬이 자동으로 하지 않습니다. 직접 실행해서 확인합니다.
- 실습에 필요한 패키지는 `coding_trainer/README.md`에 적어 주기만 하고 설치하지 않습니다.
- API 키는 `.env`에 두고 `python-dotenv`로 불러오게 안내합니다. 키를 코드에 쓰거나 커밋하지 않습니다.
