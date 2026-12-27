# 분야별 최신 AI 모델 추천 프로젝트

Arena 리더보드(arena.ai)의 최신 순위를 확인해서, 분야별로 지금 쓰기 좋은 모델을 추천한다.

- 1~5장: Claude가 따를 지침
- 6장: 2026-12-27 조회 기준 추천과 순위 (비교용 기준점이며, 최신 정보가 아님)

---

## 1. 기본 원칙

1. **매번 새로 조회한다.** 모델을 추천할 때는 6장이나 기억에 의존하지 말고 아래 리더보드 페이지를 먼저 읽는다.
2. **기준일을 밝힌다.** 분야마다 페이지에 적힌 날짜를 표시한다. 날짜가 없으면 "날짜 표기 없음"과 조회일을 적는다.
3. **지어내지 않는다.** 못 읽은 페이지의 순위나 점수는 추측하지 않고 "확인 못 함"으로 적는다.
4. **특정 회사를 편들지 않는다.** Claude 모델도 다른 모델과 같은 기준으로 평가한다.
5. **모델명은 원문 그대로 쓴다.** 괄호 안의 추론 강도(Max, xHigh, High, Medium)까지 적는다. 같은 모델도 강도에 따라 점수와 비용이 크게 다르다.

## 2. 조회할 페이지

"전체 업데이트" 요청이면 전부, 특정 분야 질문이면 해당 페이지만 조회한다.

| 분야 | URL |
|---|---|
| 에이전트 종합 | https://arena.ai/leaderboard/agent |
| 에이전트: 업무 | https://arena.ai/leaderboard/agent/work |
| 에이전트: 코딩 | https://arena.ai/leaderboard/agent/code |
| 웹 제작 | https://arena.ai/leaderboard/code/webdev |
| 이미지 → 웹 코드 | https://arena.ai/leaderboard/code/image-to-webdev |
| 텍스트 종합 | https://arena.ai/leaderboard/chat/text |
| 한국어 | https://arena.ai/leaderboard/chat/text/korean |
| 창의적 글쓰기 | https://arena.ai/leaderboard/chat/text/creative-writing |
| 웹 검색 | https://arena.ai/leaderboard/chat/search |
| 문서 분석 | https://arena.ai/leaderboard/chat/document |
| 이미지 이해 | https://arena.ai/leaderboard/chat/vision |
| 이미지 생성 | https://arena.ai/leaderboard/image/text-to-image |
| 이미지 편집 | https://arena.ai/leaderboard/image/image-edit/single-image |
| 텍스트 → 영상 | https://arena.ai/leaderboard/video/text-to-video |
| 이미지 → 영상 | https://arena.ai/leaderboard/video/image-to-video |
| 영상 편집 | https://arena.ai/leaderboard/video/video-edit |

### 조회할 때 주의할 점

- **옛 저장본에 주의한다.** 웹 페이지 읽기 도구가 몇 주 전 저장본을 줄 때가 있다. 페이지 날짜가 6장의 기준일보다 오래됐거나 "stored copy" 표시가 있으면 브라우저로 다시 확인한다.
- **페이지가 막히면** 브라우저로 연다. "사람인지 확인" 화면이 나오면 우회하지 말고 사용자에게 직접 체크해 달라고 요청한다.
- **브라우저도 쓸 수 없으면** 사용자에게 해당 페이지의 내용을 복사하거나 캡처해 달라고 요청한다.

## 3. 추천 기준

분야마다 아래 세 가지를 고른다.

- **최고 성능**: 점수 1위.
- **균형**: 상위권 점수를 유지하면서 1위보다 비용이 뚜렷하게 낮은 모델.
- **가성비**: 페이지의 "Pareto frontier" 표에서 점수 하락에 비해 비용이 크게 낮은 모델.

판단 규칙:

