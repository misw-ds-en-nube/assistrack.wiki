# Modelo de componentes

> Grupo <!-- No. --> · Entrega 1 · [Arquitectura general](Arquitectura-General)

## 1. Propósito
<!-- Qué muestra esta vista y qué pregunta responde. -->

## 2. Diagrama de componentes

<!-- ![Diagrama de componentes](imagenes/componentes.png) -->

 

<img src="https://github.com/user-attachments/assets/171b9378-ba5b-4ab6-9830-dc3fccb217df"
     alt="Modelo entidad-relación" >


*Lectura del diagrama y conclusiones:* <!-- -->

## 3. Estructura del backend

### 3.1 Capas
<!-- Handlers/controladores, servicios (casos de uso), repositorios, dominio. Responsabilidad de cada una. -->

### 3.2 Estructura de directorios

```text
<!-- árbol de carpetas del backend -->
```

## 4. Descripción de componentes

| Componente | Responsabilidad | Depende de | Reglas / requerimientos que implementa |
|---|---|---|---|
| Autenticación | <!-- --> | <!-- --> | <!-- RF-01 --> |
| Usuarios y roles | <!-- --> | <!-- --> | <!-- RF-02 --> |
| Períodos académicos | <!-- --> | <!-- --> | <!-- RF-03.2 --> |
| Cursos y proyectos | <!-- --> | <!-- --> | <!-- RF-03 --> |
| Vinculaciones | <!-- --> | <!-- --> | <!-- RF-04, RF-05 --> |
| Tareas y semanas | <!-- --> | <!-- --> | <!-- RF-06, RF-07, RF-08 --> |
| Reportes PDF / IA | <!-- --> | <!-- --> | <!-- RF-14 --> |
| Middleware de autorización | <!-- --> | <!-- --> | <!-- RF-12 --> |

## 5. Interacciones y dependencias
<!-- Cómo se comunican los componentes; dirección de las dependencias. -->

## 6. Seguridad
<!-- Autenticación local, manejo de contraseñas, token/sesión, autorización por rol y por vinculación. -->

## Decisiones de diseño

### D-01 · <!-- título -->
- **Contexto:** <!-- requerimiento o regla que la motiva -->
- **Alternativas consideradas:** <!-- -->
- **Justificación y compromisos:** <!-- -->
- **Hipótesis:** <!-- si aplica -->

### D-02 · <!-- título -->
- **Contexto:** 
- **Alternativas consideradas:** 
- **Justificación y compromisos:** 
- **Hipótesis:** 

<!-- Sugeridas: arquitectura en capas, Gin vs Echo, ubicación de validaciones de horas, middleware de roles. -->
