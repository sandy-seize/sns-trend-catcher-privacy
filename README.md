# Catcher Tools — 소개 랜딩 + 개인정보처리방침

두 개의 크롬 확장(**SNS Trend Catcher**, **Catch Cat**)을 소개하는 랜딩 페이지와,
각 확장의 **개인정보처리방침**을 함께 호스팅하는 정적 사이트.

확장프로그램 코드 본체는 각각 별도 비공개 repo(`sns-trend-catcher`, `seed-scout`)에 있다.

## 구조

```
index.html                        랜딩 (히어로 · 원칙 · 제품 2종 · 비교 · 방침 링크)
privacy/sns-trend-catcher.html    SNS Trend Catcher 개인정보처리방침 (KO + EN)
privacy/catch-cat.html            Catch Cat 개인정보처리방침 (KO + EN)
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
| Catch Cat 방침 | `/privacy/catch-cat.html` |

두 곳에서 서빙된다. **canonical 은 Vercel** 이고, GitHub Pages 는 미러다
(같은 HTML 이 `<link rel="canonical">` 로 Vercel 을 가리키므로 중복 색인이 정리된다).

- Vercel: `https://catcher-tools.vercel.app`
- GitHub Pages: `https://sandy-seize.github.io/sns-trend-catcher-privacy/`

> ⚠️ GitHub Pages 는 계정 이전 시 옛 주소로 리다이렉트하지 않는다.
> 이 repo 는 `sandy-pp` → `sandy-seize` 로 이전됐으므로 `sandy-pp.github.io/...` 는 404 다.

## 웹스토어 CTA

랜딩의 제품 CTA 는 `index.html` 안에 placeholder 로 들어 있다.

```html
href="https://chromewebstore.google.com/detail/__SNS_TREND_CATCHER_ID__"
href="https://chromewebstore.google.com/detail/__CATCH_CAT_ID__"
```

두 확장 모두 **아직 웹스토어에 게시 전이라 Extension ID 가 없다.** ID 가 안 박힌 CTA 는
스크립트가 자동으로 `웹스토어 등록 준비 중` 비활성 상태로 잠근다.
게시 후 `__..._ID__` 자리만 실제 ID 로 바꾸면 그대로 활성화된다.

## 배포

```bash
# Vercel (canonical)
vercel deploy --prod --yes

# GitHub Pages (미러) — main 에 push 하면 자동 반영
git push origin main
```

## 문서 갱신 시 주의

방침 본문의 원본은 각 확장 repo 의 `extension/privacy.html` 이다.
확장의 수집 범위(플랫폼·권한)가 바뀌면 **원본과 이 사이트 양쪽을 같이 고쳐야 한다.**
어긋난 채로 웹스토어에 제출하면 심사에서 걸린다.