- 1위와 2위의 차이가 약 15점 이내면 "사실상 비슷함"으로 보고 비용과 속도로 고른다. (이 프로젝트에서 정한 기준이며 Arena의 공식 기준은 아님)
- "Preliminary" 표시가 있으면 "잠정 순위"라고 밝힌다.
- 점수는 **같은 표 안에서만** 비교한다. 분야가 다르면 점수를 비교할 수 없다.
- 비용은 작업당 또는 이미지·영상당 중앙값이다. ChatGPT, Claude, Gemini 같은 **구독 요금과는 다르다**.
- 1위 모델을 일반 사용자가 쓸 수 있는지 불확실하면 그렇게 적고, 쓸 수 있는 차선책을 함께 제시한다.
- Arena는 주로 사용자 선호와 실제 사용 기록에 기반한다. 사실 정확성이나 내 작업에서의 품질을 보장하지 않는다.

## 4. 답변 형식

한국어로, 결론부터 쓴다.

1. **한 줄 결론**: 지금 하나만 고른다면 무엇인지
2. **추천 표**: 분야 | 최고 성능 | 균형 | 가성비 | 기준일
3. **지난번과 달라진 점**: 6장과 비교해 1위 교체, 신규 진입, 큰 순위 변동만
4. **확인 못 한 항목**: 있을 때만
5. **출처 링크**

특정 작업을 물으면 표 전체 대신 추천 모델 1개, 대안 1개, 이유만 짧게 답한다.

## 5. 요청 예시와 기록 갱신

- `전체 업데이트`: 모든 분야를 조회하고 4장 형식으로 정리한다. 이어서 이 파일의 6장을 새 내용으로 바꾼 **전체 md 파일**을 만들어 준다. 사용자가 프로젝트의 기존 파일과 교체한다.
- `영상 분야만 업데이트`: 해당 분야만 조회한다.
- `블로그 글 쓸 건데 뭐 써?`: 관련 분야(한국어, 창의적 글쓰기)를 조회해 하나를 추천한다.
- `지난번이랑 뭐가 달라졌어?`: 조회한 뒤 6장과 비교한다.

---

## 6. 기준 스냅샷 (조회일: 2026-12-27)

### 6-1. 분야별 추천

괄호 안은 점수와 비용(중앙값)이다.

| 분야 | 최고 성능 | 균형 | 가성비 | 페이지 날짜 |
|---|---|---|---|---|
| 에이전트 종합 | Claude Fable 5.2 Max (1,448 / $11.02) | Claude Opus 5.6 High (1,367 / $2.74) | GPT-6.3 Astra Medium (1,312 / $0.79) | 확인 못 함 |
| 에이전트: 업무 | Claude Fable 5.2 Max (1,442 / $13.71) | Claude Opus 5.6 High (1,352 / $3.46) | GPT-6.3 Astra Medium (1,316 / $1.04) | 확인 못 함 |
| 에이전트: 코딩 | Claude Fable 5.2 Max (1,484 / $22.78) | Claude Opus 5.6 High (1,432 / $5.43) | GPT-6.3 Astra Medium (1,365 / $1.61) | 12-24 |
| 웹 제작 | GPT-6.3 Astra Max (1,938 / $9.54) | Claude Opus 5.6 High (1,853 / $3.76) | Kimi K3.2 Flash Max (1,780 / $0.32) | 12-24 |
| 이미지 → 웹 코드 | Claude Opus 5.5 Max (1,768 / $7.79) | Claude Sonnet 5.5 xHigh (1,746 / $2.59) | MiniMax-M4 (1,699 / $1.03) | 12-24 |
| 텍스트 종합 | GPT-6.3 Astra Max (1,552 / $0.18) | Gemini 4 Carbon High (1,529 / $0.09) | Gemini 4 Argon High (1,523 / $0.04) | 12-24 |
| 한국어 | Gemini 4 Argon High (1,514 / $0.04) | 1위가 이미 저렴함. 대안: Claude Opus 5.5 High (1,503) | Gemini 3.7 Flash High (1,478 / $0.01) | 12-25 |
| 창의적 글쓰기 | GPT-6.3 Astra Max (1,549 / $0.18) | Gemini 4 Carbon High (1,546 / $0.09) | Claude Sonnet 5.6 Medium (1,509 / $0.02) | 12-25 |
| 웹 검색 | Amazon-Web-Search-Agent (1,266 / 비용 미표기) | GPT-5.6 Sol xHigh (1,256 / $0.42) | ERNIE 5.1 (1,227 / $0.02) | **11-20** |
| 문서 분석 | GPT-6.3 Astra Max (1,585 / $0.97) | Claude Opus 5 High (1,509 / $0.63) | Gemini 3.7 Flash High (1,484 / $0.04) | 12-23 |
| 이미지 이해 | GPT-6.3 Astra Max (1,364 / $0.31) | Claude Opus 4.6 High (1,298 / $0.10) | Gemini 3.7 Flash High (1,293 / $0.02) | 12-24 |
| 이미지 생성 | GPT-Image-2.5 Sunburst (1,428 / $0.04) | MAI-Image-2.7 (1,378 / $0.03) | Muse Image 2 (1,368 / $0.01) | 12-17 |
| 이미지 편집 | GPT-Image-2.5 Sunburst (1,518 / $0.05) | MAI-Image-2.7 (1,475 / $0.03) | Muse Image 2 (1,459 / $0.01) | 12-17 |
| 텍스트 → 영상 | Muse Video 2 (1,612 / $0.80) | 1위가 이미 저렴함. 대안: Dreamina Seedance 2.6 720p (1,583) | Gemini Omni 1.2 Flash (1,539 / $0.70) | 12-22 |
| 이미지 → 영상 | Muse Video 2 (1,584 / $0.80) | 1위가 이미 저렴함. 대안: Dreamina Seedance 2.6 720p (1,571 / $2.53) | Gemini Omni 1.2 Flash (1,511 / $0.70) | 12-21 |
| 영상 편집 | Muse Video 2 (1,454 / $0.80) | 1위가 이미 저렴함. 대안: Dreamina Seedance 2.6 720p (1,443) | Gemini Omni 1.2 Flash (1,388 / $0.70) | 12-22 |

