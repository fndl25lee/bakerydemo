# 문제 기록 — 올리기를 막는 것과 기능을 깨뜨릴 수 있는 것 (초안)

목표: Wagtail 8.1 · Django 6 · Python 3.12. 참고: `notes/request.md` · `notes/gap.md` · `notes/keep.md`.
이 파일은 풀 문제의 초안이다. 무엇을 풀지는 내가 고른다. 코드는 고치지 않았다.

- 근거의 `P · C · T · F · D` 번호는 `notes/gap.md`의 행이고, `keep N`은 `notes/keep.md`의 줄이다.
- 「새 환경」은 4부에서 만들 `.venv312`다. 그 환경은 아직 없어서, 확인 명령은 올린 뒤에 돌리는 것이다.
- 직접 확인하지 못한 것은 「추측」이라고 적었다.
- 범위 결정(내가 정함): ModelAdmin은 외부 패키지를 추가하지 않고 정리한다. JS 교체는 이번 범위에서 뺀다. 검색 · API · DB 보존은 문제를 따로 둔다.

## 풀 문제

### 문제 1. 판 묶음과 설치 목록

- 무엇이 막나: Django 4.0.x와 Wagtail 2.16에 고정되어 있고, 하위 패키지(modelcluster · taggit · treebeard · DRF · django-filter · draftjs_exporter · Willow · beautifulsoup4)도 8.1이 요구하는 범위와 맞지 않는다. 루트 `requirements.txt`는 운영용 목록까지 불러온다.
- 근거: gap P1 · P2 · P5 · P6 · P9. `requirements/base.txt:1`(`Django>=4.0,<4.1`) · `requirements/base.txt:3`(`wagtail>=2.16,<2.17`) · `requirements.txt:1`(`-r requirements/production.txt`) · `requirements/production.txt:1`(`-r base.txt`). 8.1 요구 범위는 gap.md의 「하위 패키지 비교」(Wagtail v8.1 `pyproject.toml`).
- 닿는 keep: 전부.
- 완료 상태: 새 환경이 Wagtail 8.1 · Django 6.x · Python 3.12이고 설치 충돌이 없다. 운영 전용 패키지는 새 환경에 들어가지 않는다.
- 확인 방법: `.\.venv312\Scripts\python.exe -m pip show wagtail django`가 Wagtail 8.1과 Django 6.x를 보이고, `.\.venv312\Scripts\python.exe --version`이 3.12이고, `.\.venv312\Scripts\python.exe -m pip check`가 충돌 없이 끝난다.
- 얽힘: 문제 2 · 3 · 4 · 5와 함께 풀어야 시작 검사가 통과한다.

### 문제 2. 제거된 import · 패널 · 앱 이름

- 무엇이 막나: 제거된 `wagtail.core` · `wagtail.admin.edit_handlers`와 패널 클래스 `ImageChooserPanel` · `StreamFieldPanel` · `SnippetChooserPanel`을 모든 앱의 모델과 뷰가 쓰고, `INSTALLED_APPS`에도 `wagtail.core`가 있다. 서버가 켜지지 않는다.
- 근거: gap C1 · C3 · C4 · C12(문서: 5.0에서 제거). `base/models.py:8,16-17,19` · `base/blocks.py:3` · `blog/models.py:13-18` · `breads/models.py:7-14` · `locations/models.py:9-13` · `base/templatetags/navigation_tags.py:3` · `search/views.py:5` · `urls.py:9` · `base/management/commands/load_initial_data.py:8` · `settings/base.py:60`. `PageChooserPanel`(`base/models.py:13,257,269,273,277`)의 제거 여부는 문서에서 못 찾았다(추측).
- 닿는 keep: 전부.
- 완료 상태: 제거된 import와 앱 이름이 코드와 설정에 남아 있지 않고 시작 검사가 통과한다. 화면과 동작은 그대로다.
- 확인 방법: 새 환경에서 `.\.venv312\Scripts\python.exe manage.py check`가 오류 없이 끝난다. `Select-String -Path bakerydemo\*\*.py,bakerydemo\settings\*.py -Pattern 'wagtail\.core|edit_handlers'`로 찾았을 때 앱 코드와 설정에는 안 나온다(마이그레이션 파일은 문제 6에서 다룬다).
- 얽힘: 문제 1 · 3 · 4 · 5와 시작 검사를 같이 막는다. 문제 6은 이 문제 뒤에 시험할 수 있다.

