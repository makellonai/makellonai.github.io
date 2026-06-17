# AI 활용 매뉴얼

이 매뉴얼은 닥스메디 임직원이 업무에 AI(주로 Claude)를 제대로 활용하도록 돕는 전사 교육 자료입니다. AI의 작동 원리부터 프롬프트 작성법, 데이터 처리, 직무별 실전 워크플로까지 다룹니다.

> **참고:**
> 이 웹 매뉴얼은 인쇄용 합본 PDF와 **같은 내용**입니다. 검색(`Ctrl`/`Cmd` + `K`)으로 바로 찾고, 여러분의 Claude에게 이 페이지 주소를 주면 내용을 그대로 읽어옵니다.

## 처음이라면 — 30분 코스

순서대로 30분이면 기본기를 잡습니다.

1. **5분 · 어디서 켤지 정하기**

   [5장. Claude의 4가지 진입점](https://makellonai.github.io/ai/ch05.md)

2. **10분 · 프롬프트 4원칙**

   [6장. 프롬프트의 4원칙](https://makellonai.github.io/ai/ch06.md) — 고장 진단 + 3단계 실전 비교까지

3. **5분 · 보내도 되는 정보 / 안 되는 정보**

   [17장. 입력 가이드라인](https://makellonai.github.io/ai/ch17.md)

4. **5분 · 결과 검증과 책임**

   [18장. 결과의 책임](https://makellonai.github.io/ai/ch18.md)

5. **5분 · 치트시트 인쇄**

   [부록 B. 빠른 참조 카드](https://makellonai.github.io/ai/apx-b.md) — 책상 옆에 두기


## 직무별 추천 동선


  - **마케팅**: 6 → 7 → 11 → 12 → 15 → 18 → 14 (프롬프트, 자동화, 디자인, 이미지/영상, 추천 AI, 책임, Skills)

  - **영업**: 6 → 7 → 9 → 17 → 18 → 19 → 14 (프롬프트, 자동화, 리서치, 입력 가이드, 책임, FAQ, Skills)

  - **기획 / 전략**: 6 → 8 → 9 → 11 → 16 → 18 → 14 (프롬프트, 데이터, 리서치, 디자인, 모델 선택, 책임, Skills)

  - **일반 사무**: 5 → 6 → 7 → 17 → 19 → 14 (진입점, 프롬프트, 자동화, 입력 가이드, FAQ, Skills)



> **팁:**
> 어느 직무든 **6장(프롬프트)** + **17, 18장(안전, 책임)** + **14장(Skills)** 은 공통 필수입니다. 기능을 한 업무로 엮는 종합 실전은 [23장. 직무별 워크플로](https://makellonai.github.io/ai/ch23.md)에 있습니다.

## 전체 구성

| 부 | 챕터 | 주제 |
|---|---|---|
| 1부. AI 이해 | [1](https://makellonai.github.io/ai/ch01.md) / [2](https://makellonai.github.io/ai/ch02.md) / [3](https://makellonai.github.io/ai/ch03.md) | 원리, 토큰, 입력 언어 |
| 2부. Claude 소개 | [4](https://makellonai.github.io/ai/ch04.md) / [5](https://makellonai.github.io/ai/ch05.md) | 정체성, 진입점 |
| 3부. 기본 사용 | [6](https://makellonai.github.io/ai/ch06.md) / [7](https://makellonai.github.io/ai/ch07.md) / [8](https://makellonai.github.io/ai/ch08.md) / [8B](https://makellonai.github.io/ai/ch08b.md) / [9](https://makellonai.github.io/ai/ch09.md) | 프롬프트, 자동화, 데이터, 엑셀, 리서치 |
| 4부. 확장 사용 | [10](https://makellonai.github.io/ai/ch10.md) / [11](https://makellonai.github.io/ai/ch11.md) / [12](https://makellonai.github.io/ai/ch12.md) / [13](https://makellonai.github.io/ai/ch13.md) / [14](https://makellonai.github.io/ai/ch14.md) | MCP, Design, 이미지/영상, Cowork, Skills |
| 5부. 도구 선택 | [15](https://makellonai.github.io/ai/ch15.md) / [16](https://makellonai.github.io/ai/ch16.md) | 추천 AI, 모델 선택 |
| 6부. 안전과 책임 | [17](https://makellonai.github.io/ai/ch17.md) / [18](https://makellonai.github.io/ai/ch18.md) / [19](https://makellonai.github.io/ai/ch19.md) | 입력, 책임, FAQ |
| 7부. 심화 (선택) | [20](https://makellonai.github.io/ai/ch20.md) / [21](https://makellonai.github.io/ai/ch21.md) | 컨텍스트/확률, 추론/안전 |
| 8부. 웹 데이터와 AI 노출 | [22](https://makellonai.github.io/ai/ch22.md) | 크롤링, 공식 API, GEO |
| 9부. 실전 종합 | [23](https://makellonai.github.io/ai/ch23.md) | 직무별 워크플로 |
| 10부. 로컬 LLM | [24](https://makellonai.github.io/ai/ch24.md) | 내 PC에서 돌리는 AI |
| 부록 | [A](https://makellonai.github.io/ai/apx-a.md) / [B](https://makellonai.github.io/ai/apx-b.md) / [C](https://makellonai.github.io/ai/apx-c.md) / [D](https://makellonai.github.io/ai/apx-d.md) | 용어집, 치트시트, 프롬프트, 출처 |

> **정보:**
> 막히면 → [19장 FAQ](https://makellonai.github.io/ai/ch19.md)를 먼저, 그래도 막히면 해당 챕터를 보세요. 용어가 낯설면 [부록 A 용어집](https://makellonai.github.io/ai/apx-a.md).
