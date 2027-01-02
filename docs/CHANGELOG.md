<!-- ================================================================= -->
<!-- Development By Angel Esquivel (Automation) [AI-MONETIZE 2026] -->
<!-- ================================================================= -->
<!-- AI-MONETIZE - Generador de prompts de monetizacion IA -->

# CHANGELOG

| Campo | Contenido |
|---|---|
| Funcion | historial de versiones ejecutadas y capacidades verificadas (no es backlog) |
| Alcance | versiones del sistema con comportamiento verificado, en orden descendente |
| No cubre | backlog (`docs/PENDINGS.md`), pruebas (`docs/TESTING.md`) y evidencia fechada (`artifacts/reports/AAAAMM/`) |
| Se actualiza cuando | una version SemVer queda verificada; excedente de 150 lineas a `docs/history/CHANGELOG-AAAAMM.md` |

## [Unreleased]

## 1.4.0 (2026-10-21) - Fundamentos ComfyUI + Mapa de Oportunidades + Hardening de lint

### Added
- `docs/EVALUACION_OFERTAS.md` - evaluacion coste-beneficio al 100% de las 10 habilidades del mercado: metodo (variables de puntaje + etiquetas de evidencia V/V+/~/?), datos encontrados con marca de no verificado, cruce contra lo que el proyecto ya construye, ranking propio en tiers (Tier 1: AEO, Meta Ads creativos, productos digitales propios), costos/riesgos a resolver y criterio de activacion. Sin implementacion (Regla 5).
- `guides/content/06_COMFYUI_FUNDAMENTOS.md` - fundamentos operativos: modelo mental GPU/VRAM, anatomia de nodo, taxonomia de archivos y carpetas, regla de nombre exacto, tipos de nodo, Manager, entornos (local/Comfy Cloud/Comfy Deploy/RunPod), costos ocultos (egress, idle), minimos de VRAM, paralelizacion de rentas, upscale hibrido API->local, seguridad de custom nodes y checklist pre-vuelo.
- `PROMPT.md` - seccion "Oportunidades evaluadas (2026-10-21)" con el mapeo de las 10 habilidades (AEO y Meta Ads como gaps principales, productos digitales como techo) y agente WhatsApp via LLM como herramienta a evaluar.
- `docs/MODES.md` - seccion "Ofertas candidatas (evaluacion, NO implementadas)": AEO, Meta Ads creativos, agente WhatsApp via LLM.
- Config de lint explicita en `pyproject.toml` (`E4,E7,E9,F,I,UP,B`, ignore documentado de E402) + `ruff` en el extra `dev` + target `make lint`.

### Changed
- Corregidos 3 defectos detectados en auditoria (clasificados [Changed], Regla 11): `cli.py --diagnose-file` y `ComfyUIClient._cleanup_sync` referenciaban `Path`/`aiohttp` antes de asignar (UnboundLocalError); `RenderEngine._exec_render` usaba `output_dir` no definido en la ruta moneyprinter y de descarga.
- Deuda de lint: 253 fixes automaticos (imports sin usar, orden de imports, anotaciones modernas) + F841/B007/B904/E741; `validate` ahora se exporta desde `ai_monetize` y se declara `__all__` en los paquetes publicos. Resto documentado en `docs/PENDINGS.md`.
- Headers/footers (Regla 14) en 6 `__init__.py` y `docs/VERACIDAD_MMO.md`; `.gitignore`/`.dockerignore` con `.pytest_cache/` y `.ruff_cache/`.
- Version bump 1.3.0 -> 1.4.0 (pyproject + `ai_monetize.__version__`); metricas al dia: 205 tests (PROMPT.md y MASTER_PLAN).
- `guides/content/02_VIDEO.md` - regla de video >=12GB VRAM, nota de offloading y ahorro hibrido (API + upscale local), cross-link a fundamentos.
- `guides/reference/01_TOOLS.md` - filas Comfy Cloud y Comfy Deploy en GPU/Compute + costos ocultos.

## 1.3.0 (2026-09-15) - Mode D Websites: Audit + Oferta 2026 + Batch Leads

