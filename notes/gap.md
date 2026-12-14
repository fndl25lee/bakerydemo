# 차이 분석 — Wagtail 2.16.3 · Django 4.0.10 · Python 3.10 → Wagtail 8.1 · Django 6 · Python 3.12

조사만 했다. 아무것도 고치거나 설치하지 않았다.
근거 표기: `파일:줄`은 이 저장소에서 직접 읽은 것이다. `문서`는 docs.wagtail.org의 지원 표와 릴리스 노트를 읽은 것이다. 직접 확인하지 못한 것은 「추측」이라고 적었다.

## 목표 판의 요구 (문서: Upgrading Wagtail 지원 표)

- Wagtail 8.1: Django 5.2 · 6.0 · 6.1, Python 3.11 ~ 3.15. 그래서 Django 6은 6.0 또는 6.1을 가리키고, Python 3.12는 범위 안이다.
- 지금 판: Wagtail 2.16.3, Django 4.0.10, Python 3.10.22 (`py -3.12 ..\setup\kituv.py pip list -p .venv`).
- 판 사이 거리: Wagtail 2.16 → 8.1은 주 판 여섯 단계(3~8)를 건너뛴다. 릴리스 노트의 제거 항목은 4.0 · 5.0 · 6.0에서 확인했다.

## 1. 패키지

