# USTP CI/CD Tetris

[![build](https://github.com/Marotas/ustp-cicd-ws2026/actions/workflows/build.yml/badge.svg?branch=main&event=push)](https://github.com/Marotas/ustp-cicd-ws2026/actions/workflows/build.yml)
[![publish](https://github.com/Marotas/ustp-cicd-ws2026/actions/workflows/publish.yml/badge.svg)](https://github.com/Marotas/ustp-cicd-ws2026/actions/workflows/publish.yml)
[![release](https://github.com/Marotas/ustp-cicd-ws2026/actions/workflows/release.yml/badge.svg)](https://github.com/Marotas/ustp-cicd-ws2026/actions/workflows/release.yml)
[![coverage](https://codecov.io/gh/Marotas/ustp-cicd-ws2026/branch/main/graph/badge.svg)](https://codecov.io/gh/Marotas/ustp-cicd-ws2026)
[![spellcheck](https://github.com/Marotas/ustp-cicd-ws2026/actions/workflows/spellcheck.yml/badge.svg)](https://github.com/Marotas/ustp-cicd-ws2026/actions/workflows/spellcheck.yml)

A Tetris web game built with TypeScript and Vite, used for the USTP CI/CD practical assignment.

**Play it here:** https://marotas.github.io/ustp-cicd-ws2026/

## Prerequisites

- Node.js 22 or newer
- npm

## Build locally

    npm ci
    npm run build

The ready-to-use web application is written to the `dist` folder.
To try it out, run `npx serve dist` and open the address it prints.

## Run the tests

    npm test

Test results are written to `test-results`, coverage reports to `coverage`.
