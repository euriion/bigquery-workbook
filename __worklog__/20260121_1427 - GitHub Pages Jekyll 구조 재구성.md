# GitHub Pages Jekyll 구조 재구성

## 작업 내용

### 1. Jekyll 기반 GitHub Pages 구조 구축
- `docs/` 디렉토리에 Jekyll 사이트 구성
- `jekyll-chapterbook` 테마 로컬 커스터마이징
- 기존 마크다운 문서를 chapters 구조로 재구성

### 2. 테마 커스터마이징
- `_layouts/`, `_includes/`, `assets/` 로컬 복사
- Google 스타일 적용 (Google 로고 4색 포인트)
- 폰트 설정: Google Sans (영문), Noto Sans KR (한글), Cascadia Code (코드)

### 3. 스타일 변경사항
- Google 브랜드 색상 적용 (#4285F4, #EA4335, #FBBC05, #34A853)
- 헤더, 링크, 코드블록, 테이블 등에 Google 스타일 적용
- 사이드바 및 푸터에 Google 색상 포인트 점 추가
- 스크롤바, 선택 영역 하이라이트 등 세부 스타일 적용

### 4. 네비게이션 수정
- Home, 목차 링크 baseurl 문제 해결
- 목차 페이지에 동적 챕터 목록 생성

## 변경된 파일
- `docs/_config.yml`: Jekyll 설정
- `docs/_includes/head-extra.html`: 웹폰트 설정
- `docs/assets/gitbook/custom.css`: Google 스타일 CSS
- `docs/_includes/build-chapter-nav.html`: 사이드바 네비게이션
- `docs/_includes/footer-extra.html`: 푸터 Google 색상 점
- `docs/_chapters/`: 챕터 마크다운 파일들
- `docs/_pages/index.md`: 홈페이지

## 로컬 개발
```bash
cd docs
bundle install
bundle exec jekyll serve --host 0.0.0.0
# http://localhost:4000/bigquery-workbook/
```

## 추가 커밋

### fix(style): 본문 폰트 크기 조정 (54ebcf3)
- 기본 폰트 크기 18px에서 16px로 변경
- fontsettings 크기 단계 조정

### revert(style): 본문 폰트 크기 원복 (bcef65c)
- 기본 폰트 크기 16px에서 18px로 원복
- fontsettings 크기 단계 원복
