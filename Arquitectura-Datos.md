# Modelo de datos

> Grupo <!-- No. --> · Entrega 1 · [Arquitectura general](Arquitectura-General)

## 1. Propósito
<!-- Qué se almacena y por qué se modela así. -->

## 2. Diagrama entidad-relación

 
<img width="2642" height="1231" alt="diagramas-entrega-1-Modelo entidad-relación drawio" src="https://github.com/user-attachments/assets/f88a7e55-a28c-4642-873c-e14a31dd9a6a" />

*Lectura del diagrama y conclusiones:* <!-- -->

## 3. Entidades

| Entidad | Descripción | Reglas relacionadas |
|---|---|---|
| usuario | <!-- --> | <!-- RF-01, RN-01 --> |
| rol / usuario_rol | <!-- --> | <!-- RN-01 --> |
| periodo_academico | <!-- --> | <!-- RF-03.2, RN-07 --> |
| curso_proyecto | <!-- --> | <!-- RN-06 a RN-09 --> |
| vinculacion | <!-- --> | <!-- RN-10 a RN-19 --> |
| tarea | <!-- --> | <!-- RN-20 a RN-34 --> |
| adjunto | <!-- --> | <!-- RN-23 --> |
| reporte_pdf | <!-- --> | <!-- RN-41 a RN-46 --> |

### 3.1 Detalle por entidad

#### <!-- nombre_entidad -->

| Columna | Tipo | Nulo | Restricciones | Descripción |
|---|---|---|---|---|
| id | <!-- --> | No | PK | <!-- --> |

## 4. Relaciones y cardinalidades
<!-- Ej.: un usuario tiene N vinculaciones; una vinculación tiene N tareas. -->

## 5. Restricciones de integridad

| Restricción | Dónde se aplica (BD / código) | Regla |
|---|---|---|
| <!-- Estados válidos de tarea --> | <!-- CHECK / enum --> | RN-27, RN-28 |
| <!-- Horas contratadas inmutables --> | <!-- servicio --> | RN-12 |
| <!-- Horas enteras --> | <!-- CHECK --> | RN-24 |

## 6. Almacenamiento de archivos
<!-- Adjuntos y PDF: sistema de archivos vs. BD, rutas, metadatos. -->

## 7. Migraciones y datos semilla
<!-- Herramienta de migraciones, usuario administrador inicial. -->

## Decisiones de diseño

### D-0X · <!-- título -->
- **Contexto:** 
- **Alternativas consideradas:** 
- **Justificación y compromisos:** 
- **Hipótesis:** 

<!-- Sugeridas: modelado de vinculaciones, restricciones en BD vs. en código, almacenamiento de PDF y adjuntos, semana como valor derivado vs. entidad. -->
