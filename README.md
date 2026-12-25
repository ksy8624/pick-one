# pick-one: 딱 하나 골라줘

"야식 뭐 먹지", "이거 살까 말까", "주말에 어디 가지"처럼 결정을 못 하고 있을 때 쓰는 AI 스킬입니다. Claude용으로 만들었고 ChatGPT와 Gemini에서도 쓸 수 있습니다. 짧고 직설적인 질문으로 후보를 좁힌 뒤 1위부터 4위까지 권하고, 그중 하나를 고르면 끝납니다.

*A Korean-language Claude skill that helps you stop dithering: it asks a few direct questions, ranks up to four options, and lets you pick one.*

## 이렇게 진행돼요

```
나       /pick-one 야식 뭐 먹지
Claude   치킨이랑 국밥 중에 지금 하나만 시킨다면요?      → 국밥
         배달비까지 합쳐서 2만원 넘어도 돼요?            → 2만원 안으로
         매운 걸로 할까요, 안 매운 걸로 할까요?          → 매운 것

         1위 얼큰한 순대국
         2위 고추짬뽕밥
         3위 얼큰돼지국밥
         4위 육개장

         어떤 것으로 할까요?                             → 1위
```

- **먹기:** 못 먹는 것과 알레르기를 확인하고, 배달이나 외식이면 가게까지 찾습니다.
- **사기:** 가격을 확인하고, 필요하면 "사지 않기"나 "기다리기"도 권합니다.
- **하기, 여행:** 기한, 함께 가는 사람, 예산에 맞춰 고릅니다.
- **마음에 안 들면** 종류나 조건부터 다시 고를 수 있습니다.
- **원하면** 결정을 휴대폰으로 보기 좋은 인포그래픽 한 장으로 정리합니다.

## Claude Code에 설치

Claude Code에서 아래 두 줄을 차례로 입력하세요.

```
/plugin marketplace add ksy8624/pick-one
```

```
/plugin install pick-one@pick-one
```

플러그인 없이 쓰려면 `skills/pick-one` 폴더를 `~/.claude/skills/` 아래에 복사하세요.

## 사용

```
/pick-one 저녁 뭐 먹지
/pick-one 무선 이어폰 살까 말까
/pick-one 주말 나들이 인포그래픽
```

플러그인으로 설치했다면 `/pick-one:pick-one`으로 표시될 수 있습니다. "뭐 먹지"처럼 그냥 말해도 스킬이 켜질 수 있습니다.

## ChatGPT와 Gemini에서 쓰기

스킬 내용이 한국어 지시문이라 다른 AI에서도 쓸 수 있습니다. [SKILL.md](skills/pick-one/SKILL.md) 파일 하나만 내려받으세요. 아래 방법은 2026년 12월 25일에 안내 문서로 확인했으며, 직접 실행해 본 것은 아닙니다.

| 어디서 | 방법 |
|---|---|
| Gemini 앱 (만 18세 이상 개인 계정, 무료 가능) | PC 웹에서 Customize > Skills > Create > Upload로 `SKILL.md` 올리기 |
| ChatGPT Business, Enterprise, Edu | Plugins > Plugin Directory > Skills > Add > Upload from your computer |
| ChatGPT 무료, Plus 등 | 프로젝트를 만들어 `SKILL.md`를 파일로 넣고, 지침에 "SKILL.md를 따라줘"라고 적기 |

올린 뒤에는 "pick-one 스킬로 야식 골라줘"처럼 말하세요.

- 선택 버튼 대신 번호가 붙은 글로 물어볼 수 있습니다.
- 가게와 가격을 찾으려면 웹 검색이 되는 상태여야 합니다.
- 인포그래픽은 AI마다 모양이 다르고, 한글이나 숫자가 틀릴 수 있으니 확인하세요.

참고: [OpenAI 스킬 안내](https://help.openai.com/en/articles/20001066-skills-in-chatgpt), [Google 스킬 안내](https://support.google.com/gemini/answer/17094296), [ChatGPT 프로젝트 방법(외부 글)](https://creatorskills.co/blog/how-to-install-chatgpt-skills)

## 알아둘 점

- 가게와 가격을 찾으려면 웹 검색이나 장소 검색 도구가 필요합니다. 배달 가능 여부, 배달비, 현재 가격은 주문하기 전에 직접 확인하세요.
- 주문, 결제, 예약은 대신 하지 않습니다.
- 약이나 치료, 투자, 법적 문제는 대신 결정하지 않습니다.
- 알레르기가 있으면 가게에 재료를 꼭 확인하세요.

## 라이선스

[MIT](LICENSE)
