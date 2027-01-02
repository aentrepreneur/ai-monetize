<!-- ================================================================= -->
<!-- Development By Angel Esquivel (Automation) [AI-MONETIZE 2026] -->
<!-- ================================================================= -->
<!-- AI-MONETIZE - Generador de prompts de monetizacion IA -->

# QUICKSTART: AI-Monetize en 2 Minutos

## Nuevo usuario? Empieza aqui

```bash
python3 -m ai_monetize --menu
```

## Ruta Rapida: Validar una Idea (GRATIS)

```bash
python3 -m ai_monetize --mode A --niche "fitness yoga" --dry-run
```

## Flags Disponibles (v1.3.0)

| Flag | Descripcion |
|------|-------------|
| `--menu` | Menu interactivo |
| `--mode A/B/C/D` | Modo de uso |
| `--niche "texto"` | Nicho a procesar |
| `--client-file` | Path a JSON brief de cliente (Modo D websites) |
| `--audit URL` | Auditar una URL y generar 3 defectos + outreach (Modo D) |
| `--audit-business` | Nombre negocio para audit outreach |
| `--audit-lang` | Idioma audit outreach: es|en |
| `--leads-file CSV` | Batch de leads para websites (Modo D) |
| `--leads-out DIR` | Salida para leads batch |
| `--leads-audit` | Correr audit por lead si hay columna url |
| `--level beginner/intermediate/advanced/expert` | Override nivel |
| `--dry-run` | Solo analisis, 0 gasto |
| `--execute` | Ejecucion real con scaffolding |
| `--validate "texto"` | Green Grid rapido |
| `--analytics [niche]` | Dashboard revenue + tendencias |
| `--accounts` | Portfolio de cuentas |
| `--multi N` | Crear N cuentas batch |
| `--account-add NAME` | Agregar cuenta |
| `--account-rm NAME` | Eliminar cuenta |
| `--serve` | Servidor API (puerto 8000) |
| `--port N` | Puerto personalizado |
| `--host HOST` | Host personalizado |
| `--bridge` | Estado del sistema |

## Flujo Completo Recomendado

```bash
# 1. Validar nicho (GRATIS)
python3 -m ai_monetize --mode A --niche "fitness yoga" --dry-run

# 2. Si GREEN o YELLOW, ejecutar real
python3 -m ai_monetize --mode A --niche "fitness yoga" --execute

# 3. Dashboard analytics
python3 -m ai_monetize --analytics "fitness yoga"

# 4. Modo D (websites): generar bundle para 1 cliente
python3 -m ai_monetize --mode D --niche "plomeria" --execute --client-file /ruta/client_brief.json

# 5. Modo D: audit de prospecto + outreach basado en evidencia
python3 -m ai_monetize --audit "example.com" --audit-business "Lopez Plumbing" --audit-lang en

# 6. Modo D: batch de leads por CSV
python3 -m ai_monetize --mode D --leads-file leads.csv --execute --leads-audit

# 7. Servidor web
python3 -m ai_monetize --serve
```

<!-- End Development By Angel Esquivel (Automation) [AI-MONETIZE 2026] -->
