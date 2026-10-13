# Arquitectura general

> Grupo <!-- No. --> · Entrega 1 · [Home](Home)

Esta página es el punto de entrada de la arquitectura. Resume la solución y enlaza con las páginas de detalle.

## 1. Vista general

### 1.1 Descripción de la solución
<!-- Qué hace el sistema, estilo arquitectónico elegido (p. ej. monolito modular en capas) y por qué. -->

### 1.2 Actores y contexto
<!-- Administrador, profesor, monitor/asistente graduado, servicio de IA generativa (si aplica). -->

**Diagrama de contexto**

<!-- ![Diagrama de contexto](imagenes/contexto.png) -->

*Propósito, lectura y conclusiones del diagrama:* <!-- -->

### 1.3 Funcionamiento general
<!-- Descripción breve de cómo interactúan los componentes de punta a punta. -->

## 2. Requerimientos que guían la arquitectura

| Tipo | Referencia | Impacto en la arquitectura |
|---|---|---|
| Funcional | <!-- RF-04, RF-05 --> | <!-- --> |
| Regla de negocio | <!-- RN-14 a RN-19 --> | <!-- --> |
| No funcional | <!-- RNF-03, RNF-05, RNF-06 --> | <!-- --> |
| Stack obligatorio | Go, PostgreSQL, Linux, Docker/Compose | Restricción de arquitectura |

## 3. Alcance y exclusiones de la Entrega 1
<!-- Qué no se implementa y cómo la arquitectura lo deja preparado (extensibilidad). -->

## 4. Procesamiento asíncrono
<!-- Si se usa Asynq o procesos batch (reportes con IA): flujo y cola. Si no aplica: indicar que se evaluó y por qué no se usó. -->

## 5. Servicios en la nube
No aplica en la Entrega 1 (despliegue local con Docker Compose). <!-- confirmar -->

## 6. Mapa de documentación de arquitectura

| Página | Qué responde |
|---|---|
| [Modelo de componentes](Arquitectura-Componentes) | ¿Cómo está organizado el backend? |
| [Modelo de despliegue](Arquitectura-Despliegue) | ¿Cómo se ejecuta y se distribuye? |
| [Modelo de datos](Arquitectura-Datos) | ¿Qué se almacena y cómo se relaciona? |
| [Flujos](Arquitectura-Flujos) | ¿Cómo se ejecutan los procesos críticos? |

## 7. Resumen de decisiones arquitectónicas

| ID | Decisión | Página | Alternativas descartadas |
|---|---|---|---|
| D-01 | <!-- --> | [Componentes](Arquitectura-Componentes#decisiones-de-diseño) | <!-- --> |
| D-02 | <!-- --> | [Despliegue](Arquitectura-Despliegue#decisiones-de-diseño) | <!-- --> |
| D-03 | <!-- --> | [Datos](Arquitectura-Datos#decisiones-de-diseño) | <!-- --> |
| D-04 | <!-- --> | [Flujos](Arquitectura-Flujos#decisiones-de-diseño) | <!-- --> |

## 8. Trazabilidad requerimientos → componentes

| Requerimiento / regla | Componente(s) | Página |
|---|---|---|
| <!-- RN-14..19 --> | <!-- Servicio de vinculaciones --> | [Componentes](Arquitectura-Componentes) |
| <!-- RN-29..34 --> | <!-- Servicio de tareas / semanas --> | [Flujos](Arquitectura-Flujos) |
| <!-- RF-01.2, RN-03, RN-04 --> | <!-- Middleware de autorización --> | [Componentes](Arquitectura-Componentes) |

## 9. Hipótesis y restricciones generales
<!-- Supuestos de trabajo aplicables a toda la solución. -->
