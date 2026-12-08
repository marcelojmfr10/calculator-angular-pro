# AGENTS.md — 01-zoneless-calculator

Calculadora con detección de cambios zoneless y tests.

## Stack

- Angular 19.0.0
- TypeScript 5.6.2
- Tailwind CSS 4.1.11
- daisyUI 5.0.50
- RxJS 7.8.0

## Comandos

Gestor de paquetes: `pnpm`.

| Comando | Ejecuta |
|---|---|
| `pnpm start` | `ng serve` |
| `pnpm run build` | `npm run test && ng build` |
| `pnpm run watch` | `ng build --watch --configuration development` |
| `pnpm test` | `ng test --no-watch --no-progress --browsers=ChromeHeadless` |
| `pnpm run test:coverage` | `ng test --code-coverage` |

## Estructura

| Ruta | Contenido |
|---|---|
| `src/app/calculator/components/` | calculator y calculator-button |
| `src/app/calculator/services/` | `calculator.service.ts`: lógica |
| `src/app/calculator/views/` | Vista contenedora |

## Arquitectura

- Lógica de cálculo en el servicio con signals; componentes solo presentan y emiten pulsaciones.

## Convenciones

- Componentes standalone (sin NgModules), bootstrap con `bootstrapApplication` y providers en `app.config.ts`.
- Rutas en `app.routes.ts`; una pantalla nueva = página en `pages/` + entrada en rutas.
- Archivos `*.component.ts` con plantilla `.html` separada.
- Cada cambio con su `*.spec.ts` (Karma/Jasmine).
- Tailwind 4 + daisyUI.

## Precauciones

- `build` ejecuta antes los tests (requiere Chrome headless).

Más detalle en [README.md](./README.md).
