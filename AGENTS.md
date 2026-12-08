# AGENTS.md — Angular-Gpt

Frontend de utilidades OpenAI: ortografía, pros/contras (normal y stream), traducción, audio, imágenes y asistente.

## Stack

- Angular 21.2.0
- TypeScript 5.9.2
- Tailwind CSS 4.2.1
- RxJS 7.8.0
- Vitest 4.0.8

## Comandos

Gestor de paquetes: `pnpm`.

| Comando | Ejecuta |
|---|---|
| `pnpm start` | `ng serve` |
| `pnpm run build` | `ng build` |
| `pnpm run watch` | `ng build --watch --configuration development` |
| `pnpm test` | `ng test` |

## Estructura

| Ruta | Contenido |
|---|---|
| `src/app/core/use-cases/` | Llamadas HTTP por caso de uso |
| `src/app/presentation/pages/` | Una página por funcionalidad |
| `src/app/presentation/components/` | Burbujas de chat y cajas de texto |
| `src/app/presentation/layouts/` | Dashboard con sidebar |
| `src/app/presentation/services/` | `openai.service.ts` |
| `src/app/template/` | Plantilla base de chat |

## Arquitectura

- Capas: `presentation` (UI) → `OpenAiService` → `core/use-cases` (fetch al backend) → `interfaces` (respuestas).
- Menú lateral generado desde `data` de cada ruta.

## Convenciones

- Angular 21 standalone: archivos sin sufijo `.component` (`chart-page.ts`, clase `ChartPage`).
- Tests con Vitest (`ng test`), formato con Prettier (`.prettierrc`).
- Rutas en `app.routes.ts`.
- Funcionalidad nueva: use-case + método en servicio + página + ruta con `data` (icon, title, description).
- Tailwind 4, markdown con `ngx-markdown`.

## Precauciones

- Requiere backend `Nest/OpenAI/nest-gpt` en `localhost:3000`.

Más detalle en [README.md](./README.md).