### 문제 3. ModelAdmin 앱 정리 (외부 패키지를 추가하지 않는다)

- 무엇이 막나: `wagtail.contrib.modeladmin`이 6.0에서 제거됐는데 `INSTALLED_APPS`와 관리자 메뉴 등록 코드가 쓴다. 남아 있으면 서버가 시작하지 못한다. 관리 화면(`/admin/`)은 이 챌린지의 범위 밖이다.
- 근거: gap P7(문서: 6.0에서 제거, 외부 패키지 wagtail-modeladmin으로 이전). `settings/base.py:57`(`'wagtail.contrib.modeladmin'`), `base/wagtail_hooks.py:1-2`(구 ModelAdmin import `ModelAdmin` · `ModelAdminGroup` · `modeladmin_register`), 전용 클래스 `BreadIngredientAdmin`(`:24`) · `BreadTypeAdmin`(`:31`) · `BreadCountryAdmin`(`:36`) · `BreadModelAdminGroup`(`:41`, 메뉴 `Bread Categories`) · `PeopleModelAdmin`(`:48`) · `FooterTextAdmin`(`:57`) · `BakeryModelAdminGroup`(`:62`, 메뉴 `Bakery Misc`), 등록 `modeladmin_register(...)`(`:71-72`).
- 닿는 keep: 전부(시작 실패). 유저 화면과는 무관하다.
- 방향(내가 정함): wagtail-modeladmin 같은 외부 패키지를 추가하지 않는다. 정리 대상은 넷이다 — ① `INSTALLED_APPS`의 앱 항목, ② 두 관리자 메뉴 등록(`:71-72`), ③ 구 ModelAdmin import(`:1-2`), ④ 그 import에 기대는 전용 클래스 일곱 개. 기존 모델(`Country` · `BreadIngredient` · `BreadType` · `People` · `FooterText`)과 스니펫 정의, 데이터는 그대로 보존한다.
- 완료 상태: 시작 검사가 통과하고, 위 ①~④가 코드와 설정에 남아 있지 않다. 모델 · 스니펫 · 데이터는 그대로다. 그 두 메뉴로 관리하던 화면은 없어진다(범위 밖이라 받아들인다).
- 확인 방법: 새 환경에서 `.\.venv312\Scripts\python.exe manage.py check`와 `runserver`가 오류 없이 켜진다. `Select-String -Path bakerydemo\base\wagtail_hooks.py,bakerydemo\settings\base.py -Pattern 'modeladmin|ModelAdmin'`에 구 항목이 남지 않는다. `manage.py makemigrations --check --dry-run`이 이 정리로 새 마이그레이션을 만들지 않는다. 위 모델의 행 수가 올리기 전과 같다(`manage.py shell`에서 `.objects.count()`).
- 얽힘: 문제 1 · 2 · 4 · 5 · 7(구 `Query` import)과 함께 시작 검사를 막는다.

### 문제 4. Debug Toolbar가 제거된 API를 씀

- 무엇이 막나: 설치된 django-debug-toolbar 3.8.1의 정적 파일 패널이 `get_storage_class`를 쓴다. 그 함수는 Django 5.1에서 제거됐다(공식 릴리스 노트로 확인된 사실). 그런데 `urls.py`와 설정이 debug_toolbar를 불러온다. `<4` 묶음이라 Django 5.2 · 6과 함께 쓸 수 없다.
- 근거: gap P4. `.venv\Lib\site-packages\debug_toolbar\panels\staticfiles.py:6`(`from django.core.files.storage import get_storage_class`)와 `:57`(`get_storage_class(settings.STATICFILES_STORAGE)`)를 직접 읽었다. `requirements/base.txt:5`(`<4`) · `urls.py:5,24` · `settings/base.py:66,78`. 「Django 5.1에서 제거」는 공식 릴리스 노트로 확인된 사실이다(내가 이 세션에서 직접 읽은 것이 아니라 전달받아 반영했다).
- 닿는 keep: 전부(시작 실패).
- 완료 상태: 새 환경에서 시작이 debug_toolbar 때문에 실패하지 않는다. 유저 화면에는 툴바가 필요하지 않다.
- 확인 방법: 새 환경에서 `.\.venv312\Scripts\python.exe manage.py check`가 통과하고 `runserver` 후 `http://127.0.0.1:8040/`가 200으로 열린다.
- 얽힘: 문제 1(판 범위)과 문제 2 · 3 · 5와 함께 시작 검사를 막는다.

