# 화사로이 읽고 쓰다 — 이어받기 메모

- 공개 주소: https://books.hwasaroi.com (GitHub Pages, 저장소 Sleepyrabbit714/reading-log 공개)
- 도메인: hwasaroi.com DNS(스퀘어스페이스, 워크스페이스 계정)에 `books` CNAME → sleepyrabbit714.github.io
- 배포: main에 올리면 GitHub Actions(.github/workflows/hugo.yml)가 Hugo로 만들어 자동 배포. 1~2분.
- 사장님이 GitHub 웹에서 직접 글을 고치기도 함 → 작업 전에 `git pull` 먼저.

## 글 원칙
- 글 = 사장님이 직접 쓴 소감 그대로. AI가 지어내거나 다듬지 않음. 오타 수정도 사장님 승인 받고.
- 책 본문 길게 옮기지 않기(저작권). 진짜 책 표지 이미지 복제 금지.
- 고객·실제 사람 이야기는 이 블로그에 올리지 않음 (볼트 `사람들/` 폴더 = 비공개 전용).

## 글 하나 추가하기
`content/books/<영어-이름>.md`, 머리칸:
```yaml
title: "글 제목"
book: "책 제목"        # 한 권
author: "저자"
color: "#2f5d50"      # 표지 색
date: 2026-12-09
tags: ["소설", "작가이름"]
summary: "한 줄 요약 (사장님 문장에서 고름)"
```
여러 권을 나란히 보여 주려면 book/author/color 대신:
```yaml
books:
  - {title: "베어타운", author: "프레드릭 배크만", color: "#34506e"}
  - {title: "우리와 당신들", author: "프레드릭 배크만", color: "#2b5a6b"}
```
목록에서는 첫 권 + "외 N권", 글 화면에서는 제목 위에 나란히.

## 디자인 (2026-12-11 사장님이 시안 C 선택)
- 흰 바탕, 굵은 프리텐다드 제목, 본문 본명조(Noto Serif KR 500), 번호 목록, 초록 포인트 #1f6f5c.
- 블로그 이름은 한 줄 작게(크면 놀란다고 하심). 크림색+벽돌색 "Claude 같은" 조합 쓰지 않기.
- 공유 그림 원본: `tools/og-default.html` → 크롬 헤드리스로 `static/images/og-default.png`.

## 남은 일
- 표지 그림(나노바나나): 책 분위기 그림, 세 권 같은 화풍. 제미나이 앱(무료, 사장님 생성) 또는 Vercel AI 게이트웨이(키는 사장님이 대시보드에서 만들어 `.env.local`에). 다음할일 장부에 있음.
