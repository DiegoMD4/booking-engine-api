# Booking Engine API

API del motor de reservas construida con [NestJS](https://nestjs.com) 11 y TypeScript.

## Stack

- **Node.js** `20.19.0` (ver `.nvmrc`)
- **NestJS** 11
- **TypeScript** 5.7 en modo `strict`
- **Swagger / OpenAPI** (`@nestjs/swagger`)
- **@nestjs/config** (carga de variables desde `.env`)
- **Jest** para tests unitarios y e2e
- **ESLint + Prettier**

## Requisitos

- Node.js `>= 20.19.0`
- npm `>= 10`

## Puesta en marcha

```bash
# 1. Instalar dependencias
npm install

# 2. Crear el archivo de variables de entorno
cp .env.example .env

# 3. Arrancar en modo desarrollo (watch)
npm run start:dev
```

La API queda disponible en `http://localhost:3000/api` y la documentación interactiva en
`http://localhost:3000/api/docs`.

## Variables de entorno

Las variables se cargan con `@nestjs/config` desde `.env` (ignorado por Git).
El archivo `.env.example` se versiona como plantilla.

| Variable   | Por defecto   | Descripción                                   |
| ---------- | ------------- | --------------------------------------------- |
| `NODE_ENV` | `development` | Entorno de ejecución                          |
| `PORT`     | `3000`        | Puerto HTTP de la API                         |

## Endpoints

| Método | Ruta   | Descripción                          |
| ------ | ------ | ------------------------------------ |
| GET    | `/api` | Comprueba que la API está en marcha  |

## Scripts

```bash
npm run start        # arranque normal
npm run start:dev    # arranque con watch
npm run start:debug  # arranque con debug + watch
npm run start:prod   # ejecuta la build de producción (dist/)
npm run build        # compila a dist/
npm run lint         # ESLint con autofix
npm run format       # Prettier
npm run test         # tests unitarios
npm run test:watch   # tests en watch
npm run test:cov     # cobertura
npm run test:e2e     # tests e2e
```

## Estructura

```
src/
  app.controller.ts   # controlador raíz (GET /api)
  app.service.ts
  app.module.ts       # módulo raíz
  main.ts             # bootstrap: prefijo global + Swagger
test/                 # tests e2e
```

## Documentación

- [NestJS](https://docs.nestjs.com)
- [Swagger / OpenAPI en NestJS](https://docs.nestjs.com/openapi/introduction)

## Licencia

UNLICENSED.