### Added
- `ai_monetize/websites/audit.py` - auditoria determinista de URL (3 defectos que cuestan llamadas/leads) + outreach basado en evidencia.
- `--audit`, `--audit-business`, `--audit-lang` flags en CLI para correr audit y generar texto listo para copiar.
- `ai_monetize/websites/leads.py` - batch por CSV: genera bundles por lead (opcionalmente corre audit si hay columna url).
- `--leads-file`, `--leads-out`, `--leads-audit` flags en CLI para batch de websites.
- `ai_monetize/websites/tracker.py` - tracker simple (cadencia 7/7/3) + flags CLI: `--tracker-add`, `--tracker-touch`, `--tracker-summary`.
- `docs/MODES.md` - definicion actual de modos + mapeo legacy.

### Changed
- Mode D oferta: modelo 2026 (sin fee de build, sin contrato, cancel anytime, cliente dueno del sitio) + tiers LATAM/US + upsell AI Receptionist (solo documentado).
- Mode D oferta (2026-10-08): nuevo add-on "Meta Ads -> WhatsApp" ($200-$400/mes, gasto del cliente lo paga el cliente, solo gestion) en `render_offer_md` (es/en).
- Websites generator: soporte basico de idioma (es/en), tema (dark/light), schema JSON-LD (LocalBusiness + FAQ), formulario de cotizacion a WhatsApp, y multi-pagina en tier Growth.
- `stages/analytics.py` (Mode D): TRACKING.md enfocado a dinero influido (leads -> cierres).
- Playbook Mode D (2026-10-08): seccion "Meta Ads -> WhatsApp" (upsell) + "Adquisicion de tus propios clientes" (anuncio propio =caballo en venta=, budget de prueba $25-$70) + criterio de veracidad de fuentes (mentorias prometiendo clientes garantizados).
- **Veracidad MMO 2026 (2026-10-11):** Creado `docs/VERACIDAD_MMO.md` (catalogo de veracidad por via: afiliacion, productos digitales/cursos, micro-SaaS, freelance/plataformas, clipping/faceless, local lead gen, IA+servicios profesionales, crypto). Incluye mediana vs promedio, timeline, reglas anti-estafa (FTC) y mapeo a Modos A-D. Enlazado desde `docs/MODES.md`, `docs/MASTER_PLAN.md`.
- Version bump: 1.0.2 -> 1.3.0 (pyproject + ai_monetize.__version__).

## 1.2.0 (2026-08-09) - Consistencia de Video (3 tecnicas)

### Added
- `docs/faceless-methodology.md` v2.1.0 - seccion "3 Tecnicas de Consistencia de Video": (1) Character Consistency via Seedance 2.5 R2V (50 refs, character sheet), (2) Scene/World Consistency via Google Flow + world plates + keyframes, (3) Voice Consistency via voice blocks (Voicebox/ElevenLabs). Orquestacion pipeline Modo A + regla de oro (consistencia es propiedad de la serie, no del clip)

### Changed
- `docs/faceless-methodology.md` - version 2.0.0 -> 2.1.0, fuentes actualizadas con transcripts 2026-08-03/05 (fMU7Ku8ma4A, 3h89eX-p5sE, JWeSMMMJbts)

## 1.1.0 (2026-07-30) - Guias Operativas + Anti-Deteccion

### Added
- `guides/operations/01_IP_ANTI_DETECTION.md` - Guia completa anti-deteccion: senales por plataforma, tipos de IP (VPN/datacenter/residencial/mobile), browser fingerprinting (Canvas/WebGL/Audio/fonts), content fingerprint evasion, arquitectura recomendada por cuenta, pipeline de creacion segura, warm-up 7-14 dias, health monitoring, costos de infraestructura ($50-299/mes)
- `guides/operations/02_OPERATIONAL_MODELS.md` - Comparativa exhaustiva de 4 modelos: Freelancer (CaaS $10-50/clip, caso verificado $24,859/mes), Solo Operator (canales propios, $10-50K+/mes), Team/Agency (contratacion VAs, SOPs), Hibrido (recomendado, revenue mixing $500-22K/mes). Plan de 12 meses detallado
- `guides/operations/03_PLATFORM_RESTRICTIONS.md` - Politicas 2026 por plataforma: TikTok (Creative Health Scores, limites, shadowban triggers), YouTube (YPP, AI disclosure, cross-account enforcement), Instagram/Meta (Business Manager linking, cross-platform graph), Reddit, X/Twitter. Estrategia multi-plataforma segura
- `guides/operations/04_NICHE_STRATEGY.md` - Estrategia por nicho: Green Grid top 10 scoring, high vs low RPM, evergreen vs trending, estrategia dual (cuentas propias en high RPM + freelance en low RPM), ejemplo completo para AI Tools
- `PROMPT.md` - v1.1.0: tabla de guias operativas, seccion anti-deteccion como capa externa obligatoria, gaps documentados en ai-monetize accounts module, nueva decision 2026-07-30

