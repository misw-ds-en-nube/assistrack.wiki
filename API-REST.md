# API REST

> Grupo <!-- No. --> · Entrega 1 · [Home](Home)

## 1. Convenciones generales

| Aspecto | Definición |
|---|---|
| Base URL | <!-- --> |
| Autenticación | <!-- JWT / sesión; cabecera --> |
| Formato | JSON |
| Códigos HTTP usados | <!-- 200, 201, 400, 401, 403, 404, 409, 422 --> |
| Formato de error | <!-- ejemplo --> |
| Paginación | <!-- si aplica --> |

Documentación interactiva: <!-- enlace a Swagger/OpenAPI si existe -->

## 2. Endpoints por módulo

### 2.1 Autenticación

| Método | Ruta | Roles | Descripción | Reglas |
|---|---|---|---|---|
| POST | <!-- /auth/login --> | Público | <!-- --> | RF-01.1 |

### 2.2 Usuarios (administrador)

| Método | Ruta | Roles | Descripción | Reglas |
|---|---|---|---|---|
| <!-- --> | <!-- --> | <!-- --> | <!-- --> | RF-02 |

### 2.3 Períodos académicos

| Método | Ruta | Roles | Descripción | Reglas |
|---|---|---|---|---|
| <!-- --> | <!-- --> | <!-- --> | <!-- --> | RF-03.2 |

### 2.4 Cursos y proyectos

| Método | Ruta | Roles | Descripción | Reglas |
|---|---|---|---|---|
| <!-- --> | <!-- --> | <!-- --> | <!-- --> | RF-03, RN-06 a RN-09 |

### 2.5 Vinculaciones

| Método | Ruta | Roles | Descripción | Reglas |
|---|---|---|---|---|
| <!-- --> | <!-- --> | <!-- --> | <!-- --> | RF-04, RF-05, RN-10 a RN-19 |

### 2.6 Tareas

| Método | Ruta | Roles | Descripción | Reglas |
|---|---|---|---|---|
| <!-- --> | <!-- --> | <!-- --> | <!-- --> | RF-06, RF-07, RF-08 |

### 2.7 Consultas del profesor

| Método | Ruta | Roles | Descripción | Reglas |
|---|---|---|---|---|
| <!-- --> | <!-- --> | <!-- --> | <!-- --> | RF-10, RF-12 |

### 2.8 Reportes PDF
<!-- Si se implementa en esta entrega. -->

## 3. Ejemplos de flujos críticos

### 3.1 Crear vinculación
**Request**
```json
{}
```
**Response exitosa**
```json
{}
```
**Response con violación de regla (RN-17)**
```json
{}
```

### 3.2 Crear tarea
**Request**
```json
{}
```
**Response**
```json
{}
```
