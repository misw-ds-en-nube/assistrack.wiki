# Modelo de dominio

> Grupo <!-- No. --> · Entrega 1 · [Home](Home)

## 1. Propósito
<!-- Qué representa el dominio del problema (seguimiento semanal de monitores y asistentes graduados) y en qué se diferencia del [modelo de datos](Arquitectura-Datos): aquí se modelan conceptos y reglas, no tablas. -->

## 2. Glosario del dominio

| Término | Definición |
|---|---|
| Usuario | <!-- --> |
| Rol | <!-- administrador, profesor, monitor, asistente graduado --> |
| Período académico | <!-- --> |
| Curso / Proyecto | <!-- espacio académico --> |
| Vinculación | <!-- persona + espacio + rol + horas contratadas --> |
| Tarea | <!-- --> |
| Semana operativa | <!-- lunes a domingo --> |
| Reporte tardío | <!-- --> |
| Reporte PDF | <!-- --> |

## 3. Diagrama del modelo de dominio 
   
<img src="https://github.com/user-attachments/assets/52e678c0-ec2b-439e-a389-4df76581c815"
     alt="Modelo entidad-relación" >

*Lectura del diagrama y conclusiones:* <!-- -->

## 4. Entidades y objetos de valor

### 4.1 Entidades

| Entidad | Identidad | Atributos clave | Responsabilidad |
|---|---|---|---|
| Usuario | <!-- --> | <!-- --> | <!-- --> |
| PeriodoAcademico | <!-- --> | <!-- --> | <!-- --> |
| EspacioAcademico (Curso/Proyecto) | <!-- --> | <!-- --> | <!-- --> |
| Vinculacion | <!-- --> | <!-- --> | <!-- --> |
| Tarea | <!-- --> | <!-- --> | <!-- --> |
| ReportePDF | <!-- --> | <!-- --> | <!-- --> |

### 4.2 Objetos de valor y enumeraciones

| Elemento | Valores / forma | Reglas |
|---|---|---|
| Rol | <!-- --> | RN-01 |
| TipoEspacio | curso, proyecto | RN-06 |
| EstadoEspacio | activo, cerrado | RN-08 |
| EstadoTarea | abierto, en desarrollo, finalizado | RN-27, RN-28 |
| Semana | <!-- inicio lunes, fin domingo --> | RN-29 |
| HorasContratadas | <!-- entero positivo, inmutable --> | RN-12 |

## 5. Relaciones y cardinalidades

| Relación | Cardinalidad | Observaciones |
|---|---|---|
| Usuario — Rol | <!-- N:M --> | RN-01 |
| Usuario — Vinculacion | <!-- 1:N --> | RN-02 |
| EspacioAcademico — Vinculacion | <!-- 1:N --> | <!-- --> |
| Vinculacion — Tarea | <!-- 1:N --> | RN-21 |
| PeriodoAcademico — EspacioAcademico | <!-- 1:N --> | RF-03.2 |

## 6. Agregados y límites de consistencia

| Agregado | Raíz | Contiene | Invariantes que protege |
|---|---|---|---|
| <!-- Vinculaciones de una persona --> | <!-- --> | <!-- --> | <!-- RN-14 a RN-19 --> |
| <!-- Tarea semanal --> | <!-- --> | <!-- --> | <!-- RN-32, RN-33 --> |

## 7. Reglas e invariantes del dominio

| Invariante | Entidad responsable | Regla | Tipo de validación |
|---|---|---|---|
| Máx. 22 h como asistente graduado | <!-- --> | RN-14 | Bloqueante |
| Máx. 3 monitorías y 12 h | <!-- --> | RN-15, RN-16 | Bloqueante |
| Monitoría ≤ 40 % (redondeo hacia arriba) | <!-- --> | RN-17, RN-18 | Bloqueante |
| Horas contratadas inmutables | <!-- --> | RN-12 | Bloqueante |
| Tarea tardía no editable | <!-- --> | RN-32, RN-33 | Bloqueante |
| Espacio cerrado en solo consulta | <!-- --> | RN-09 | Bloqueante |

## 8. Estados y transiciones

### 8.1 Estado de la tarea
<!-- Diagrama de estados: abierto → en desarrollo → finalizado; transiciones permitidas. -->

### 8.2 Estado del espacio académico
<!-- activo → cerrado. -->

### 8.3 Condición temporal del registro
<!-- semana activa vs. semana cerrada → reporte tardío. -->

## 9. Servicios de dominio
<!-- Lógica que no pertenece a una sola entidad: validación de carga horaria, cálculo de semana, etc. -->

## 10. Correspondencia con el código

| Concepto del dominio | Paquete / archivo | Prueba |
|---|---|---|
| <!-- --> | <!-- --> | <!-- --> |

## Decisiones de diseño

### D-0X · <!-- título -->
- **Contexto:** 
- **Alternativas consideradas:** 
- **Justificación y compromisos:** 
- **Hipótesis:** 

<!-- Sugeridas: persona vs. vinculación como eje del modelo, semana como valor derivado vs. entidad, dónde viven los invariantes de horas. -->
