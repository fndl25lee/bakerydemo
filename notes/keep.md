# 지킬 기능 체크리스트

기준: 2022-04-11 원본(태그 legacy-start, `.venv`)을 8040 포트에서 직접 보고 확인한 결과만 적는다.
한 줄은 「유저가 하는 일 → 보이는 결과」이고, 줄 끝에 관찰한 값을 단다.

1. 메뉴: 위 메뉴를 위에서부터 보면 Breads → Locations → Blog → Gallery → Contact Us → About 순서이고 드롭다운은 없다. 항목을 누르면 그 화면으로 가고, 로고를 누르면 홈으로 돌아온다. 390px 폭에서 ☰를 누르면 메뉴가 펼쳐지고 다시 누르면 접힌다. 펼친 상태에서 Breads로 이동된다.
2. 블로그 순서: /blog/에서 글 목록은 The Great Icelandic Baking Show → Desserts with Benefits → Bread and Circuses → The Joy of (Baking) Soda → The Greatest Thing Since Sliced Bread → Tracking Wild Yeast 순서로 보인다.
3. 블로그 태그: /blog/의 태그 단추는 baking, dessert, fermentation, fire, grain, sandwich, soda, yeast이다. yeast를 누르면 「Viewing all blog posts by yeast」가 뜨고 Tracking Wild Yeast → Bread and Circuses → The Joy of (Baking) Soda 세 글만 남는다.
4. 빵: 원산지와 종류가 그대로여야 한다. /breads/에서 Bolani는 Afghanistan / Flatbread, Black bread는 Scandinavia / Rye bread, Bhakri는 India Pakistan / Unleavened Flatbread로 보인다. Bolani 상세에도 같은 원산지와 종류가 보인다. 목록은 11개가 1쪽에 모두 나오고 이전 · 다음은 비활성이다.
5. 매장: Hof 상세에서 월요일은 「8 a.m. - 6 p.m.」, 토 · 일은 「Closed」로 보인다. 영업 상태 문구는 17:00 KST에 「This location is currently open」이었다(시각에 따라 바뀌는 값. 영업 종료 문구는 관찰하지 못했다).
6. 검색: /search/?q=bread는 Bread Bagel, Bread Black bread, 그리고 「Blog post:」 표시가 붙은 Bread and Circuses · The Great Icelandic Baking Show · The Joy of (Baking) Soda · The Greatest Thing Since Sliced Bread를 보여 준다. 매장은 /search/?q=Hof에서 「Location: Hof」로 나온다.
7. 문의: /contact-us/에서 Subject · Your Name · Your Email · Body는 필수이고 Purpose는 필수 드롭다운이며 Comment가 기본으로 선택되고 선택지는 Comment, Question, Feedback이다. 필수 칸을 비우고 보내면 브라우저가 막아 폼에 머문다. 모두 채워 보내면 「Thanks!」와 「We've received your message and will get back to you shortly.」가 뜬다.
8. 외부 연동 API: /api/v2/pages/는 HTTP 200 JSON이고 최상위 키는 meta, items이다. meta.total_count는 30이고 첫 응답의 items는 20개이다. 첫 항목은 id 60, title 「Welcome to the Wagtail Bakery!」, meta.type base.HomePage, meta.slug home, meta.locale en이다. 첫 항목의 detail_url과 html_url에는 포트 8000이 들어 있다. 회귀 기준의 API 범위는 /api/v2/pages/이고, 항목 이름과 값이 그대로여야 한다.
9. 데이터: DB의 페이지는 31개, 이미지는 37개이다.
10. 빵부스러기: 하위 화면 위에 홈에서 현재 화면까지 경로(빵부스러기)가 보이고, 중간 항목은 링크이다.
11. 없는 태그: 없는 태그 주소로 가면 「There are no blog posts tagged with …」 안내가 뜨고 /blog/로 돌아온다.
12. 홈: 홈에 「Welcome to the Wagtail Bakery!」 제목이 보인다.
13. 갤러리: 갤러리 화면에 이미지 11개가 보이고, 이미지마다 「Breads 1」 같은 캡션이 표시된다.
14. 문의 저장: 문의를 보내면 테스트 문의 1건이 실제 DB에 저장된다. 화면에 바로 보이지 않는 결과이다.

## 참고 관찰 (회귀 기준 아님)

- /api/v2/images/와 /api/v2/documents/가 200으로 응답했다. 이번 회귀 기준의 API 범위는 /api/v2/pages/로 둔다.