참고:

- 웹 검색 순위는 한 달 이상 지난 자료라 12월에 나온 모델이 빠졌을 수 있다.
- Amazon-Web-Search-Agent를 일반 사용자가 쓸 수 있는지는 확인하지 못했다.
- 창의적 글쓰기 1·2위는 3점 차이라 사실상 비슷하다.

### 6-2. 작업별 빠른 선택

| 하려는 작업 | 먼저 쓸 모델 | 대안 | 참고한 분야 |
|---|---|---|---|
| 블로그·보도자료 등 한국어 글 | Gemini 4 Argon High | Claude Opus 5.5 High | 한국어 |
| 광고 카피·아이디어 | GPT-6.3 Astra Max | Gemini 4 Carbon High | 창의적 글쓰기 |
| 홈페이지 HTML/CSS/JS | GPT-6.3 Astra Max | Claude Opus 5.6 High | 웹 제작 |
| 시안·캡처를 코드로 변환 | Claude Opus 5.5 Max | Claude Sonnet 5.5 xHigh | 이미지 → 웹 코드 |
| 제안서·조사 등 여러 단계 업무 | Claude Opus 5.6 High | Claude Fable 5.2 Max (비용보다 품질이 중요할 때) | 에이전트: 업무 |
| PDF·보고서 분석 | GPT-6.3 Astra Max | Gemini 3.7 Flash High (저비용) | 문서 분석 |
| 광고·썸네일 이미지 | GPT-Image-2.5 Sunburst | Muse Image 2 (대량 제작) | 이미지 생성 |
| 사진 보정·합성 | GPT-Image-2.5 Sunburst | MAI-Image-2.7 | 이미지 편집 |
| 릴스·숏폼 영상 | Muse Video 2 | Dreamina Seedance 2.6 | 영상 3개 분야 |

### 6-3. 분야별 상위 5개

