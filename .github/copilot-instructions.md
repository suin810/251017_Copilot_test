<!-- ---
applyTo: "**"
```instructions
<!-- ---
applyTo: "**"
--- -->

# 메모짱 — AI 에이전트 안내 (간결 요약)

이 파일은 AI가 이 코드베이스에서 안전하고 생산적으로 작업하도록 돕기 위한 핵심 규칙과 발견 가능한 패턴을 담습니다.

아키텍처(요약): Django 프로젝트 `memojjang/`가 루트 설정을 담당합니다. 앱은 `apps/` 폴더(예: `apps/memos/`, `apps/users/`)로 기능을 분리합니다. 데이터 흐름: 요청 -> `apps/*/views.py` -> `forms.py`/`models.py` -> `templates/`.

핵심 실무 팁(바로 활용 가능):
- 모델 변경 시: 반드시 `python manage.py makemigrations <app>`와 `python manage.py migrate`를 안내하고, 생성된 `migrations/` 파일을 커밋합니다.
- 테스트: 변경 제안에는 `python manage.py test` 실행 결과(또는 실패한 테스트 요약)를 포함하세요. 테스트는 각 앱의 `tests.py`를 확인합니다.
- 비밀 관리: 시크릿/토큰은 `.env` 또는 환경변수로 관리합니다. 코드에 직접 하드코딩된 시크릿이 보이면 즉시 .env로 옮기는 패치를 제안하세요.
- 변경 범위: 새로운 기능은 해당 앱 폴더 안에서 구현하고, 전역 설정 변경(예: `memojjang/settings.py`)은 최소화 후 명시적으로 설명하세요.

파일/패턴 예시(확인 우선순위):
- 프로젝트 설정: `memojjang/settings.py` (환경변수 로딩 지점 확인)
- 앱 엔트리포인트: `apps/memos/views.py`, `apps/memos/models.py`, `apps/users/views.py`
- 템플릿 규칙: `templates/<app>/<model>_list.html|_detail.html|_form.html`

개발/디버그 명령 (발견 가능한 기본 명령):
- 가상환경 + 의존성 설치 (권장):
  python -m venv .venv && source .venv/bin/activate && pip install -r requirements.txt
- 마이그레이션: python manage.py makemigrations && python manage.py migrate
- 개발 서버: python manage.py runserver
- 테스트: python manage.py test

AI가 반드시 지켜야 할 제약들:
- 절대: 비밀(시크릿, 토큰, 비밀번호)을 코드에 직접 추가하지 마세요.
- 모델 변경 시: 마이그레이션 파일 생성과 테스트 실행을 포함한 변경 제안만 허용합니다.
- 스타일/컨벤션: 기존 패턴(앱 단위 구조, 템플릿 네이밍)을 따르세요. 파일/함수명은 명확하고 한국어 주석은 최소화합니다.

추가 정보 요청: CI 설정, 실제 `requirements.txt`, 또는 배포 스크립트가 있으면 알려주세요 — 해당 정보가 있으면 지침에 CI/CD 및 배포 체크리스트를 추가하겠습니다.

피드백: 이 문서를 업데이트하려면 어떤 부분(테스트 커맨드, 사용 중인 외부 패키지, CI 명령)을 더 상세히 포함할지 알려주세요.
```