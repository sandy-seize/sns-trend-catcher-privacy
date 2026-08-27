# Catcher Tools — 소개 랜딩 + 개인정보처리방침

두 개의 크롬 확장(**SNS Trend Catcher**, **SNS Catch Cat**)을 소개하는 랜딩 페이지와,
각 확장의 **개인정보처리방침**을 함께 호스팅하는 정적 사이트.

확장프로그램 코드 본체는 각각 별도 비공개 repo(`sns-trend-catcher`, `seed-scout`)에 있다.

## 구조

```
index.html                        랜딩 (히어로 · 원칙 · 제품 2종 · 비교 · 방침 링크)
privacy/sns-trend-catcher.html    SNS Trend Catcher 개인정보처리방침 (KO + EN)
privacy/catch-cat.html            SNS Catch Cat 개인정보처리방침 (KO + EN)
assets/style.css                  공용 디자인 시스템
assets/cat.png                    브랜드 마스코트 (헤더 · 파비콘)
assets/og*.png                    OG 이미지 1200×630 (공용 / 제품별)
robots.txt · sitemap.xml          크롤러용
vercel.json                       Vercel 정적 배포 설정
```

## URL

| 용도 | 경로 |
|---|---|
| 랜딩 | `/` |
| SNS Trend Catcher 방침 | `/privacy/sns-trend-catcher.html` |
| SNS Catch Cat 방침 | `/privacy/catch-cat.html` |

두 곳에서 서빙된다. **canonical 은 Vercel** 이고, GitHub Pages 는 미러다
(같은 HTML 이 `<link rel="canonical">` 로 Vercel 을 가리키므로 중복 색인이 정리된다).

- **`https://catcher-tools.vercel.app`** (Vercel 프로젝트 `catcher-tools`, 팀 `sandys-projects-5cc89e5f`)

GitHub Pages 미러는 없다. `sns-trend-catcher-privacy`·`catch-cat-privacy` repo 는 2026-08-25 삭제됐다.

> ⚠️ 배포가 `UNKNOWN` 으로 멈추면 **git 커밋 작성자**를 본다. 이 폴더가 git repo 라
> Vercel CLI 가 커밋 메타데이터를 함께 보내는데, author 가 Vercel 팀 멤버가 아니면
> `BLOCKED`(TEAM_ACCESS_REQUIRED) 로 죽는다. author 는 `artaroam3@gmail.com` 이어야 한다.

## 웹스토어 CTA

랜딩의 제품 CTA 는 `index.html` 안에 링크로 들어 있다.

| 제품 | 상태 |
|---|---|
| SNS Trend Catcher | **게시 완료(스토어 버전 v0.6.2, 2026-07-10 갱신 — 2026-08-27 스토어 실물 확인).** `chromewebstore.google.com/detail/sns-trend-catcher/glfiaihellkfenodoimhhmdhiblpkjhj` 로 연결됨. 0.6.11 은 승인된 적 없고, 0.7.0 은 설명 키워드 스팸으로 두 번 거부됐다(사유·대응은 확장 리포의 STORE_LISTING §0). 대기 중인 건 v0.8.1 이므로 랜딩 문구는 **게시본 v0.6.2 기준 + 대기본은 0.8.1 로** 적는다 |
| SNS Catch Cat | **게시 완료(공개, 2026-08-26).** `https://chromewebstore.google.com/detail/catch-cat/ofpdkdpahkmkcldaboofcfjkgikfaddd` 로 연결됨 |

ID 가 안 박힌 CTA 는 스크립트가 자동으로 `웹스토어 등록 준비 중` 비활성 상태로 잠근다.
게시 후 `href` 의 `__..._ID__` 자리를 실제 스토어 URL 로 바꾸면 그대로 활성화된다.

## 배포

```bash
vercel deploy --prod --yes

```

## 반응형 — 밟은 함정

2026-08-26 에 모바일에서 본문이 오른쪽으로 잘려 나갔다. 원인은 하나가 아니라 셋이 겹쳤다.

1. **`1fr` 은 콘텐츠 최소폭 아래로 안 줄어든다.** `1fr` = `minmax(auto, 1fr)` 이라
   `min-width: 460px` 이 걸린 표가 트랙 → 그리드 → body 로 폭을 그대로 밀어올렸다.
   그리드는 전부 **`minmax(0, 1fr)`** 로 쓴다.
2. **스크롤 래퍼도 그리드/플렉스 자식이면 안 줄어든다.** `overflow-x: auto` 를 걸어도
   부모가 `min-width: auto` 면 래퍼째 넓어져 스크롤이 안 생긴다.
   `.table-scroll` · `.doc-table-scroll` 에 **`min-width: 0`** 이 필수다.
3. **`body { overflow-x: clip }` 이 증상을 숨긴다.** 넘친 내용이 잘려서 손이 닿지 않는데
   `documentElement.scrollWidth` 는 뷰포트와 같게 나온다. **넘침 진단은 요소별
   `getBoundingClientRect().right` 로 해야 한다.**

**확대 제스처를 막지 않는다.** `maximum-scale=1` · `user-scalable=no` · `touch-action: manipulation`
· `gesturestart` preventDefault 를 걸어두면, 레이아웃이 넘쳤을 때 사용자가 축소해서
확인할 방법까지 사라진다. iOS 가 `user-scalable=no` 를 무시하는 건 접근성상 의도된 동작이다.

비교표(3열)는 **720px 이하에서 항목별 카드로 쌓는다.** 가로 스크롤로 두면 두 번째 제품 열이
화면 밖에 숨어 비교 자체가 안 된다. `td` 의 `data-p` 속성이 쌓였을 때 제품명 라벨이 된다.

## 문서 갱신 시 주의

방침 본문의 원본은 각 확장 repo 의 `extension/privacy.html` 이다.
확장의 수집 범위(플랫폼·권한)가 바뀌면 **원본과 이 사이트 양쪽을 같이 고쳐야 한다.**
어긋난 채로 웹스토어에 제출하면 심사에서 걸린다.
