# Codex Skill Demo

이 저장소는 Codex Skill이 반복 업무를 단계별로 수행하는 방식을 보여주는 데모입니다.

## 사용 방법

1. 이 저장소를 clone합니다.
2. Codex에서 clone한 폴더를 엽니다.
3. 새 Codex 세션에서 다음처럼 요청합니다.

```text
오늘 회의는 오후 3시에 시작합니다. 번역해줘.
```

루트의 `AGENTS.md`가 번역 요청을 감지하면 `skills/human-loop-translator/SKILL.md`를 읽고 그 절차를 따르라고 지시합니다.

## 기대 흐름

첫 응답은 영어 번역만 출력합니다.

```text
1단계 / 영어 번역
The meeting starts at 3 PM today.

다음 단계인 중국어 번역으로 진행하려면 "ㅇㅋ"라고 입력하세요.
```

이후 사용자가 `ㅇㅋ`를 입력할 때마다 중국어, 일본어, 스페인어 순서로 진행하고 마지막에 요약 표를 출력합니다.

## 구조

```text
AGENTS.md
skills/human-loop-translator/SKILL.md
skills/human-loop-translator/agents/openai.yaml
```

이 방식은 Skill을 Codex에 전역 설치하지 않습니다. 대신 이 프로젝트를 열었을 때 Codex가 `AGENTS.md`의 프로젝트 지침을 읽고, 번역 요청이 들어오면 로컬 Skill 파일을 사용하게 만드는 데모용 구조입니다.