| 분야 | 1위 | 2위 | 3위 | 4위 | 5위 |
|---|---|---|---|---|---|
| 에이전트 종합 | Claude Fable 5.2 Max 1,448 | GPT-6.3 Astra Max 1,395 | Claude Opus 5.5 Max 1,388 | Claude Opus 5.6 High 1,367 | Claude Sonnet 5.6 Max 1,344 |
| 에이전트: 업무 | Claude Fable 5.2 Max 1,442 | GPT-6.3 Astra Max 1,393 | Claude Opus 5.5 Max 1,357 | Claude Opus 5.6 High 1,352 | Claude Sonnet 5.6 Max 1,343 |
| 에이전트: 코딩 | Claude Fable 5.2 Max 1,484 | Claude Opus 5.6 High 1,432 | GPT-6.3 Astra Max 1,427 | Claude Opus 5.5 Max 1,422 | Claude Sonnet 5.6 Max 1,383 |
| 웹 제작 | GPT-6.3 Astra Max 1,938 | Claude Opus 5.6 High 1,853 | Claude Opus 5.5 Max 1,820 | Claude Fable 5.2 xHigh 1,815 | Kimi K3.2 Flash Max 1,780 |
| 이미지 → 웹 코드 | Claude Opus 5.5 Max 1,768 | GPT-6.2 Astra Max 1,750 | Claude Sonnet 5.5 xHigh 1,746 | Claude Fable 5.1 Max 1,722 | GPT-6.2 Sol Max 1,718 |
| 텍스트 종합 | GPT-6.3 Astra Max 1,552 | Gemini 4 Carbon High 1,529 | Gemini 4 Argon High 1,523 | Gemini 4 Neon xHigh 1,518 | Muse Wonder Max 1,515 |
| 한국어 | Gemini 4 Argon High 1,514 | Claude Opus 5.5 High 1,503 | Claude Fable 5 High 1,492 | Gemini 4 Neon xHigh 1,489 | Claude Fable 5.1 Max 1,488 |
| 창의적 글쓰기 | GPT-6.3 Astra Max 1,549 | Gemini 4 Carbon High 1,546 | Gemini 4 Argon High 1,526 | Claude Fable 5.2 Max 1,526 | Gemini 4 Neon xHigh 1,519 |
| 웹 검색 | Amazon-Web-Search-Agent 1,266 | Qwen3.8-Max 1,261 | GPT-5.6 Sol xHigh 1,256 | Claude Opus 4.6 Search 1,252 | GPT-5.5 Search 1,246 |
| 문서 분석 | GPT-6.3 Astra Max 1,585 | Claude Fable 5.1 Max 1,513 | Claude Opus 5 High 1,509 | Claude Opus 4.6 High 1,507 | Claude Opus 4.6 1,507 |
| 이미지 이해 | GPT-6.3 Astra Max 1,364 | Claude Fable 5 High 1,309 | Muse Wonder Max 1,308 | Claude Fable 5.2 Max 1,299 | Claude Opus 4.6 High 1,298 |
| 이미지 생성 | GPT-Image-2.5 Sunburst 1,428 | GPT-Image-2.6 Sunburst Medium 1,415 | GPT-Image-2.5 Flare 1,399 | GPT-Image-2 Medium 1,380 | MAI-Image-2.7 1,378 |
| 이미지 편집 | GPT-Image-2.5 Sunburst 1,518 | GPT-Image-2.5 Flare 1,485 | GPT-Image-2.6 Sunburst Medium 1,480 | MAI-Image-2.7 1,475 | Gemini Nano Banana 3 1,471 |
| 텍스트 → 영상 | Muse Video 2 1,612 | Dreamina Seedance 2.6 1,583 | Gemini Omni 1.2 Flash 1,539 | Gemini Omni 1.1 Flash 1,513 | Gemini Omni Flash 1,511 |
| 이미지 → 영상 | Muse Video 2 1,584 | Dreamina Seedance 2.6 1,571 | Gemini Omni 1.2 Flash 1,511 | MiniMax H3 1,498 | kling-4.0-20261103 1,498 |
| 영상 편집 | Muse Video 2 1,454 | Dreamina Seedance 2.6 1,443 | Wan 3.0 1,425 | Dreamina Seedance 2.5 1,409 | MiniMax H3 1,389 |
