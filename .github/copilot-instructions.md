# Copilot instructions for this repository

This project is a small Django REST API that models `Restaurante` and `Prato` resources.
The file tree and relevant code examples are referenced below so AI coding agents can be immediately productive.

Summary
- **Stack:** Django 3.2, Django REST Framework, SQLite (local), drf-yasg (Swagger).
- **Run (docker):** `docker-compose up --build` — `docker-compose.yml` runs `makemigrations`, `migrate`, `loaddata seed.json` and `runserver`.
- **Run (local):** create a venv, `pip install -r requirements.txt`, then `python manage.py migrate` and `python manage.py loaddata restaurantes/fixtures/seed.json`.

Important files / places to inspect
- `manage.py` — entry point for Django commands.
- `setup/settings.py` — DB (SQLite), `INSTALLED_APPS`, `REST_FRAMEWORK` config, `MEDIA_ROOT`.
- `setup/urls.py` — routes and router definitions; Swagger UI available at `/`.
- `restaurantes/models.py` — `Restaurante`, `Prato` models (observe `Prato.tag` choices and `ImageField`).
- `restaurantes/serializers.py` — mostly `ModelSerializer`-based; `UserSerializer` uses `create_user` (password hashing) and custom `update` that handles password.
- `restaurantes/views.py` — mix of `viewsets.ModelViewSet` and `generics.ListAPIView`. Filters use `DjangoFilterBackend` and `SearchFilter`.
- `restaurantes/fixtures/seed.json` — initial data loaded by `loaddata`.
- `Dockerfile` and `docker-compose.yml` — useful for reproducing environment and DB init.

API structure & conventions (project-specific)
- Two API versions coexist: **v1** (function-based ListAPIView endpoints) and **v2** (router + ViewSets).
  - v1 examples (explicit paths in `setup/urls.py`):
    - `GET /api/v1/restaurantes/` — list restaurantes (`ListaRestaurantesView`).
    - `GET /api/v1/pratos/` — list pratos (`ListaPratosView`).
    - `GET /api/v1/restaurantes/<pk>/pratos/` — pratos of a restaurante (`ListaPratosDeUmRestauranteView`).
  - v2 (router): ViewSets registered at `/api/v2/`:
    - `/api/v2/restaurantes/` (ModelViewSet)
    - `/api/v2/pratos/` (ModelViewSet)
    - `/api/v2/user/` (UserViewSet)

- Pagination: **disabled** on ViewSets via `pagination_class = None` in `views.py`.
- Filtering: `DjangoFilterBackend` is used; `Prato` exposes `filterset_fields = ['tag']`.
- Authentication: `rest_framework_simplejwt` is installed but token endpoints are commented out in `setup/urls.py`. JWT is configured in `REST_FRAMEWORK` but JWT settings are commented.

Notable code quirks & actionable items (discoverable)
- In `restaurantes/serializers.py` the `ListaPratosDeUmRestauranteSerializer` defines `restaurante_nome = serializers.ReadOnlyField(source='restaurantes.nome')` but the model uses the FK field name `restaurante` (singular). This is likely a bug — the source should be `restaurante.nome`.
- The project relies on `Pillow` (see `requirements.txt`) because `Prato.imagem` is an `ImageField`. Ensure `MEDIA_ROOT` exists when running locally.
- Fixtures: `docker-compose.yml` runs `python manage.py loaddata seed.json`. The fixture is located at `restaurantes/fixtures/seed.json` — Django can find it via app fixtures, but be explicit when running locally if needed.

Common dev tasks & commands (exact)
- Build & run with Docker:
  ```bash
  docker-compose up --build
  ```
  This will run migrations, load fixtures and start the dev server on `0.0.0.0:8000`.
- Local setup (venv):
  ```bash
  python3 -m venv .venv
  source .venv/bin/activate
  pip install -r requirements.txt
  python manage.py migrate
  python manage.py loaddata restaurantes/fixtures/seed.json
  python manage.py runserver
  ```
- Run tests (if added): `python manage.py test`.

How to prompt an AI agent for this repo (good examples)
- "Adicionar filtro para `pratos` por `restaurante__nome` usando DjangoFilterBackend — mostre o código a modificar em `restaurantes/views.py`."
- "Corrigir o `source` em `ListaPratosDeUmRestauranteSerializer` para expor corretamente `restaurante_nome` e adicionar um teste simples em `restaurantes/tests.py`."
- "Adicionar upload de imagens via API para `Prato` e garantir que `MEDIA_ROOT` sirva arquivos em `DEBUG=True` — liste mudanças em `settings.py`, `serializers.py` e `urls.py`."

Avoid assumptions
- Do not assume JWT auth endpoints are active; they are present but commented in `setup/urls.py`.
- Database: uses SQLite in `settings.py` by default.

If something is unclear or you want more detail, tell me which area to expand (endpoints, auth, media handling, tests, or CI). 
