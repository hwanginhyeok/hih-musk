# hih-musk

## 한국어

일이 왜 느린지, 왜 비싼지, 애초에 필요한 일인지 따지는 작업 도구입니다. 빠르게 만들기 전에 **지울 것부터** 찾습니다.

머스크가 인터뷰에서 직접 말한 다섯 단계에, 앞에서 꼭 필요했던 세 단계를 우리가 더했습니다.

### 쓰는 법

1. 이 폴더를 스킬 폴더에 넣습니다. Claude Code는 `~/.claude/skills/hih-musk`, Codex는 `~/.codex/skills/hih-musk`입니다.
2. 이렇게 말합니다. "hih-musk로 이 일이 왜 오래 걸리는지 봐 줘."
3. 아는 숫자(걸린 시간, 비용, 실패 횟수)를 같이 주면 결과가 정확해집니다.

결과는 한 장입니다. 막힌 곳 하나, 지울 목록, 남길 목록, 바로 다음 할 일 하나.

### 8단계

| 순서 | 하는 일 | 남는 것 | 누구 방법 |
| --- | --- | --- | --- |
| 1 | 1원칙: 확실한 사실과 짐작을 나눈다 | 사실·짐작 목록 | 우리가 더함 |
| 2 | 시스템 지도: 들어와서 나갈 때까지 그린다 | 단계, 담당, 기다리는 곳 | 우리가 더함 |
| 3 | 병목: 재 보고 막힌 곳 하나를 고른다 | 숫자와 출처 | 우리가 더함 |
| 4 | 요구 의심: 누가 시킨 일인지 이름을 적는다 | 이름 붙은 요구 목록 | 머스크 |
| 5 | 삭제: 없애 본다 | 지울 목록, 되돌리는 법 | 머스크 |
| 6 | 단순하게: 남은 것만 다듬는다 | 더 단순한 구조 | 머스크 |
| 7 | 빠르게: 한 바퀴 도는 시간을 줄인다 | 전후 시간 | 머스크 |
| 8 | 자동화: 마지막에 한다 | 맡길 일, 고장 신호 | 머스크 |

4단계와 5단계가 비어 있으면 6단계로 넘어가지 않습니다. 없어야 할 것을 다듬는 일이 가장 흔한 실수이기 때문입니다.
1원칙 자체는 머스크도 여러 번 말했습니다. 여기서는 다섯 단계 앞에 따로 세웠다는 뜻입니다.

### 출처

- Y Combinator, 2025-06-19, first principles: https://www.youtube.com/watch?v=cFIlta1GkiE (25:55)
- Everyday Astronaut, “Starbase Tour with Elon Musk [PART 1 // Summer 2021]”: https://www.youtube.com/watch?v=t705r8ICkRw (requirements 13:29, delete and optimize 16:51, automate 21:46)
- Lex Fridman Podcast #438, 2024: https://www.youtube.com/watch?v=Kbk9BiPhm7o (requirements 44:08, speed 48:01)

만든 사람: 빌더황 (Builder Hwang), AI로 만드는 사람.

이 도구는 Elon Musk 또는 그가 소유하거나 운영하는 회사가 만들지 않았고, 그들과 제휴하지 않았습니다.

## English

`hih-musk` is a first-principles method for analyzing systems and recurring work: find one evidenced bottleneck, question requirements, delete waste, simplify, shorten the cycle, and automate last. Apply it to our own systems by the same rules.

Copy or link the `hih-musk` folder into the skills folder for Claude Code or Codex. Call it with a request such as “Use hih-musk to analyze this workflow,” and provide the problem and known measurements. The five steps of requirements, deletion, simplification/optimization, acceleration, and automation are attributed to Elon Musk; first principles, system mapping, and bottleneck measurement are our additions. Sources and timestamps are listed above.

Made by Builder Hwang, a person who makes things with AI. Not made by or affiliated with Elon Musk or his companies.
