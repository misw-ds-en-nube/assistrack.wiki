# Modelo de dominio

> Grupo <!-- No. --> · Entrega 1 · [Home](Home)


## 1. Propósito y alcance del modelo de dominio

### 1.1. Propósito

El modelo de dominio tiene como propósito representar los conceptos, relaciones y reglas de negocio que rigen el seguimiento semanal de las actividades realizadas por monitores y asistentes graduados en cursos y proyectos académicos.

Este modelo busca establecer una comprensión común del problema y servir como base para el diseño e implementación del backend, identificando los elementos fundamentales del sistema, sus responsabilidades y las restricciones que deben cumplirse para garantizar la consistencia de la información.

A diferencia del modelo de datos, que define cómo se organiza y almacena la información en la base de datos, el modelo de dominio se enfoca en representar los conceptos del negocio, sus comportamientos y las reglas que determinan cómo interactúan.

### 1.2. Alcance

El modelo de dominio comprende los siguientes aspectos:

- **Usuarios y roles:** identificación de los actores del sistema y sus responsabilidades, considerando que una persona puede desempeñar diferentes roles.
- **Períodos académicos:** definición de los períodos que regulan la creación de cursos y proyectos.
- **Cursos y proyectos:** representación de los espacios académicos supervisados por los profesores.
- **Vinculaciones:** asociación de monitores y asistentes graduados a cursos o proyectos, incluyendo el rol desempeñado y las horas semanales contratadas.
- **Seguimiento semanal:** registro de las tareas realizadas, el tiempo invertido, los estados de las actividades y su asociación con una semana operativa.
- **Reglas de negocio:** restricciones relacionadas con las horas contratadas, la cantidad de monitorías, la combinación de roles y las condiciones temporales de los registros.
- **Reportes semanales:** representación de los reportes individuales generados mediante inteligencia artificial a partir de las actividades registradas.

Para la primera entrega, el modelo se concentra en los conceptos y comportamientos necesarios para la implementación del backend, conforme a las restricciones de alcance definidas en la documentación del proyecto.

Quedan fuera del alcance funcional de esta entrega la detección automática de ausencia de reporte, las notificaciones internas, los procesos formales de revisión, aprobación o rechazo de tareas, el restablecimiento de contraseñas por parte del administrador y la desactivación de usuarios. Tampoco se requiere implementar el frontend.

Estas exclusiones corresponden al alcance de implementación de la primera entrega y no necesariamente al alcance futuro del sistema.



## 2. Glosario del dominio

| Término | Definición |
|---|---|
| Usuario | Persona registrada en el sistema que puede acceder a las funcionalidades e información correspondientes a sus roles asignados. |
| Rol | Función que desempeña un usuario en el sistema o dentro de una vinculación académica. Los roles contemplados son administrador, profesor, monitor y asistente graduado. |
| Período académico | Intervalo de tiempo definido por la institución, identificado mediante un código, fechas de inicio y cierre, y un estado que determina si está habilitado para la creación de cursos y proyectos. |
| Espacio académico | Curso o proyecto registrado en la plataforma, asociado a un período académico y bajo la responsabilidad de un profesor. |
| Vinculación | Asociación entre un usuario y un espacio académico que establece el rol desempeñado, las horas semanales contratadas y el profesor responsable. |
| Horas contratadas | Cantidad de horas semanales asignadas a una persona en una vinculación. No pueden modificarse después de su creación, excepto mediante una rectificación administrativa autorizada. |
| Tarea | Registro de una actividad realizada por un monitor o asistente graduado, asociado a una vinculación y a una semana específica. Incluye título, descripción, estado, horas invertidas y observaciones. Puede incluir archivos adjuntos. |
| Estado de tarea | Condición de una tarea registrada. Los valores permitidos son abierto, en desarrollo y finalizado. |
| Semana operativa | Unidad temporal utilizada para el seguimiento de actividades. Comienza el lunes y termina el domingo. |
| Reporte tardío | Registro de una actividad correspondiente a una semana ya cerrada. Se identifica automáticamente como tardío y no puede modificarse después de su creación. |
| Reporte PDF | Documento individual generado mediante inteligencia artificial a partir de las actividades, descripciones, observaciones y horas reportadas por un monitor o asistente graduado durante una semana determinada. |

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
