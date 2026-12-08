# 01-zoneless-calculator

Calculadora con detección de cambios zoneless y tests.

## Stack

- Angular 19.0.0
- TypeScript 5.6.2
- Tailwind CSS 4.1.11
- daisyUI 5.0.50
- RxJS 7.8.0

## Arquitectura

- Lógica de cálculo en el servicio con signals; componentes solo presentan y emiten pulsaciones.

### Estructura

| Ruta | Contenido |
|---|---|
| `src/app/calculator/components/` | calculator y calculator-button |
| `src/app/calculator/services/` | `calculator.service.ts`: lógica |
| `src/app/calculator/views/` | Vista contenedora |

## Puesta en marcha

```bash
pnpm install
pnpm start
```

## Scripts

| Comando | Ejecuta |
|---|---|
| `pnpm start` | `ng serve` |
| `pnpm run build` | `npm run test && ng build` |
| `pnpm run watch` | `ng build --watch --configuration development` |
| `pnpm test` | `ng test --no-watch --no-progress --browsers=ChromeHeadless` |
| `pnpm run test:coverage` | `ng test --code-coverage` |

## Notas

- `build` ejecuta antes los tests (requiere Chrome headless).
