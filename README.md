# 모아봇 (정책 분야) — 「모두의 아이디어」 아이디어 고도화 프로그램 안내 챗봇

> 정책 분야 가이드북(`(정책)..._260601.docx`)을 100% 충실 변환한 MD를 지식베이스로 사용하는 안내 챗봇.
> 기술판 `moabot/`과 동일한 구조·디자인, 내용만 정책 분야로 교체.

## 구성

```
moabot-policy/
├── index.html            ← 챗봇 UI (기술판과 동일, 정책 텍스트)
├── logo-white.png        ← 흰색 녹아웃 로고
├── package.json          ← @anthropic-ai/sdk
├── vercel.json           ← functions(api/chat.js) + 보안 헤더
├── preset_answers.json   ← 정책 고정 질문 15개(5범주) — 모델 호출 없이 즉시 응답
├── .gitignore
├── README.md
└── api/
    ├── chat.js           ← Vercel Serverless (Claude Haiku 4.5 + Prompt Caching + 자체 점검 + fallback)
    ├── guidebook.md      ← 정책 가이드북 충실 변환본(지식베이스)
    └── preset_answers.json
```

## 배포 정보

- GitHub: `hbb302/moabot-policy`
- Vercel: https://moabot-policy.vercel.app
- 가이드북(정책) 연동: https://moduidea-policy-guidebook.vercel.app
- 환경변수: `ANTHROPIC_API_KEY` (Production·Development, 기술판과 동일 키)

## 할루시네이션 방지 (기술판과 동일 5중 방어)

1. 가이드북 본문만 근거로 답변 (외부 정보·웹검색·추론 금지)
2. preset 정확 매칭 → 검증된 답변 즉시 반환(모델 미호출)
3. 메인 응답(Haiku 4.5, temperature 0)
4. 검증관(자체 점검) — 가이드북 근거·왜곡·출처 점검 후 필요 시 교체
5. 최종 안전망 — 출처(📖)·담당자 연락처 누락 시 fallback

## 정책 분야 연락처 (수행기관 MYSC)

- 전화: 02-499-5111
- 이메일: idea2policy@gmail.com

## 기술판과의 차이

- 연락처: MYSC(02-499-5111 / idea2policy@gmail.com) — 기술판(알앤비디파트너스)과 다름
- 워크숍 억제 로직 제외: 정책 원본 FAQ는 "참여 선택사항·불참 시 MYSC 별도 상담"을 직접 포함하므로, 원본에 충실하게 그대로 안내(기술판은 회의 결정으로 해당 표현 억제)
- 1단계 명칭: 정책은 "모두의 아이디어 TOP 100 Summit"(기술은 "워크숍")
