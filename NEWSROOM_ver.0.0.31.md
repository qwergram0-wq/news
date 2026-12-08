# NEWSROOM ver.0.0.31

## 1. 이번 버전 (변경)
- 분야 이름 **FASHION → BEAUTY(뷰티)** 로 전체 변경
  - 화면: LATEST 분야 버튼, 맨 아래 카테고리 바로가기 타일("01 / BEAUTY · 뷰티"), 편집 창 옵션, 기본 샘플 기사
  - 코드: `setTopic('beauty')`, DB 조회 `category=in.(BEAUTY,LIFESTYLE,SPORTS)`, 분류 정규식(뷰티|화장품|스킨케어|메이크업|헤어|피부|미용), GDELT 검색어(뷰티 OR 화장품 OR 스킨케어 OR 메이크업 OR 헤어)
- 사이트 제목 버전 표시 0.0.31

## 2. DB 변경 (Supabase에 이미 적용됨)
- `articles_category_check` 제약을 교체: 허용 값 `BEAUTY, LIFESTYLE, SPORTS, TREND, CULTURE, DESIGN, TECH` (FASHION 제거)
- 기존 `FASHION` 기사 8건을 `BEAUTY`로 변경 (카드뉴스 `card_news`는 기사 id로 연결돼 있어 그대로 유지)
- 변경 SQL은 이 버전의 `.sql` 맨 위에 기록

## 3. 수집 함수 (Edge Function `collect-news` v10)
- 자동 분류 키워드를 FASHION → BEAUTY로 교체: 뷰티, 화장품, 코스메틱, 스킨케어, 메이크업, 화장, 피부, 미용, 헤어, 네일, 향수, 립스틱, 선크림, 세럼, 기초화장, 올리브영, 아모레, beauty
- 패션/의류/컬렉션/명품 같은 패션 전용 키워드는 뺌 (뷰티 기사로 잘못 분류되지 않도록)
- 피드와 나머지 동작은 v9와 동일

## 4. 현재 한계
- 현재 뷰티 기사는 기존 FASHION이던 8건뿐. 뷰티 전용 RSS 피드가 있으면 `FEEDS`에 추가하면 늘어남
- 이전 버전 HTML(0.0.30 이하)은 `category=eq.FASHION`으로 조회하므로 뷰티 기사가 보이지 않음 → 최신 버전 사용
- Supabase 무료 플랜은 오래 쓰지 않으면 멈출 수 있음, 자동 수집(GitHub Actions)은 꺼진 상태

## 5. 다음 계획
- 뷰티 기사 수집원 추가, 오늘의 한 줄 요약, 푸터 "PREVIEW" 문구 정리
