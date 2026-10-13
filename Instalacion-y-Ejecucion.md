# Instalación y ejecución

> Grupo <!-- No. --> · Entrega 1 · [Home](Home)

Esta guía debe permitir levantar y revisar el sistema siguiendo solo estos pasos.

## 1. Requisitos

| Herramienta | Versión mínima |
|---|---|
| Linux | <!-- --> |
| Docker | <!-- --> |
| Docker Compose | <!-- --> |
| Git | <!-- --> |

## 2. Obtener el código

```bash
git clone <!-- URL -->
cd <!-- carpeta -->
git checkout entrega-1
```

## 3. Configuración

```bash
cp .env.example .env
```

| Variable | Descripción | Valor por defecto / ejemplo |
|---|---|---|
| <!-- --> | <!-- --> | <!-- --> |

> No incluir credenciales reales en el repositorio.

## 4. Levantar el sistema

```bash
docker compose up --build
```

Servicios y puertos expuestos: <!-- -->

## 5. Migraciones y datos iniciales
<!-- Cómo se aplican las migraciones y cómo se crea el usuario administrador inicial. -->

## 6. Verificación

```bash
# ejemplo de health check
curl http://localhost:<!-- puerto -->/<!-- health -->
```

## 7. Ejecutar pruebas

```bash
<!-- comando de pruebas unitarias -->
```

## 8. Detener y limpiar

```bash
docker compose down -v
```

## 9. Problemas comunes

| Síntoma | Causa probable | Solución |
|---|---|---|
| <!-- --> | <!-- --> | <!-- --> |
