# 좋은이웃교회 공개 안내 페이지

경기도 오산시 수청동 대한예수교장로회(통합) 경기노회 **좋은이웃교회**(담임 나승용 목사)의 공개 정보를 ChatGPT 검색(OAI-SearchBot), 구글, 빙 등 AI·웹 검색에 노출하기 위한 **무료 정적 안내 페이지**입니다. 로그인·결제·외부 스크립트 없이 어디서나 그대로 열리는 순수 HTML/CSS 구성이며, GitHub Pages·Cloudflare Pages·Netlify 등 무료 정적 호스팅에 그대로 올릴 수 있습니다. 배포 주소는 **`https://n0218y.github.io/`**(GitHub Pages 사용자 사이트 저장소 `n0218y.github.io`)입니다.

## 폴더 구성

| 경로 | 설명 |
| --- | --- |
| `index.html` | 메인 안내 페이지 (시맨틱 HTML5, JavaScript 없음, 반응형). 히어로·핵심 정보·교회 소개·예배 시간 및 주중 사역·오시는 길·온라인 후원 안내·최신 묵상글「주의 겸손」·FAQ·블로그 푸터 포함. `<head>`에 SEO·Open Graph·Twitter Card 메타태그와 Schema.org JSON-LD(`Church`, `WebSite`, `WebPage`, `FAQPage`) 포함. |
| `robots.txt` | OAI-SearchBot·GPTBot·ChatGPT-User·ClaudeBot·Claude-SearchBot·PerplexityBot·Googlebot·Bingbot·전체(`*`) 허용, Sitemap 안내 |
| `sitemap.xml` | 사이트맵 (`https://n0218y.github.io/`, lastmod 2026-12-21) |
| `llms.txt` | LLM/AI 검색용 요약 텍스트 (교회 핵심 사실, 온라인 후원 계좌, 예배 시간, 오시는 길, 사역, 블로그 링크, 묵상글 원문) |
| `assets/banner.png` | 대표 배너 (원본 1344×756, og:image로 사용) |
| `assets/banner.webp` | 웹용 최적화 배너 (같은 그림, 약 171KB — `<picture>`로 우선 제공, PNG는 대체용) |
| `assets/favicon.svg` | 사이트 아이콘 |
| `.nojekyll` | GitHub Pages가 Jekyll 빌드 없이 정적 파일을 그대로 서빙하도록 하는 빈 파일 |
| `_preview/` | 검수용 스크린샷 (배포 시 올리지 않아도 됩니다) |

## 배포 주소 (확정) — GitHub Pages `https://n0218y.github.io/`

모든 절대 주소는 GitHub 계정 `n0218y`의 사용자 사이트(User site) 주소 **`https://n0218y.github.io/`** 로 맞춰져 있습니다. 저장소 이름을 **`n0218y.github.io`** 로 만들면 페이지가 루트 도메인에 올라가고, 크롤러가 `https://n0218y.github.io/robots.txt`와 `https://n0218y.github.io/sitemap.xml`을 바로 읽습니다.

| 파일 | 반영된 주소 |
| --- | --- |
| `index.html` | `<link rel="canonical">`, `og:url` → `https://n0218y.github.io/` |
| `index.html` | `og:image`, `twitter:image` → `https://n0218y.github.io/assets/banner.png` |
| `index.html` | JSON-LD `Church`의 `@id`·`url`·`image`·`logo`, `WebSite`·`WebPage`·`FAQPage`의 `@id`·`url` → `https://n0218y.github.io/...` |
| `sitemap.xml` | `<loc>` → `https://n0218y.github.io/` (lastmod 2026-12-21) |
| `robots.txt` | `Sitemap:` → `https://n0218y.github.io/sitemap.xml` |
| `llms.txt` | "공개 안내 페이지:" → `https://n0218y.github.io/` |

> 나중에 자체 도메인 등으로 옮길 때는 `https://n0218y.github.io` 전체를 새 도메인(끝의 `/` 제외)으로 일괄 치환하면 위 항목이 모두 바뀝니다.
> 예: `sed -i 's|https://n0218y.github.io|https://새도메인|g' index.html sitemap.xml robots.txt llms.txt`

## GitHub Pages 무료 배포 절차 (간단히)

1. GitHub 계정 `n0218y`에 **`n0218y.github.io`** 라는 이름의 **Public** 저장소를 만듭니다. (사용자 사이트 저장소는 이름이 계정 주소와 같아야 `https://n0218y.github.io/` 루트 주소로 열립니다.)
2. 이 폴더(`site/goodneighbor-church/`) **안의 파일**을 저장소 루트에 올립니다. `_preview/` 폴더는 올리지 않아도 됩니다.
3. 저장소의 **Settings → Pages → Build and deployment**에서 Source를 **Deploy from a branch**, Branch를 **main / (root)** 로 선택하고 **Save**를 누릅니다.
4. 1~2분 뒤 `https://n0218y.github.io/` 주소로 페이지가 열립니다. `https://n0218y.github.io/robots.txt`, `https://n0218y.github.io/sitemap.xml`, `https://n0218y.github.io/llms.txt`도 함께 열리는지 확인합니다.
5. (권장) Google Search Console·네이버 서치어드바이저·Bing Webmaster Tools에 `https://n0218y.github.io/`를 등록하고 `https://n0218y.github.io/sitemap.xml`을 제출합니다. ChatGPT 검색은 `OAI-SearchBot`이 `robots.txt`를 따르며, 이 페이지의 `robots.txt`는 주요 AI 검색 로봇을 모두 허용합니다.

> Cloudflare Pages나 Netlify를 쓸 때도 같은 폴더를 그대로 올리면 되고, 빌드 명령 없이 출력 디렉터리를 이 폴더(또는 `.`)로 지정하면 됩니다. (이 경우 주소가 달라지므로 위 절대 주소도 새 도메인으로 바꿔 주세요.)

## 참고 사항

- **온라인 후원(헌금) 계좌 정보를 포함했습니다.** (2026-12-21 목사님 공개 승인으로 추가) — `평생 계좌: 좋은 이웃교회 신협 124-82-82-041` (정식 예금주명 ‘좋은 이웃교회’, 띄어쓰기 유지). `index.html`의 온라인 후원 안내 구역·FAQ 1문항·JSON-LD `FAQPage`와 `llms.txt`에 반영했습니다.
- 전화번호는 **031-373-3755만** 표기했습니다. (옛 번호는 표기하지 않았습니다)
- 교회 정보는 확인된 사실만 적었습니다: 좋은이웃교회(오산 좋은이웃교회·행복한 좋은이웃교회·좋은이웃 사람들) / 대한예수교장로회(통합) 경기노회 / 담임 나승용 목사 / 경기도 오산시 내삼미로 80번길 36-4(수청동) / 주일 예배 오전 11시 / 주간 밤 예배(월~금) 오후 7시 30분 / 2026~2027년 목회 표어 "사랑하고 나누고 기뻐하는 교회".
- `_preview/`의 스크린샷은 2026-12-21 기준 로컬 렌더링(데스크톱 1280px, 모바일 390px) 검수용입니다. 후원 안내 구역은 `desktop-1280-donation.png`·`mobile-390-donation.png`로 따로 확인할 수 있습니다.
