# NEWSROOM ver.0.0.30

## 1. 이번 버전 (변경)
- 페이지 맨 아래 "HOW WE READ NEWS"(6장 구조 안내, 기능 없음) 구역을 **"BROWSE BY CATEGORY" 카테고리 바로가기**로 교체
  - 타일 4개: FASHION / LIFESTYLE / SPORTS / ALL
  - 타일을 누르면 해당 분야로 필터가 적용되고 LATEST 목록으로 부드럽게 스크롤
  - 마우스를 올리면 타일이 흰색으로 반전, 모바일(700px 이하)은 1열
- LATEST의 분야 버튼(ALL/FASHION/LIFESTYLE/SPORTS)에 **현재 선택 표시(.on)** 추가
- 새 함수: `goTopic(t)`(분야 선택 + 스크롤), `markTopic()`(선택 표시)
- 사이트 제목 버전 표시 0.0.30

## 2. 데이터 구조 / API / DB
- 변경 없음 (기존 `articles` 카테고리 조회와 `setTopic`/`loadLiveNews` 그대로 사용)

## 3. UI
- 맨 아래 푸터 오른쪽의 "AUTO NEWS SYSTEM · PREVIEW" 문구는 그대로 둠 (삭제 여부 미정)

## 4. 현재 한계
- 타일에 기사 개수는 표시하지 않음 (필요하면 DB 조회 추가)
- Supabase 무료 플랜은 오래 쓰지 않으면 멈출 수 있음 → 시연 전 REFRESH 1회
- 자동 수집(GitHub Actions)은 아직 꺼진 상태

## 5. 다음 계획
- 오늘의 한 줄 요약 구역, 기사 개수 표시, 자동 수집 켜기, 푸터 문구 정리
