# 🧭 ARA 5877 · Cronista · Navegación por las Estrellas

[![CI](https://github.com/allyxzs/ara5877/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5877/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara5877/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara5877/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara5877/)

## Acerca de
Agente local-first y trilingüe de cielo nocturno para **Navegación por las Estrellas** en el rol de **Cronista**. **Función:** Diario de navegación celeste simulada. Registra sesiones, momentos, bocetos y retrospectivas.

- 🧭 Diario de navegación celeste simulada
- 🧭 Navegación por las Estrellas: escribe el momento mientras está fresco
- 🧭 Registra lo que viste y revisa la sesión después
- 🧭 Prepara linterna roja, ropa abrigada y tu lista

## Captura
![ARA 5877 screenshot](docs/screenshot.png)

## Demostración
![ARA 5877 demo](docs/demo.gif)

## Cómo usar
Abre la página en vivo, elige English, Português o Español (la elección se guarda) y usa las herramientas de la página. Tus entradas se guardan automáticamente en este navegador.

## Privacidad, seguridad y límites
Todo funciona localmente: los datos quedan en tu navegador (localStorage), sin cuentas y sin rastreo. Seguridad del cielo: nunca mires directo al Sol; observación solar solo con filtro solar certificado. Herramienta educativa, sin sustituir pronósticos oficiales ni orientación de observatorios.

## Desarrollo
Crystal is the primary language: the tested core lives in `src/ara5877.cr` with specs in `spec/ara5877_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