### 문제 5. wagtailfontawesome가 제거된 `wagtail.core`를 씀 (아이콘)

- 무엇이 막나: 설치된 wagtailfontawesome 1.1.4의 훅 파일이 `wagtail.core`에서 `hooks`를 가져온다. `wagtail.core`는 5.0에서 제거됐다. 이 import가 실패하면 앱 로드가 실패한다. 유저 화면의 아이콘(홈 아이콘 · 푸터)도 이 패키지의 CSS에 기댄다.
- 근거: gap P3 · F4. `.venv\Lib\site-packages\wagtailfontawesome\wagtail_hooks.py:10-11`(`from wagtail.core import hooks`, 실패하면 `wagtail.wagtailcore`로 물러나는데 그것도 없다)를 직접 읽었다. 같은 파일 2줄은 `pkg_resources`를 쓰는데, 새 Python 3.12 환경에는 기본으로 없을 수 있다(추측). `requirements/base.txt:4` · `settings/base.py:67` · `includes/head.html:30-31` · `tags/breadcrumbs.html`(`fa-home`) · `includes/footer.html`.
- 닿는 keep: 10(빵부스러기의 홈 아이콘). 푸터 아이콘은 keep에 없다.
- 완료 상태: 앱 로드가 이 패키지 때문에 실패하지 않고, 하위 화면의 빵부스러기 첫 칸에 홈 아이콘이 보인다. 새 판의 패키지로 바꿀지 아이콘 CSS를 직접 둘지는 내가 정한다.
- 확인 방법: 새 환경에서 `manage.py check`가 통과하고, 하위 화면(예: `/breads/`)의 빵부스러기 첫 칸에 홈 아이콘이 보이고, 푸터 아이콘 세 개가 보인다.
- 얽힘: 문제 1 · 2 · 3 · 4와 함께 시작 검사를 막는다.

### 문제 6. 마이그레이션 파일과 StreamField 정의

- 무엇이 막나: 마이그레이션 파일 8개가 제거된 `wagtail.core.blocks · fields`를 import해서 DB를 올릴 수 없다. StreamField의 저장 형식이 바뀌어, 본문이 있는 화면의 값이 달라질 수 있다.
- 근거: gap C2 · C6 · D2. `base/migrations/0001_initial.py:8-9` · `base/migrations/0002_auto_20170329_0055.py:6-7` · `blog/migrations/0001_initial.py:10-11` · `blog/migrations/0003_auto_20170329_0055.py:6-7` · `breads/migrations/0001_initial.py:8-9` · `breads/migrations/0003_auto_20170329_0055.py:6-7` · `locations/migrations/0001_initial.py:9-10` · `locations/migrations/0003_auto_20170329_0055.py:6-7`. StreamField 정의: `base/models.py:124,174,306,350` · `blog/models.py:70` · `breads/models.py:101` · `locations/models.py:142`(문서: 5.0은 `use_json_field=True`를 요구했고 6.0부터 인자는 효과가 없다).
- 닿는 keep: 9, 14, 8, 4, 5.
- 먼저 할 것 — 시험용 DB의 실제 경로 확인: `settings/base.py:116-121`의 DB 경로는 `os.path.join(BASE_DIR, 'bakerydemodb')`로 고정돼 있고 환경 변수로 바꾸는 길이 없다. 그래서 설정을 그대로 두고 `migrate`를 돌리면 실제 `bakerydemodb`가 올라간다. `migrate` 전에 새 환경에서 `.\.venv312\Scripts\python.exe manage.py shell -c "from django.conf import settings; print(settings.DATABASES['default']['NAME'])"`로 DB의 실제 경로를 찍어, 실제 DB가 아닌 시험용 경로를 가리키는지 눈으로 확인한다. 어떻게 시험용 경로로 돌릴지는 계획에서 정한다.
- 두 가지 검증을 나눈다:
  - (가) 빈 DB의 스키마 검증 — 데이터가 없는 시험용 DB에서 `migrate`가 끝나고 `makemigrations --check --dry-run`이 「No changes」인지만 본다. 마이그레이션 import와 모델 정의가 맞는지의 확인이다.
  - (나) 예제 데이터가 있는 DB의 화면 검증 — 실제 DB를 복사한 시험용 DB(복사본)에서 `migrate`를 돌려 본문이 있는 화면(빵 · 매장)이 원본(keep 4 · 5)과 같은지 본다. StreamField 변환이 값을 바꾸는지는 (나)에서만 드러난다.
