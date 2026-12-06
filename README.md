# Tienda de Kevin Vega (Tienda SENA v2 con Docker Compose)

Aplicación web multicontenedor compuesta por un frontend en React + Vite servido con Nginx, una API REST en Node.js + Express, una base de datos MySQL 8.4 con volumen persistente y healthcheck, y Adminer como cliente web de administración de la base de datos.

## Requisitos
- Docker y Docker Compose

## Cómo desplegar
1. Clonar el repositorio
2. Copiar `.env.example` a `.env` y completar los valores
3. Ejecutar: `docker compose up -d --build`
4. Abrir `http://localhost:8080` (Tienda) y `http://localhost:8081` (Adminer)

## Servicios y puertos
| Servicio | Imagen | Puerto |
| --- | --- | --- |
| `frontend` | `kevinsvp/web-tienda:3.0` (build `./frontend`) | `8080:80` |
| `backend` | `kevinsvp/api-tienda:3.0` (build `./backend`) | `3000:3000` |
| `db` | `mysql:8.4` | Interno `3306` (sin `-p`) |
| `adminer` | `adminer` | `8081:8080` |

## Imágenes en Docker Hub
- https://hub.docker.com/r/kevinsvp/api-tienda
- https://hub.docker.com/r/kevinsvp/web-tienda

## Autor
Kevin Santiago Vega Perez · Ficha 3407799
