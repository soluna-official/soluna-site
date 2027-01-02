# Claude Code 가이드 — soluna-site

솔루나 사업자 소개 정적 사이트. 빌드 과정 없는 순수 HTML + CSS.

## 응답 언어
- **한글 응답** 기본. 코드/기술 내용도 한글 설명과 함께.

## ⚠️ 이 저장소는 공개(Public)다 — 민감정보 금지

GitHub `soluna-official/soluna-site`는 **공개 저장소**다.
소스뿐 아니라 **커밋 메시지와 전체 히스토리가 영구히 공개**된다.
한 번 push되면 나중에 지워도 포크·캐시·아카이브에 남는다고 가정할 것.

### 넣어도 되는 것
**사이트에 실제로 표시될 내용만.** 그 외에는 기본적으로 넣지 않는다.

사업자 정보(상호·대표자·사업자등록번호·사업장 주소·업태/종목·`hello@soluna.so`)는
예외가 아니라 **목적**이다. 전자상거래법상 표기 의무이자 D&B·스토어 심사의 확인 근거라
공개되어야 정상이다.

### 넣지 말 것
- 자격증명 일체 — API 키, 토큰, 비밀번호, 인증서, `.env`
- **서버·인프라 정보** — 설정 파일 경로, 설정 내용 인용, 서버 IP, 인스턴스 ID, 배포 절차 상세
- **내부 운영 메모** — 검토 근거, 의사결정 기록, 장애 이력, 비용, 고객·리드 정보
- 미공개 사업 정보 — 매출, 계약, 출시 일정
- 개인 연락처 — 개인 휴대폰·자택 주소 등 (업무용 `hello@soluna.so`는 허용)

이런 내용은 **비공개 저장소인 `oneulclass`의 `docs/`로** 보낸다.
여기에는 결론만 남기고 "상세는 운영 문서 참조"로 넘긴다.

> 실제 사례(2026-08-08): README 배포 섹션에 oneulclass의 nginx 설정 파일 경로와
> 설정 내용을 인용했다가 push 직전에 발견해 제거했다. 자격증명은 아니었지만
> 내부 구조를 공개 저장소에 적을 이유가 없었다. **커밋 메시지에도 같은 내용이 있어
> amend까지 필요했다** — 본문만 고치면 히스토리에 남는다는 점을 기억할 것.

### push 전 점검

```bash
# 자격증명 패턴
grep -rniE "api[_-]?key|secret|token|password|private[_-]?key|\.env" . --exclude-dir=.git
# 인프라·내부 정보
grep -rniE "nginx|certbot|letsencrypt|ec2|docker|[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}" . --exclude-dir=.git
# 커밋 메시지까지 확인 (본문만 고치면 히스토리에 남는다)
git log --format=%B | grep -niE "nginx|certbot|ec2|secret|key"
```

아직 push 전이면 `git commit --amend`로 히스토리까지 정리할 수 있다.
이미 push했다면 지워도 남는다고 보고, 노출된 자격증명은 **회전(rotate)**시킨다.

### 🔴 `googlefbee37bbbe2bc289.html`을 삭제하지 말 것

Google Search Console 소유권 확인 파일이다. **Play Console 조직 계정의 웹사이트 인증이
여기에 걸려 있다** — 지우면 소유권 확인이 풀리고 개발자 계정 인증이 깨질 수 있다.

내용은 한 줄(`google-site-verification: <파일명>`)이고 사이트 어디에도 링크되지 않는다.
쓸모없어 보여도 남겨둘 것. (2026-08-28 확인 완료 — Cloudflare Pages가 `.html`을 308로
넘기는데도 구글이 리다이렉트를 따라가 통과했다.)

## 구조

```
soluna-site/
├── index.html     랜딩
├── privacy.html   개인정보처리방침  → /privacy
├── damapharm-privacy.html   담아팜(크롬 확장) 개인정보처리방침 → /damapharm-privacy (웹스토어 등록에 쓰는 URL)
├── support.html   앱 지원           → /support
├── styles.css     공통 스타일
└── favicon.svg    솔루나 마크
```

- 빌드가 없어 **공통 컴포넌트가 없다.** 사업자 정보는 5개 파일 푸터에 중복 기재되어 있으니
  값을 바꿀 때는 **다섯 파일 모두** 고칠 것.
- `damapharm-privacy.html`은 확장의 실제 동작(서버 없음·PC 저장·로그인 정보 AES-GCM)과 일치해야 한다.
  확장에 서버·분석 도구를 붙이면 이 문서를 **먼저** 고친다. 상세 근거는 비공개 저장소 damapharm의 `docs/`.

### 🔴 `styles.css`를 고치면 반드시 버전을 올린다

Cloudflare가 CSS에 `cache-control: public, max-age=14400`을 붙인다. 즉 **브라우저가 4시간 동안
옛 CSS를 붙들고 있다.** 파일만 고쳐서 배포하면 방문자는 **새 HTML + 옛 CSS**를 보게 되고,
레이아웃이 깨진 화면이 뜬다(2026-08-09에 실제로 발생 — 네비바가 사라지고 버튼이 맨 링크로 보였다).

`styles.css`를 한 글자라도 고쳤으면 **모든 HTML 파일의 링크 버전을 함께 올릴 것**:

```bash
# 현재 버전 확인 후 +1
grep -h 'styles.css' *.html
sed -i '' 's|/styles\.css?v=[0-9]*|/styles.css?v=3|' *.html   # 3은 새 버전 번호
```

URL이 달라지면 브라우저가 캐시를 무시하고 새로 받는다. 강력 새로고침을 안내할 필요가 없어진다.
- 배포는 Cloudflare Pages(빌드 커맨드 없음). 자세한 절차는 `README.md`.
- `/privacy`·`/support` 확장자 생략은 Cloudflare Pages 기본 동작이라
  로컬 `python3 -m http.server`에서는 404가 정상이다.

## 앱 개인정보

오늘수업 앱(2026-10 출시)은 oneulclass.com의 방침을 따른다. 두 스토어에 등록된 방침 주소도 그쪽이다.
앱의 수집 항목이나 SDK가 바뀌면 이 저장소가 아니라 오늘수업 방침과 스토어 신고 내용을 고친다.

## 디자인 (2027-01-02 개편)

흰 바탕에 잉크 글자, 큰 제목, 제품마다 넓은 칸 하나와 그 제품 화면.
- Pretendard 하나, **굵기 상한 600**. 등폭 글자는 `code`에만
- 로고는 `brand/`(2027-01-02 확정, 밤보라 `#24163F` + 산호 `#FF7A50`). 모양과 색을 바꾸지 말 것. 32px 이하는 `soluna-icon-small.svg`
- 색은 로고 두 색과 제품 색 하나씩(오늘수업 파랑, 담아팜 딥틸)
- 제품 화면은 HTML로 그린 예시 데이터. 담아팜 그림에는 도매상 상호를 쓰지 않음(A약품~)
- 기억에 남는 요소는 첫 화면의 마크 하나뿐. 애니메이션 없음