- 완료 상태: (가) 빈 DB에서 `migrate`가 끝나고 「No changes」다. (나) 예제 데이터가 있는 시험용 DB에서도 `migrate`가 끝나고, 빵과 매장 상세의 본문이 원본과 같다.
- 확인 방법: 위 경로 확인 뒤 (가) → (나) 순서로 한다. (나)의 비교 대상은 keep 4(Bolani · Black bread · Bhakri의 원산지와 종류)와 keep 5(Hof의 영업시간)다.
- 얽힘: 문제 2 뒤에 시험할 수 있다. 문제 7 · 8 · 9가 (나)의 시험용 DB를 쓴다. 문제 10의 실제 DB 이전 전에 (가)와 (나)가 모두 끝나야 한다.

### 문제 7. 검색

- 무엇이 막나: 두 가지가 섞여 있어 나눠 본다.
  - (가) 구 `Query` import — `search/views.py`가 `wagtail.search.models`에서 `Query`를 가져온다. 이 모듈에서는 빠졌고, `urls.py`가 이 뷰를 import하므로 이 줄은 검색 화면만이 아니라 시작 검사에도 영향을 준다. 새 위치는 `wagtail.contrib.search_promotions`(5.0에서 이동, 6.0에서 `wagtail.search`에서 빠짐)이고, 거기에 검색 로그의 `Query`가 있다.
  - (나) 검색 결과 — 내부 검색은 Wagtail 7.2부터 ModelSearch(`modelsearch` 패키지)가 맡는다(공식 릴리스 노트로 확인된 사실). `modelsearch>=1.3.2,<1.4`는 8.1 `pyproject.toml`에서 직접 확인했다. 그래서 `bread`와 `Hof`의 결과가 같은지는 비교로 확인한다. 색인을 다시 만들어야 하는지도 모른다.
- 근거: gap C7 · D3. `search/views.py:6`(`from wagtail.search.models import Query`) · `search/views.py:36-38`(`Query.get` · `add_hit`) · `urls.py:7`(`from bakerydemo.search import views as search_views`) · `settings/base.py:44`(`wagtail.contrib.search_promotions`는 이미 있다) · `settings/base.py:181`(데이터베이스 검색 백엔드). `Query` 이동은 5.0(옛 import는 경고와 함께 동작)과 6.0(`wagtail.search`에서 빠짐) 릴리스 노트로 확인했다.
- 닿는 keep: (가) 시작 검사라서 전부, (나) 6.
- 순서의 구분: (가)는 문제 1 · 2 · 3 · 4 · 5와 같은 시작 검사 묶음에서 먼저 푼다. (나)의 결과 비교는 문제 6의 시험용 DB(예제 데이터가 있는 것)가 준비된 뒤에 한다.
- 완료 상태: (가) `search/views.py`가 새 위치의 `Query`를 쓰고 시작 검사가 통과한다. (나) 새 서버에서 `bread`와 `Hof` 두 검색이 원본과 같은 결과를 낸다.
- 확인 방법: (가) 새 환경에서 `manage.py check`가 통과한다. (나) 시험 DB가 준비된 새 서버에서 `/search/?q=bread`가 Bread Bagel, Bread Black bread, 「Blog post:」가 붙은 Bread and Circuses · The Great Icelandic Baking Show · The Joy of (Baking) Soda · The Greatest Thing Since Sliced Bread를 같은 구성으로 내고, `/search/?q=Hof`가 「Location: Hof」를 낸다. 결과가 비면 새 환경에서 색인을 다시 만들고(`update_index`) 같은 검색을 다시 비교한다.
- 얽힘: (가)는 시작 검사 묶음이고, (나)는 문제 6의 (나)가 끝난 뒤에 한다. ModelSearch로 인해 `search/views.py`가 더 달라야 하는지는 새 판의 안내를 보며 확인한다(추측).

