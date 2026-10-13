# Modelo de despliegue

> Grupo <!-- No. --> · Entrega 1 · [Arquitectura general](Arquitectura-General)

## 1. Propósito
<!-- Qué infraestructura describe y bajo qué entorno (local con Docker Compose, Linux). -->

## 2. Diagrama de despliegue
  

<img src="https://github.com/user-attachments/assets/e2318882-27e6-4cec-92db-b3e74493f255"
     alt="Modelo entidad-relación" >

*Lectura del diagrama y conclusiones:* <!-- -->

## 3. Servicios

| Servicio | Imagen / Dockerfile | Puerto(s) | Rol | Depende de |
|---|---|---|---|---|
| backend | <!-- --> | <!-- --> | API REST en Go | postgres |
| postgres | <!-- --> | <!-- --> | Persistencia | — |
| nginx | <!-- --> | <!-- --> | Proxy inverso | backend |
| redis / asynq | <!-- --> | <!-- --> | Cola de tareas (si aplica) | — |

## 4. Redes, volúmenes y almacenamiento

| Elemento | Nombre | Uso |
|---|---|---|
| Red | <!-- --> | <!-- --> |
| Volumen | <!-- --> | Datos de PostgreSQL |
| Volumen | <!-- --> | Adjuntos y PDF generados |

## 5. Configuración

### 5.1 Variables de entorno

| Variable | Servicio | Descripción | Ejemplo (sin secretos reales) |
|---|---|---|---|
| <!-- DB_HOST --> | backend | <!-- --> | <!-- --> |

### 5.2 Gestión de secretos
<!-- `.env` no versionado, `.env.example` en el repo. Confirmar que no hay credenciales en el repositorio. -->

## 6. Imágenes y construcción
<!-- Multi-stage build, tamaño de imagen, usuario no root, healthchecks. -->

## 7. Despliegue en la nube
No aplica en la Entrega 1. <!-- confirmar -->

## Decisiones de diseño

### D-0X · <!-- título -->
- **Contexto:** 
- **Alternativas consideradas:** 
- **Justificación y compromisos:** 
- **Hipótesis:** 

<!-- Sugeridas: Nginx como proxy inverso, servicios incluidos en Compose, manejo de variables de entorno, healthchecks y orden de arranque. -->
