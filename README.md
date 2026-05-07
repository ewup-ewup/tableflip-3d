# 밥상뒤엎기 3D 🍽️💢

> 분노 게이지를 채워 책상을 뒤엎는 카툰풍 3D 캐주얼 게임

## ▶️ 플레이

[![Play](https://img.shields.io/badge/Play-Now-ff6b00?style=for-the-badge)](https://ewup-ewup.github.io/tableflip-3d/)

## 🎮 게임 방법

1. **상황 선택** — 저녁식사 🍽️ · 결혼식 💍 · 사무실 회의 🏢 · 라멘 가게 🍜
2. **분노 게이지 충전** — 화면을 탭(👆)하여 +5%, 가만히 두면 1%/초씩 감소
3. **위로 스와이프(⬆️)** — 책상이 날아간다!
4. **콤보** — 물건이 연속으로 떨어지면 ×최대 5.0배 점수
5. **NPC 손해배상** — anger 80%↑로 강하게 뒤엎으면 NPC가 맞아 손해배상 차감

## ✨ 기능

- 4개 상황별 차별화된 배경 (펜던트 등 / 샹들리에 / 화이트보드 / 노렌)
- 🔥 콤보 시스템 + 베스트 스코어 (localStorage 영구 저장)
- 🎖️ 도전과제 10종
- 💥 폭발 가능 아이템 (모니터·노트북·케이크·꽃병·주전자·병·와인잔)
- 3인칭 OTS 시점 + 분노 표정 player
- 1930년대 카툰풍 셀 셰이딩 + 검정 외곽선
- NPC 자극 말풍선 + idle 애니메이션 + 이동 NPC

## 🛠️ 기술 스택

- **Three.js** (r149) — 3D 렌더링
- **Cannon.js** (0.6.2) — 물리 엔진
- **MeshToonMaterial** + BackSide-invert outline — 카툰 렌더링
- 단일 HTML 파일 — 별도 빌드 불필요

## 📁 구조

```
TableFlip3D/
└── index.html      ← 모든 코드 (HTML + CSS + JS, ~3500줄)
```

CDN으로 Three.js / Cannon.js 로드. 정적 호스팅 어디든 배포 가능.

## 🌐 호환성

데스크톱 브라우저 (Chrome / Safari / Firefox / Edge) + 모바일. WebGL 필요.