### 문제 8. 외부 연동 API 응답

- 무엇이 막나: `/api/v2/pages/` 응답의 항목 이름 · 값 · 순서가 판마다 달라질 수 있다. 본문 저장 형식(문제 6)과 다국어 설정이 영향을 준다.
- 근거: gap C6 · C9 · D2. `api.py:7-14` · `settings/base.py:56,59,189-195`(`wagtail.locales` · `simple_translation` · `WAGTAIL_I18N_ENABLED` · 언어 목록).
- 닿는 keep: 8.
- 완료 상태: 같은 조건에서 새 서버의 기본 응답이 원본과 같다. 이 챌린지의 API 범위는 `/api/v2/pages/`다. `/api/v2/images/`와 `/api/v2/documents/`는 참고 관찰이라 기준이 아니다.
- 확인 방법: 올리기 전에 원본 서버(8040)의 `/api/v2/pages/` 기본 응답 전체를 저장해 둔다(저장 위치와 방법은 4부 기능 고정에서 정한다). 올린 뒤 새 서버에서 같은 주소를 같은 조건으로 불러, 최상위 키(`meta` · `items`) · `meta.total_count`(30) · 항목 순서 · 항목마다의 키와 값을 모두 견준다. 첫 항목 표본은 id 60 · 「Welcome to the Wagtail Bakery!」 · `base.HomePage` · `home` · `en`이다. `detail_url` · `html_url`의 포트 8000은 DB의 사이트 설정에서 오므로 DB를 보존하면 같아야 한다.
- 얽힘: 문제 6 · 10의 DB가 필요하다. 문제 6의 StreamField 변환이 값을 바꾸면 여기서 드러난다.

### 문제 9. 이미지 렌더

- 무엇이 막나: 이미지 라이브러리가 새 판으로 바뀐다. 설치된 Pillow 9.5.0은 Python 3.12용 설치 파일이 없다. 8.1은 `Pillow>=9.1.0`만 요구해서 8.1이 막는 것이 아니라 2.16의 묶음이 막는 것이다. `{% image %}` 필터의 결과가 같은지는 확인하지 못했다.
- 근거: gap P5 · T1. 설치 목록 `pillow 9.5.0` · `templates/blog/blog_index_page.html`(`fill-850x450-c50`) · `templates/tags/gallery.html`(`fill-285x200-c100`).
- 닿는 keep: 13, 2, 4.
- 완료 상태: 갤러리 이미지 11개와 캡션이 보이고, 블로그 카드와 빵 목록의 이미지가 깨지지 않는다.
- 확인 방법: 새 서버에서 갤러리에 이미지 11개와 「Breads 1」 같은 캡션이 보이고, `/blog/`와 `/breads/`의 이미지가 모두 뜬다.
- 얽힘: 문제 1(판)과 문제 10(실제 DB의 이미지)과 이어진다.

### 문제 10. DB 보존과 실제 DB 이전

- 무엇이 막나: 2.16의 DB 구조를 8.1까지 한 번에 올릴 수 있는지 모른다. 올리다 데이터가 달라지거나 지워지면 되돌릴 기준이 필요하다.
- 근거: gap D1 · D4. 셋업 점검의 DB(`bakerydemodb`): 페이지 31 · 이미지 37. 현재 문의는 총 2건이고 그중 1건이 내가 보낸 테스트 문의(keep 14)다. 교안 24쪽의 순서(DB 복사 뒤 올리기).
- 닿는 keep: 9, 14.
- 완료 상태: 올린 뒤에도 페이지 31개 · 이미지 37개가 그대로이고, 문의의 전체 건수가 올리기 전과 같으며(2건), 그중 테스트 문의가 그대로 남아 있다. 실제 DB 이전은 새 환경에서 테스트가 모두 통과하고 백업이 확인된 뒤에, 교안 24쪽 순서로 한다.
- 확인 방법: 올리기 전에 DB를 복사해 두고(`Copy-Item bakerydemodb ..\bakerydemodb.before`) 복사본이 있는지 눈으로 확인한다. 올리기 전과 후에 같은 셸 명령으로 `Page.objects.count()`(31), `Image.objects.count()`(37), 문의 제출의 전체 건수(2)를 세고, 테스트 문의가 그대로 있는지 그 내용으로 확인한다. 달라졌거나 문제가 생기면 복사본으로 되돌린다.
- 얽힘: 문제 6의 (가) · (나)를 시험용 DB로 먼저 하고, 문제 7 · 8 · 9의 비교가 끝난 뒤에 실제 DB에서 한다.

