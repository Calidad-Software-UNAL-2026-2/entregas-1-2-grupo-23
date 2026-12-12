# Mapa de Procesos y Modelo de Ciclo de Vida – SurgicalSim

> Generado con el workflow paralelo. Tramo común inicial (necesidades, requisitos,
> arquitectura); luego dos ramas simultáneas, **A: contenido clínico y 3D** (3 procesos)
> y **B: software** (2 procesos); al final, Integración une ambas ramas y el flujo
> sigue en secuencia hasta Transición. Solo se representan los procesos clave;
> los estratégicos y de apoyo se caracterizan en la wiki, página `03a-Mapa-Procesos-Caracterizacion`.
> El modelo de ciclo de vida se define en la wiki, página `04c-Modelo-Ciclo-Vida`.

## Proceso: Definición de necesidades y requisitos de los interesados (6.4.2)

- **Entradas:** Modelo verbal (RFP); extensión del modelo verbal (complicaciones intraoperatorias, Paso 1); decisiones de la reunión del equipo sobre actores y necesidades.
- **Actividades:** Identificar a los interesados; definir sus necesidades; desarrollar el concepto de operación (cómo se usará el simulador en la formación); transformar las necesidades en requisitos de los interesados; analizarlos.
- **Salidas:** Actores, incluido el experto clínico validador que surge de la extensión (wiki: `02b-Actores`); necesidades de negocio (wiki: `02c-Necesidades-Negocio`); necesidades de los interesados (wiki: `02d-Necesidades-Interesados`).
- **Recursos:** BABOK v3; equipo de la consultora; grupo multidisciplinario del cliente (médicos y educadores).

## Proceso: Definición de requisitos de sistema/software (6.4.3)

- **Entradas:** Necesidades y requisitos de los interesados (proceso anterior).
- **Actividades:** Definir requisitos funcionales por módulo y no funcionales con métrica; definir requisitos de interfaz; analizar los requisitos (consistencia, viabilidad, verificabilidad); gestionarlos y establecer la línea base.
- **Salidas:** Línea base de requisitos: módulos MOD-01 a MOD-07 más MOD-00 Transversal, RF-01 a RF-33, RNF-01 a RNF-12 (Issues y vista *Registro de Requisitos*); requisitos de interfaz RI-01 a RI-05 (wiki: `02e-Requisitos-Interfaz`).
- **Recursos:** BABOK v3; ISO/IEC 25010; formularios de Issues de GitHub.

## Proceso: Definición de la arquitectura (6.4.4)

- **Entradas:** Línea base de requisitos; requisitos de desempeño (RNF-04 a RNF-06) y de escalabilidad (RNF-08); visores de referencia.
- **Actividades:** Preparar la definición de la arquitectura; desarrollar los puntos de vista (cliente VR, plataforma de gestión, contenido); modelar las arquitecturas candidatas; relacionar la arquitectura con el diseño; evaluar las candidatas y elegir una.
- **Salidas:** Documento de arquitectura (componentes: cliente VR en Unity, servicios de la plataforma, base de datos); contrato de contenido (formato de procedimientos y escenarios, presupuesto de polígonos y texturas por escena para sostener 72 FPS); interfaces externas definidas: visores y controladores VR (RI-01), Unity y herramientas 3D (RI-02), autenticación institucional (RI-03), base de datos de usuarios, sesiones y resultados (RI-04) y repositorio de protocolos clínicos (RI-05).
- **Recursos:** Unity; especificaciones de los visores de referencia; arquitecto de software.

## Rama A — Contenido clínico y 3D

### Proceso: Diseño clínico de procedimientos y complicaciones (6.4.5, aplicado al contenido)

- **Entradas:** Contrato de contenido (arquitectura); RF de catálogo, simulación, complicaciones y evaluación (MOD-02 a MOD-05); protocolos clínicos de referencia (RI-05).
- **Actividades:** Preparar el diseño de cada procedimiento; definir los pasos, decisiones, errores posibles (los que disparan avisos, RF-25) y métricas específicas de cada uno de los cinco procedimientos (RF-21), con sus umbrales iniciales de aprobación (RF-22); diseñar los escenarios de complicación (hemorragia, paro cardíaco, reacción adversa, RF-16) con su respuesta ante cada decisión del estudiante (RF-17) y su frecuencia según el nivel de experiencia (básico, clínico, interno, residente; RF-03 y RF-15); gestionar el diseño.
- **Salidas:** Guiones clínicos de los 5 procedimientos; especificación de escenarios de complicación; lista de assets 3D requeridos.
- **Recursos:** Médicos especialistas del grupo multidisciplinario; diseñador instruccional; protocolos clínicos.

### Proceso: Producción de contenido 3D (6.4.7, aplicado al contenido)