| # | 올리기를 막는 것 | 근거 | 요구 범위 / 영향 | 위험이 닿는 keep 줄 |
|---|---|---|---|---|
| P1 | Django를 4.0.x로 묶음 | `requirements/base.txt:1` `Django>=4.0,<4.1` (4.0.x만 허용. 설치된 판은 4.0.10) | 8.1은 Django 5.2 · 6.0 · 6.1이 필요하다(8.1 `pyproject.toml` 의존성 `Django>=5.2`와 분류자 5.2 · 6.0 · 6.1). 이 줄이 Django 5와 6을 모두 막는다 | 전부 |
| P2 | Wagtail을 2.16으로 묶음 | `requirements/base.txt:3` `wagtail>=2.16,<2.17` | 8.1 필요. 목표 판 한 번에 올리는 이유 | 전부 |
| P3 | wagtailfontawesome 1.1.x | `requirements/base.txt:4` `<1.2`, `settings/base.py:67`, `templates/includes/head.html:30-31` | Wagtail 8.1 지원 여부를 문서에서 못 찾았다. 추측: 새 판이나 대체가 필요할 수 있다 | 10(빵부스러기의 `fa-home` 아이콘, `breadcrumbs.html`) |
| P4 | django-debug-toolbar를 4 미만으로 묶음 | `requirements/base.txt:5` `<4`, `settings/base.py:66,78`, `urls.py:5,24` | 추측: 3.x는 Django 5.2 · 6을 지원하지 않는다. 설치된 판은 3.8.1이다. `urls.py`가 import하므로 판이 안 맞으면 서버가 안 켜진다 | 전부 |
| P5 | Pillow 9.5.0 (Python 3.12용 설치 파일 없음) | 설치 목록 `pillow 9.5.0`. 교안 7쪽의 설명 | Wagtail 8.1은 `Pillow>=9.1.0`만 요구한다(아래 P6 출처). 그래서 8.1 쪽에서는 Pillow가 막는 것이 아니고, 막는 것은 2.16이 Pillow를 묶는 줄이다(교안 7쪽). 새 환경에서는 Python 3.12용 새 Pillow가 깔린다 | 13(갤러리 이미지), 4, 2 (`{% image %}` 사용) |
| P6 | Wagtail 하위 패키지가 새 범위를 요구함 | 설치된 판은 `py -3.12 ..\setup\kituv.py pip list -p .venv`. 8.1의 요구 범위는 공식 배포 소스 [`pyproject.toml` v8.1](https://github.com/wagtail/wagtail/blob/v8.1/pyproject.toml) 의 `dependencies`(대략 35~57줄. 줄 번호는 가져온 본문을 세어 센 것이라 원문과 대조하지 못했다) | 표 아래의 「하위 패키지 비교」 참조. 요약: modelcluster 5.3 → `>=6.5,<7.0`, taggit 2.1.0 → `>=5.0,<7`, treebeard 4.7.1 → `>=4.8,<6.0`, DRF 3.15.1 → `>=3.18.0,<4.0`, django-filter 21.1 → `>=23.3`, draftjs-exporter 2.1.7 → `>=7.3.0,<8.0`, Willow 1.4.1 → `>=1.11.0,<2`, beautifulsoup4 4.9.3 → `>=4.13.3,<5`. 새 환경에서 Wagtail이 함께 올릴 것으로 본다(추측: 설치 순서를 따로 정할 필요는 없다) | 3 (태그), 8 (API), 2~4 |
| P7 | 관리 화면용 ModelAdmin 앱 | `settings/base.py:57` `wagtail.contrib.modeladmin`, `base/wagtail_hooks.py:1` | 문서: 6.0에서 제거됨. 외부 패키지 wagtail-modeladmin으로 옮겨졌다. INSTALLED_APPS에 남으면 서버가 켜지지 않는다 | 전부(시작 실패). 관리 화면은 범위 밖 |
| P8 | 운영 전용 패키지 | `requirements/production.txt:2,5,7,8,9,10,12,13` (elasticsearch==5.5.3, uwsgi, whitenoise<5.1, boto3==1.9.189, google-cloud-storage==1.20.0, django-storages<1.9, botocore<1.13, aws-requests-auth) | 추측: Django 6 · Python 3.12와 맞지 않는 묶음이 많다. 로컬 검색은 `settings/base.py:181` 데이터베이스 백엔드라 로컬 기능과 무관하다 | 없음(운영 배포 전용). 올리지 않을 줄 후보 |
| P9 | 루트 `requirements.txt`가 운영용 목록을 불러옴 | `requirements.txt:1` `-r requirements/production.txt`, `requirements/production.txt:1` `-r base.txt` | `requirements.txt`로 설치하면 P8의 운영 전용 패키지(uwsgi, psycopg2, boto3 1.9.189 등)까지 같이 설치된다. 새 가상환경에는 `requirements/base.txt` 쪽만 목표 판으로 바꿔 설치해야 한다(Windows에서 uwsgi 설치가 실패할 수 있다는 것은 추측) | 전부(설치 계획) |

### 하위 패키지 비교 (설치된 판 ↔ Wagtail 8.1 요구)

출처: [Wagtail v8.1 `pyproject.toml`](https://github.com/wagtail/wagtail/blob/v8.1/pyproject.toml) 의 `dependencies`와 `requires-python = ">=3.11"`.

| 패키지 | 설치된 판(.venv) | 8.1 요구 | 맞나 |
|---|---|---|---|
| Django | 4.0.10 | `>=5.2` | 아니오 |
| django-modelcluster | 5.3 | `>=6.5,<7.0` | 아니오 |
| django-taggit | 2.1.0 | `>=5.0,<7` | 아니오 |
| django-treebeard | 4.7.1 | `>=4.8,<6.0` | 아니오 |
| djangorestframework | 3.15.1 | `>=3.18.0,<4.0` | 아니오 |
| django-filter | 21.1 | `>=23.3` | 아니오 |
| draftjs_exporter | 2.1.7 | `>=7.3.0,<8.0` | 아니오 |
| Willow | 1.4.1 | `Willow[heif]>=1.11.0,<2` | 아니오 |
| beautifulsoup4 | 4.9.3 | `>=4.13.3,<5` | 아니오 |
| Pillow | 9.5.0 | `>=9.1.0` | 예 (3.12용 설치 파일이 없는 것은 별개) |
| requests | 2.34.2 | `>=2.11.1,<3.0` | 예 |
| openpyxl | 3.1.5 | `>=3.0.10,<4.0` | 예 |
| anyascii | 0.3.3 | `>=0.1.5` | 예 |
| telepath | 0.3.1 | `>=0.3.1,<1` | 예 |
| (설치 안 됨) | — | django-permissionedforms `>=0.1,<1.0`, django-ninja `>=1.6.3,<2.0`, pydantic `>=2,<3`, laces `>=0.1,<0.2`, django-tasks `>=0.9,<0.13`, modelsearch `>=1.3.2,<1.4`, swapper `>=1.4,<2` | 새로 깔린다 |
| l18n | 2021.3 | 8.1 의존성에 없음 | 새 환경에서는 빠진다 |

위 비교는 새 환경에서 `pip`가 이 범위로 풀 수 있는지(충돌이 없는지)까지 확인한 것은 아니다. 그 확인은 설치 단계에서 한다.

## 2. 코드

| # | 막거나 깨는 것 | 근거 | 영향 | 위험이 닿는 keep 줄 |
|---|---|---|---|---|
| C1 | `wagtail.core` import 경로 | `base/blocks.py:3`, `base/models.py:16-17`, `blog/models.py:14-15`, `breads/models.py:10-11`, `locations/models.py:9,11`, `base/templatetags/navigation_tags.py:3`, `search/views.py:5`, `urls.py:9`, `base/management/commands/load_initial_data.py:8` | 문서: 5.0에서 `wagtail.core` 모듈 제거. 이 import가 있는 곳에서 서버가 안 켜진다 | 전부 |
| C2 | 마이그레이션 파일의 `wagtail.core.blocks · fields` import | `base/migrations/0001_initial.py:8-9`, `0002_…:6-7`, `blog/migrations/0001_initial.py:10-11`, `0003_…:6-7`, `breads/migrations/0001_initial.py:8-9`, `0003_…:6-7`, `locations/migrations/0001_initial.py:9-10`, `0003_…:6-7` | 문서: 5.0에서 모듈 제거. 마이그레이션이 import에서 실패해 DB를 올릴 수 없다. 추측: 마이그레이션의 import를 새 경로로 바꿔야 한다 | 9, 14(DB), 전부 |
| C3 | `wagtail.admin.edit_handlers` import | `base/models.py:8`, `blog/models.py:13`, `breads/models.py:7`, `locations/models.py:10` | 문서: 5.0에서 모듈 제거 | 전부 |
| C4 | 패널 클래스 `ImageChooserPanel` · `StreamFieldPanel` · `SnippetChooserPanel` | `ImageChooserPanel`: `base/models.py:19,60,130,253,261,321,356`, `blog/models.py:16,82,156`, `breads/models.py:14,127,174`, `locations/models.py:13,123,169`. `StreamFieldPanel`: `base/models.py:14,129,265,320,357`, `blog/models.py:13,83`, `breads/models.py:128`, `locations/models.py:170`. `SnippetChooserPanel`: `blog/models.py:18` | 문서: 5.0에서 제거. 모델 import에서 실패한다. `PageChooserPanel`(`base/models.py:13,257,269,273,277`)의 제거 여부는 문서에서 못 찾았다(추측) | 전부 |
| C5 | 패널의 `classname="full"` | `base/models.py:128,254,319,359`, `blog/models.py:80,81,155`, `breads/models.py:126,173`, `locations/models.py:122,167,168,171` | 문서: 4.0에서 지원 제거. 관리 화면 패널 설정이라 유저 화면에는 영향이 없다고 본다(추측) | 없음 |
| C6 | `StreamField` 정의(JSON 저장) | `base/models.py:124,174,306,350`, `blog/models.py:70`, `breads/models.py:101`, `locations/models.py:142`. `use_json_field` 인자 없음 | 문서: 5.0은 `use_json_field=True`를 요구했고 6.0부터는 인자가 효과 없다. 2.16의 텍스트 저장을 JSON으로 바꾸는 마이그레이션이 DB에 필요하다(추측: 중간 판을 거치는지 한 번에 되는지는 직접 확인하지 못했다) | 8(API 본문 값), 4, 5, 2, 3(본문이 있는 모든 화면), 9 |
| C7 | 검색 `Query` 위치 | `search/views.py:6` `from wagtail.search.models import Query`, `:36-38` `Query.get` · `add_hit` | 문서: 5.0에서 `Query`가 `wagtail.contrib.search_promotions`로 이동했다. 5.0 노트의 표는 옛 import `from wagtail.search.models import Query`가 경고와 함께 당분간 동작한다고 하고 새 import는 `wagtail.contrib.search_promotions.models`이다. 6.0 노트는 `Query`가 더는 `wagtail.search`에 속하지 않는다고 적는다(옛 경로의 제거를 암시하지만 그 문구로 명시하지는 않는다). 그래서 8.1 대상으로는 새 경로로 바꿔야 한다. 앱은 `settings/base.py:44`에 이미 있다. [5.0 노트](https://docs.wagtail.org/en/stable/releases/5.0.html) · [6.0 노트](https://docs.wagtail.org/en/v6.0.2/releases/6.0.html#query-model-moved-to-wagtail-contrib-search-promotions). 8.1의 의존성에 `modelsearch>=1.3.2,<1.4`가 새로 있다. 검색 기능이 그쪽으로 옮겨졌는지는 8.1 노트를 확인하지 못했다(추측) | 6(검색) |
| C12 | `INSTALLED_APPS`의 `wagtail.core` | `settings/base.py:60` `'wagtail.core'` | 문서: `wagtail.core` 모듈은 5.0에서 제거됐다. 앱 항목이 그대로면 설정 로드에서 실패해 서버가 켜지지 않는다. 대체 이름(`wagtail`)은 이 조사에서 확인하지 못했다(추측) | 전부 |
| C8 | 영업 상태 판정이 서버 시각에 의존 | `locations/models.py:186-198` `datetime.now()` 로 요일 · 시각 비교 | 판 올리기와 무관하게 시각에 따라 문구가 바뀐다. 테스트에서 시각을 고정해야 한다. USE_TZ 설정과 맞물려 달라지는지는 직접 확인하지 못했다(추측) | 5 |
| C9 | 다국어 설정 | `settings/base.py:56` `wagtail.locales`, `:59` `wagtail.contrib.simple_translation`, `:189` `WAGTAIL_I18N_ENABLED`, `:191-195` | 8.1에서도 앱 이름이 같은지 문서에서 못 찾았다(추측). API 항목의 `meta.locale`이 달라질 수 있다 | 8(`meta.locale en`) |
| C10 | `USE_L10N` 설정 | `settings/base.py:152` | 추측: Django 5.0에서 제거됐지만 남아 있어도 해가 없다(경고 가능성만) | 없음 |
| C11 | 운영 설정의 저장소 이름 | `settings/production.py:92` `STATICFILES_STORAGE`, `:101,110` `DEFAULT_FILE_STORAGE` | 추측: Django 5.1에서 제거된 설정 이름이라 운영에서만 무시된다. 로컬 기능과 무관 | 없음 |

## 3. 템플릿

| # | 막거나 깨는 것 | 근거 | 영향 | 위험이 닿는 keep 줄 |
|---|---|---|---|---|
| T1 | `{% image %}` · `{% pageurl %}` · `{% richtext %}` · `{% wagtailuserbar %}` 사용 | `templates/blog/blog_index_page.html`, `breads/*.html`, `base.html:5` `{% load … wagtailuserbar %}`, `base/form_page_landing.html`(`richtext`) | 태그 이름과 로드 이름이 새 판에서도 같은지 직접 확인하지 못했다(추측: 대부분 같다). `{% image blog.image fill-850x450-c50 %}`의 필터 이름이 그대로여야 이미지 크기가 같다 | 2, 3, 4, 13 |
| T2 | 검색 결과 · 목록의 `result.specific` 사용 | `search/search_results.html`, `blog_index_page.html` | 추측: 새 판에서 동작은 같다. 쿼리 수가 바뀔 수 있다 | 6 |

## 4. 프런트

| # | 막거나 깨는 것 | 근거 | 영향 | 위험이 닿는 keep 줄 |
|---|---|---|---|---|
| F1 | ☰ 단추가 jQuery 1.12.4 · bootstrap.js 3.3.7에 기댐 | `templates/base.html:42-43`, `includes/header.html:8` `data-toggle="collapse" data-target="#main-navigation"`, `:23` `class="collapse navbar-collapse"` | 지원 끝난 JS다. 올리는 일이 아니라 바꾸는 일은 내가 정해야 한다. 바꾸면 ☰가 깨질 수 있다. 그대로 두면 판 올리기와 무관하게 동작한다(추측: Django · Wagtail 판과 이 JS는 서로 의존하지 않는다) | 1(☰) |
| F2 | 드롭다운 메뉴 마크업 | `templates/tags/top_menu.html:7` `dropdown-toggle`, `top_menu_children.html:3` | 원본에는 드롭다운이 없다(keep 1). JS를 바꿀 때 같이 확인할 것 | 1 |
| F3 | IE8용 스크립트 | `includes/head.html:43-47` html5shiv · respond | 유저 기능과 무관. 지원 끝난 JS를 정리할 때 후보 | 없음 |
| F4 | FontAwesome 글꼴 아이콘 | `includes/head.html:30-31`, `includes/footer.html`(`fa-github` · `fa-twitter` · `fa-link`), `tags/breadcrumbs.html`(`fa-home`) | P3과 이어진다. 패키지가 안 올라가면 아이콘이 사라진다(추측) | 10 |

## 5. 데이터

| # | 막거나 깨는 것 | 근거 | 영향 | 위험이 닿는 keep 줄 |
|---|---|---|---|---|
| D1 | DB 구조를 여섯 주 판만큼 올려야 함 | 셋업 점검: 페이지 31 · 이미지 37. `bakerydemodb`(SQLite) | 새 가상환경에서 `migrate`를 돌려야 한다. 한 번에 되는지 중간 판이 필요한지는 직접 확인하지 못했다(추측) | 9, 14 |
| D2 | StreamField 본문 저장 형식 변환 | C6과 같다 | 본문의 값이 달라지면 화면과 API의 값이 달라진다 | 4, 5, 8 |
| D3 | 검색 색인을 다시 만들어야 하는지 | `settings/base.py:181` 데이터베이스 검색 백엔드 | 구분: (확인함) 로컬은 데이터베이스 백엔드이고 외부 색인 서버를 쓰지 않는다. (확인하지 못함) 판을 올린 뒤 색인을 다시 만들어야 하는지는 문서에서 찾지 못했다. 새 환경에서 `update_index`를 돌리고 `/search/?q=bread`가 keep 6의 결과와 같은지 보아 확인한다(추측: 필요할 수 있다) | 6 |
| D4 | 원본 DB가 바뀜 | 테스트 문의 1건(keep 14) | 올리기 전 DB를 복사해 두면 그 한 건도 같이 보존된다. 페이지와 이미지의 수에는 영향 없음 | 14 |

## 6. keep.md 줄별 위험 요약

| keep 줄 | 위험 | 닿는 행 |
|---|---|---|
| 1 메뉴 · ☰ | 높음. JS를 바꾸면 ☰가 깨질 수 있다. 서버가 켜지는지는 C1~C7이 먼저 | F1, F2, C1~C4 |
| 2 블로그 순서 | 중간. 서버 시작 문제 이후 `date_published` 정렬 자체는 모델 코드라 같다고 본다(추측) | C1, C6, T1 |
| 3 블로그 태그 | 중간. 태그 라우트는 `RoutablePageMixin`이다. 판이 바뀌어도 같은지 직접 확인하지 못했다(추측) | P6, C1, C6 |
| 4 빵 원산지 · 종류 | 중간. 모델 필드는 그대로, 본문 저장 형식과 이미지 | C6, D2, P5 |
| 5 매장 영업 | 높음(시각 의존). 코드는 그대로지만 테스트에서 시각을 고정해야 한다 | C8, C6 |
| 6 검색 | 높음. `Query` import 실패와 색인 | C7, D3 |
| 7 문의 | 중간. `AbstractEmailForm` 위치는 직접 확인하지 못했다(추측: 그대로). 폼 화면은 `wagtail.contrib.forms` | C1, C3 |
| 8 API | 높음. 항목 이름 · 값이 판마다 달라질 수 있다(`meta.locale`, `detail_url` 포트 8000 등) | C6, C9, D2 |
| 9 데이터 31 · 37 | 중간. 마이그레이션이 한 번에 되어야 한다 | C2, D1 |
| 10 빵부스러기 | 낮음~중간. 아이콘 글꼴 | P3, F4 |
| 11 없는 태그 | 낮음. `messages` 사용 · 리다이렉트 | C1 |
| 12 홈 | 낮음. 서버가 켜지면 같다고 본다 | C1 |
| 13 갤러리 | 중간. 컬렉션 · 이미지 필터 | P5, T1 |
| 14 문의 저장 | 중간. 문의 제출 저장은 `wagtail.contrib.forms`가 한다(추측: 그대로) | D1, D4 |

## 7. 직접 확인하지 못한 것(추측으로 남김)

- wagtailfontawesome · django-debug-toolbar가 Wagtail 8.1 · Django 6에서 동작하는지
- 8.1에서 검색(`wagtail.search` · `Query`)이 새 의존성 `modelsearch`로 옮겨졌는지, 그래서 `search/views.py`의 코드가 더 달라져야 하는지
- 판을 올린 뒤 검색 색인을 다시 만들어야 하는지(D3. 새 환경에서 확인)
- `PageChooserPanel` · `wagtail.contrib.simple_translation` · `{% image %}` 필터가 8.1에도 그대로인지
- `INSTALLED_APPS`의 `wagtail.core`를 무엇으로 바꾸는지
- DB를 2.16에서 8.1로 한 번에 올릴 수 있는지(중간 판 필요 여부)
- `/api/v2/pages/` 응답의 항목 이름 · 값이 판 사이에서 같은지
- Wagtail 8.1이 요구하는 패키지 범위로 새 환경의 설치가 충돌 없이 풀리는지
