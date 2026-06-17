# 부록 A. 용어집 (Glossary)

> 본문에 나오는 핵심 용어를 가나다순으로 정리.
> 본문에서 ★ 표시가 붙은 용어는 여기서 찾을 수 있습니다.

---

## 한글

### **검증(Verification)**
AI의 답변이 사실인지 1차 출처에서 다시 확인하는 행위. → 9장, 18장

### **공식 MCP 커넥터**
서비스 제공사가 직접 만든 검증된 MCP 서버. 2026-05 기준 Higgsfield, ElevenLabs, Figma 등. → 10장, 15장

### **권한 범위(Scope)**
커넥터, Cowork에 부여하는 접근 권한의 범위. 최소화 원칙 권장. → 10장, 13장

### **노코드(No-code)**
프로그래밍 없이 자연어, 클릭만으로 도구를 다루는 방식. MCP 커넥터의 핵심 가치. → 10장

### **다음 토큰 예측(Next Token Prediction)**
LLM이 답변을 만드는 기본 원리. 통계적으로 가장 자연스러운 다음 단어를 한 단어씩 골라 이어붙임. → 1장

### **데이터 학습 정책**
입력된 데이터가 모델 학습에 쓰이는지 여부. Claude for Teams는 기본값으로 학습 안 함. → 17장

### **마스킹(Masking)**
민감정보를 가리거나 대체하는 처리. 예: "010-XXXX-XXXX". → 17장

### **멀티모달(Multimodal)**
텍스트뿐 아니라 이미지, 소리 등 여러 형태의 입력을 처리하는 능력. → 2장

### **모델(Model)**
AI의 "두뇌"에 해당하는 학습된 시스템. Claude는 Opus 4.8, Sonnet 4.6, Haiku 4.5 등. → 16장

### **환각(Hallucination)**
AI가 사실인 것처럼 자신 있게 거짓을 말하는 현상. → 1장, 9장

---

## 알파벳

### **Artifacts**
Claude.ai에서 코드, 문서, 차트 등 결과물을 별도 창에 띄워 편집할 수 있는 기능.

### **Claude Code**
Anthropic 공식 개발자용 코딩 에이전트. Teams Premium 좌석 필요. → 5장

### **Claude Design**
프롬프트로 슬라이드, 프로토타입을 생성하는 Anthropic 공식 도구. 2026-04-17 출시. → 11장

### **Code Execution Tool**
Claude가 샌드박스에서 Python, bash를 실행해 데이터 분석, 계산을 수행하는 내장 도구. → 3장, 8장

### **CommonMark**
마크다운 표준 규격. → 3장

### **Cowork**
Claude 데스크탑 앱의 모드. 내 PC의 지정 폴더에 접근해 파일을 만들고 수정. Teams Premium 좌석 필요. → 13장

### **Cursor**
개발자용 AI 코드 에디터 (서드파티).

### **Cutoff (Knowledge Cutoff)**
모델 학습 데이터의 마감 시점. 이후 정보는 학습되지 않음. → 1장

### **ElevenLabs**
한국어를 지원하는 자연스러운 TTS, 음성 클로닝 서비스. 공식 MCP 보유. → 15장

### **Figma**
디자인 협업 도구. 2026-02 Claude Code용 공식 MCP 발표. → 15장

### **Gemini**
Google DeepMind의 AI. 2026-05 기준 Gemini 3.5 Flash / Gemini 3 Pro. → 4장

### **GPT-5.5**
OpenAI ChatGPT의 2026-04~05 출시 모델. → 4장

### **Haiku**
Claude의 가장 가볍고 빠른 모델 (4.5). → 16장

### **Higgsfield**
영상, 이미지 생성 통합 MCP 커넥터. Veo, Sora, Kling, Seedance 등 호출 가능. → 10장, 12장

### **JSON**
컴퓨터끼리 데이터를 주고받는 표준 텍스트 형식. → 3장

### **Kling**
Kuaishou의 영상 생성 모델. 3.0은 네이티브 4K 60fps. → 12장

### **LLM (Large Language Model)**
대규모 언어 모델. Claude, ChatGPT, Gemini 모두 LLM. → 1장

### **Markdown (MD)**
글의 서식을 기호로 표현하는 텍스트 형식. AI 친화. → 3장

### **MCP (Model Context Protocol)**
Claude와 외부 서비스가 안전하게 소통하기 위한 표준 프로토콜. → 10장

### **Midjourney**
미적 완성도 높은 이미지 생성 도구. → 15장

### **MiniMax Hailuo**
영상 생성 모델. Higgsfield 경유. → 12장

### **Opus**
Claude의 가장 똑똑한 모델 (4.8). → 16장

### **Patch (이미지 패치)**
이미지를 토큰화할 때 잘라내는 작은 사각형 영역. → 2장

### **PPTX**
PowerPoint 파일 형식. Claude Design에서 내보내기 가능. → 11장

### **Project (Claude Projects)**
팀이 공유하는 지식, 자료 묶음. Teams에서 활용. → 5장

### **Prompt (프롬프트)**
AI에게 주는 지시문. → 6장

### **Prompt Engineering**
원하는 결과를 얻기 위해 프롬프트를 설계하는 기술. → 6장

### **Push-to-talk**
음성 입력 방식 중 버튼을 누르고 말한 뒤 떼면 전송하는 방식. Claude 음성 기능의 현재 방식. → 2장

### **Python**
AI, 데이터 분석의 사실상 표준 프로그래밍 언어. Claude의 Code Execution 도구가 사용. → 3장

### **Runway**
영상 생성, 편집 AI 도구. Gen-4 모델. → 15장

### **Seedance**
ByteDance의 영상 생성 모델. 2.0은 텍스트+이미지+오디오+영상 4모달, 네이티브 오디오 지원. → 12장

### **Sonnet**
Claude의 균형형 모델 (4.6). 일상 작업 기본값. → 16장

### **Sora**
OpenAI의 영상 생성 모델. Higgsfield 경유 가능. → 12장

### **Suno**
가사, 반주, 보컬을 한 번에 생성하는 음악 AI. → 15장

### **TTS (Text-to-Speech)**
글을 음성으로 변환하는 기술. → 15장

### **Token (토큰)**
AI가 처리하는 최소 단위. 사람의 "글자 또는 단어 조각"에 해당. → 2장

### **Udio**
음악 생성 AI. Suno와 양대 산맥. → 15장

### **v0 (Vercel)**
프롬프트로 React UI 코드를 생성하는 도구. → 15장

### **Veo**
Google의 영상 생성 모델. Higgsfield 경유. → 12장

### **Wan**
영상 생성 모델 (Higgsfield 경유). → 12장

---