- **Entradas:** Guiones clínicos y lista de assets (proceso anterior); presupuesto de polígonos y texturas (contrato de contenido).
- **Actividades:** Preparar la producción; modelar el quirófano, la anatomía y el instrumental; animar las respuestas fisiológicas y las complicaciones; optimizar los assets para el presupuesto de desempeño; empaquetar cada procedimiento en el formato del contrato de contenido.
- **Salidas:** Paquetes de contenido por procedimiento (modelos, texturas, animaciones, escenarios), versionados.
- **Recursos:** Herramientas de modelado 3D (p. ej. Blender); modeladores 3D; referencias anatómicas.

### Proceso: Validación clínica del contenido (6.4.11, aplicado al contenido)

- **Entradas:** Paquetes de contenido (proceso anterior); protocolos clínicos; criterios de aprobación.
- **Actividades:** Preparar la validación (criterios y casos de prueba clínicos); ejecutar la revisión con médicos especialistas, con las mismas reglas que tendrá el sistema (RF-19): cada rechazo lleva comentario obligatorio, cada aprobación registra validador y fecha, y un escenario modificado vuelve a quedar pendiente; gestionar los resultados (aprobar o devolver al diseño clínico).
- **Salidas:** Contenido clínicamente aprobado (versión congelada en configuración); actas de aprobación; observaciones para corrección.
- **Recursos:** Médicos especialistas validadores; visor de referencia; casos de prueba clínicos.

## Rama B — Software

### Proceso: Diseño del software (6.4.5, aplicado al software)

- **Entradas:** Documento de arquitectura y contrato de contenido; RF-01 a RF-33; RNF.
- **Actividades:** Preparar el diseño; diseñar cada elemento (motor de simulación, interacción con controladores, motor de complicaciones, cálculo de métricas, retroalimentación, plataforma de usuarios, grupos y contenido, base de datos); evaluar alternativas (construir o reutilizar componentes de Unity); gestionar el diseño.
- **Salidas:** Especificación de diseño por módulo; modelo de datos; diseño de interfaces de usuario (cliente VR y panel web).
- **Recursos:** Unity; herramientas de modelado UML; desarrolladores senior.

### Proceso: Construcción del software (6.4.7, aplicado al software)

- **Entradas:** Especificación de diseño (proceso anterior); contenido de prueba en el formato del contrato de contenido.
- **Actividades:** Preparar la implementación (entornos, estándares de código); implementar los módulos MOD-01 a MOD-07 y las pruebas unitarias; gestionar los resultados (registro de defectos y versiones).
- **Salidas:** Cliente VR compilado para los visores de referencia; plataforma de gestión desplegada en pruebas; pruebas unitarias.
- **Recursos:** Unity y SDK de los visores; lenguaje y *framework* del backend; repositorio Git; integración continua.

## Proceso: Integración (6.4.8)

- **Entradas:** Contenido clínicamente aprobado (rama A); cliente VR y plataforma (rama B).
- **Actividades:** Preparar la integración (orden y procedimientos); integrar procedimiento por procedimiento; revisar las interfaces entre contenido, motor y plataforma; gestionar los resultados y anomalías.
- **Salidas:** Sistema integrado con los 5 procedimientos y sus complicaciones; registro de anomalías de integración.
- **Recursos:** Entorno de pruebas; visores de referencia; equipos de ambas ramas.

## Proceso: Verificación (6.4.9)

- **Entradas:** Sistema integrado; línea base de requisitos; métricas y umbrales.
- **Actividades:** Preparar la verificación (plan y casos de prueba por RF y RNF); ejecutar las pruebas (funcionales, ≥ 72 FPS, carga < 5 s y ≤ 2 s, límite de 2 h, disponibilidad ≥ 95 %, seguridad y privacidad); gestionar los resultados (defectos devueltos a construcción o producción de contenido).
- **Salidas:** Informe de verificación; matriz de trazabilidad requisito–prueba; defectos corregidos.
- **Recursos:** Visores de referencia; herramientas de *profiling*; equipo de pruebas.

## Proceso: Validación con usuarios (6.4.11)

- **Entradas:** Sistema verificado; necesidades de los interesados; criterios de validación.
- **Actividades:** Preparar la validación (grupo piloto de estudiantes, instructores y administradores); ejecutar sesiones piloto y aplicar el cuestionario SUS; gestionar los resultados (ajustes de usabilidad).
- **Salidas:** Informe de validación con puntaje SUS; ajustes aprobados; aceptación del cliente.
- **Recursos:** Grupo piloto de la Universidad; visores; cuestionario SUS.

## Proceso: Transición (6.4.10)

- **Entradas:** Sistema validado y aceptado; plan de despliegue.
- **Actividades:** Preparar la transición (sitio, visores y servidores); instalar la plataforma y el cliente VR; cargar las cuentas iniciales; capacitar a administradores e instructores; entregar manuales y el plan de mantenimiento; gestionar los resultados de la transición.
- **Salidas:** SurgicalSim en producción; usuarios capacitados; manuales; plan de mantenimiento (RNF-11); acta de entrega final.
- **Recursos:** Infraestructura de la universidad; equipo de la consultora; material de capacitación.