### Changed
- `PROMPT.md` - version bump 1.0.3 -> 1.1.0, nuevas reglas NO HACER (multi-cuenta sin anti-deteccion, cross-post identico)

## 1.0.3 (2026-07-29) - Produccion + Integraciones Externas

### Added
- `integrations/postiz/client.py` - PostizClient con schedule_post, list_posts, analytics, health
- `integrations/openmontage/client.py` - OpenMontaceClient con 12 pipelines via CLI subprocess
- `publish/providers/reddit.py` - RedditProvider (OAuth2, text/link/media, comments, metrics)
- `publish/providers/twitter.py` - TwitterProvider (OAuth 2.0, media upload chunked, reply, metrics)
- `utils/logging_config.py` - Logger centralizado JSON/rotacion, JSONFormatter, vars LOG_DIR/LOG_LEVEL/LOG_FORMAT
- `web/api.py` - CORS middleware, `/health` endpoint (DB/Redis/Celery/backends/platforms), `/monitor` dashboard HTML
- `web/server.py` - setup_logging() al inicio, banner con link a /monitor
- `scripts/run_tests.sh` - Runner auto-venv: crea venv si falta, instala extras, ejecuta pytest
- CI/CD - lint stage (ruff), docker stage (build + verify)
- Dockerfile - HEALTHCHECK contra /health, /var/log/ai-monetize
- `.env.template` - REDDIT_* y TWITTER_* variables
- 14 nuevos tests (Reddit + Twitter), 51 total publish tests

### Changed
- `publish/providers/__init__.py` - reddit + twitter registrados en PROVIDER_REGISTRY (5 providers total)
- `pyproject.toml` - version sync 1.0.2
- `.github/workflows/test.yml` - usa `scripts/run_tests.sh`, evita test_db.py en CI
- `docker-compose.yml` - healthcheck actualizado a /health
- Docstrings agregados en todos los providers, types.py, exceptions.py

### Fixed
- `render/backends.py` - leak parcial de API key ([:8]) reemplazado por "[configured]"

## 1.0.2 (2026-07-16) - Publish Real + CLIP Token Fix

### Added
- `publish/` module - real social media publishing with simulated fallback
- `publish/providers/` - TikTok, YouTube, Instagram providers with API + simulated
- `publish/manager.py` - PublishManager with credential store, multi-platform routing
- `publish/providers/base.py` - SocialProvider ABC (httpx-based, rate limiting, auth)
- `publish/providers/types.py` - PublishContent, PublishResult, PostMetrics, AccountMetrics
- `--publish-real` CLI flag - forzar publicacion real (sin fallback simulated)
- `--publish-configure` CLI flag - configurar credenciales por plataforma
- `--publish-list` CLI flag - listar plataformas configuradas
- `docker-compose.yml` - agregado PostgreSQL 16 + Redis 7
- `pyproject.toml` - agregado httpx, psycopg2, sqlalchemy, redis como dependencias core
- `tests/test_publish.py` - 32 tests de providers, manager, stage integration

### Changed
- `stages/publish.py` - PublishStage usa PublishManager real en vez de `_simulate_publish()`
- `utils/prompt_diagnostic.py` - `_estimate_clip_tokens()` usa tokenizer CLIP real (openai/clip-vit-large-patch14) con lazy-load + fallback 1.45x

### Fixed
- Negative prompt en `modal_batch_diversidad.py` - acortado de 50w/96t a 23w/46t CLIP tokens
- Validacion de credenciales en providers: publish() no lanza excepcion si sin creds, va a simulated


## v<major> - Releases anteriores archivadas (2026-12)


<!-- End Development By Angel Esquivel (Automation) [AI-MONETIZE 2026] -->