## 회귀 확인 (고치지 않는다)

### 회귀 11. 390px의 ☰ 메뉴

- 무엇을 확인하나: ☰ 접기가 jQuery 1.12.4와 bootstrap.js 3.3.7에 기댄다. JS 교체는 이번 범위에서 뺐고, 판을 올린 뒤 같은 동작이 남는지만 본다.
- 근거: gap F1 · F2. `templates/base.html:42-43` · `includes/header.html:8,23` · `tags/top_menu.html:7`.
- 닿는 keep: 1.
- 완료 상태: 새 서버에서 창 폭 390px일 때 ☰를 누르면 메뉴가 펼쳐지고 다시 누르면 접힌다. 펼친 상태에서 Breads로 이동된다. 로고를 누르면 홈으로 돌아온다.
- 확인 방법: 새 서버를 브라우저에서 열어 창 폭을 390px로 줄이고 위 순서대로 눌러 본다.
- 얽힘: 문제 1 · 2 이후에만 볼 수 있다. 판을 올린 것만으로 깨질 이유는 없다고 보지만 확인하지 못했다(추측).

## 얽힌 문제

- 시작 검사 묶음: 문제 1 · 2 · 3 · 4 · 5와 문제 7의 (가)(구 `Query` import)는 서로 얽혀 있어서 함께 풀어야 `manage.py check`가 통과한다. 하나만 고쳐서는 서버가 켜지지 않는다.
- 문제 6은 문제 2 뒤에 시험한다. 마이그레이션이 import에서 먼저 실패하기 때문이다.
- 문제 7의 (나)와 문제 8 · 9의 비교는 문제 6의 (나)에서 준비한 예제 데이터가 있는 시험용 DB가 있어야 한다.
- 문제 10(실제 DB)은 문제 6 · 7 · 8 · 9가 시험용 DB에서 통과한 뒤에 한다.
- 회귀 11은 시작 검사가 통과한 뒤에 확인한다.

## 올리지 않은 줄

| 줄(gap.md) | 이유 |
|---|---|
| P8 운영 전용 패키지(`requirements/production.txt`의 uwsgi · boto3 · elasticsearch 등) | 로컬 기능과 무관하다. 문제 1에서 새 환경에 설치하지 않는 것으로 다룬다 |
| C11 운영 설정의 저장소 이름(`settings/production.py:92,101,110`) | 운영에서만 쓰는 설정이다 |
| C5 패널의 `classname="full"` | 관리 화면 패널 설정이라 유저 화면에 영향이 없다고 본다(추측). 시작 검사에서 막히면 다시 올린다 |
| C10 `USE_L10N`(`settings/base.py:152`) | 남아 있어도 해가 없다고 본다(추측) |
| F3 IE8용 스크립트(`includes/head.html:43-47`) | 유저 기능과 무관하다. JS 교체는 이번 범위에서 뺐다 |
| F1 · F2의 JS 교체 | 범위에서 뺀다. 회귀 11로 동작만 확인한다 |
| C8 영업 상태의 서버 시각 의존(`locations/models.py:186-198`) | 판을 올려서 깨지는 것이 아니다. 4부 기능 고정에서 시각을 고정해 테스트한다 |
| T2 `result.specific` 사용 | 위험이 낮다. 문제 7의 검색 비교에 포함된다 |
| D4 원본 DB에 늘어난 테스트 문의(현재 문의 총 2건 중 1건) | 안내 사항이다. 문제 10의 확인 대상(전체 건수와 테스트 문의 보존)에 넣었다 |
| 관리 화면(`/admin/`)과 `/api/v2/images/` · `/api/v2/documents/` | 이 챌린지의 범위 밖이거나 참고 관찰이다 |
