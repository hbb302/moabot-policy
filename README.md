# 모아봇 (정책 분야) — 준비 중 페이지

> **현재 상태: 콘텐츠 준비 전 임시(Coming Soon) 페이지입니다.**
> 정책 분야 매뉴얼 미수령 상태에서, 다른 팀 배포용 링크를 먼저 확보하기 위해 만든 플레이스홀더입니다.
> 백엔드(서버리스 API)는 아직 붙이지 않은 **정적 페이지**입니다 — API 키·비용·할루시네이션 위험 없음.

## 구성

```
moabot-policy/
├── index.html        ← '준비 중' 안내 챗봇 페이지 (입력창 비활성, 기술판 moabot과 동일 디자인)
├── logo-white.png    ← 흰색 녹아웃 로고
├── vercel.json       ← 보안 헤더 + cleanUrls (functions 없음 — 정적)
├── .gitignore
└── README.md
```

## 배포 정보

- GitHub: `hbb302/moabot-policy`
- Vercel: https://moabot-policy.vercel.app
- 가이드북(정책) 연동 버튼: https://moduidea-policy-guidebook.vercel.app

## 기술판과의 관계

| 분야 | 챗봇 | 가이드북 |
|---|---|---|
| 기술 | https://moabot.vercel.app (콘텐츠 완성) | https://moduidea-guidebook.vercel.app (콘텐츠 완성) |
| 정책 | **본 페이지 (준비 중)** | https://moduidea-policy-guidebook.vercel.app (준비 중) |

## 실제 챗봇으로 만드는 방법 (추후)

정책 분야 매뉴얼 수령 후, 기술판 `moabot/`을 템플릿으로:

1. `api/chat.js` 추가 (기술판 복사 후 시스템 프롬프트의 "기술 분야" → "정책 분야"로 교체).
2. `api/guidebook.md` 추가 (정책 분야 가이드북 마크다운).
3. `api/preset_answers.json` + 루트 `preset_answers.json` 추가 (정책 분야 고정 질문/답변).
4. `package.json` 추가 (`@anthropic-ai/sdk` 의존성).
5. `vercel.json`에 `functions` 블록 추가 (`api/chat.js` maxDuration).
6. `index.html`을 기술판 챗봇 UI로 교체 (입력창 활성화 + 추천 질문 + fetch 로직).
7. Vercel 프로젝트 환경변수 `ANTHROPIC_API_KEY` 등록 (Production·Development).
8. `git push` → 자동 재배포. **URL은 그대로 유지.**

## 문의

프로그램 담당: 02-6338-1726 · rnbdpartners@gmail.com
