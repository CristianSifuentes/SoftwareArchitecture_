# SoftwareArchitecture_

Repositorio para aprender Arquitectura de Software. Notas personales por clase.

## Tabla de contenido

- **[Contexto](#contexto)**
  - [1. Decisiones de arquitectura de software y sus consecuencias reales](#1-decisiones-de-arquitectura-de-software-y-sus-consecuencias-reales)
  - [2. IA en arquitectura: herramienta o amenaza](#2-ia-en-arquitectura-herramienta-o-amenaza)
  - [3. Qué hace un arquitecto de software](#3-qué-hace-un-arquitecto-de-software)
  - [4. Problemas esenciales vs incidentales en arquitectura de software](#4-problemas-esenciales-vs-incidentales-en-arquitectura-de-software)
  - [5. Malas prácticas de arquitectura y cómo evitarlas](#5-malas-prácticas-de-arquitectura-y-cómo-evitarlas)
  - [6. Espacio de problema vs solución en arquitectura](#6-espacio-de-problema-vs-solución-en-arquitectura)
- **[Frugalidad](#frugalidad)**
  - [7. Requisitos funcionales y no funcionales en arquitectura de software](#7-requisitos-funcionales-y-no-funcionales-en-arquitectura-de-software)
  - [8. Costo total de operación en arquitecturas modernas](#8-costo-total-de-operación-en-arquitecturas-modernas)
  - [9. Alineación de arquitectura de software con estrategia empresarial](#9-alineación-de-arquitectura-de-software-con-estrategia-empresarial)
  - [10. Mindset del arquitecto que abraza el cambio](#10-mindset-del-arquitecto-que-abraza-el-cambio)
- **[Estructura del Software](#estructura-del-software)**
  - [11. Cómo elegir un estilo arquitectónico sin fallar](#11-cómo-elegir-un-estilo-arquitectónico-sin-fallar)
  - [12. Arquitectura cliente servidor: fundamentos y comunicación por capas](#12-arquitectura-cliente-servidor-fundamentos-y-comunicación-por-capas)
  - [13. Qué son las arquitecturas monolíticas y sus ventajas y desventajas](#13-qué-son-las-arquitecturas-monolíticas-y-sus-ventajas-y-desventajas)
  - [14. Arquitecturas orientadas a servicios: contratos y especificaciones](#14-arquitecturas-orientadas-a-servicios-contratos-y-especificaciones)
  - [15. Cómo funcionan los eventos en sistemas distribuidos](#15-cómo-funcionan-los-eventos-en-sistemas-distribuidos)
  - [16. Costos ocultos de los microservicios](#16-costos-ocultos-de-los-microservicios)
- **[Diseño del Software](#diseño-del-software)**
  - [17. Paradigmas y principios SOLID explicados](#17-paradigmas-y-principios-solid-explicados)
  - [18. Qué hace limpia a una arquitectura de software](#18-qué-hace-limpia-a-una-arquitectura-de-software)
  - [19. Patrones de software para arquitectos](#19-patrones-de-software-para-arquitectos)
- **[Proyecto](#proyecto)**
  - [20. Arquitectura MVP: de Telegram a Remarkable](#20-arquitectura-mvp-de-telegram-a-remarkable)
  - [21. Evolucionar un MVP sin rearquitectar desde cero](#21-evolucionar-un-mvp-sin-rearquitectar-desde-cero)
  - [22. Evolución del software personal hacia el modelo empresarial](#22-evolución-del-software-personal-hacia-el-modelo-empresarial)
- **[Epílogo](#epílogo)**
  - [23. Preguntas clave que todo arquitecto de software usa](#23-preguntas-clave-que-todo-arquitecto-de-software-usa)
  - [24. Consejos para desarrollar carrera como arquitecto de software](#24-consejos-para-desarrollar-carrera-como-arquitecto-de-software)

---

## Contexto

### 1. Decisiones de arquitectura de software y sus consecuencias reales

> _Mis notas:_

**Idea clave:** muchas veces alguien prioriza el **costo** por encima de la **seguridad** y el **criterio técnico**, y esa decisión tiene consecuencias reales.

**El trabajo del arquitecto**
- Abstraer la complejidad.
- Negociar los supuestos con los *stakeholders*.
- Diseñar para que el sistema **no falle cuando más importa**.

**`ARCHITECTURE.md`**

Archivo en la raíz del repo que cualquier persona debe leer para entender cómo está estructurado el proyecto. Debe incluir:

1. Propósito del proyecto
2. Mapa de los módulos
3. Los conceptos más importantes, con nombre
4. Diagrama
5. Riesgos

> 💡 Los detalles de implementación se dejan en el código, no en este documento.

### 2. IA en arquitectura: herramienta o amenaza

> _Mis notas:_

**Idea clave:** la inteligencia artificial es una **herramienta**. La arquitectura de software es una **meta-herramienta**: nos da acceso a otras herramientas para hacer mejor nuestro trabajo.

**Modelo de difusión de la innovación (Rogers)**

| # | Grupo | Cómo adopta la tecnología |
|---|---|---|
| 1 | Innovadores | La adoptan aunque no esté completamente probada |
| 2 | Visionarios | Entienden la tecnología y la usan para resolver problemas que hoy no tienen solución rápida |
| — | **El abismo** (*chasm*) | Punto de **masa crítica**: si no hay suficiente gente usándola, la tecnología desaparece o es sustituida por otra |
| 3 | Pragmáticos | Usan lo que ya está probado para los problemas que tienen |
| 4 | Conservadores | La usan cuando alguien más ya la está usando |
| 5 | Escépticos | Dudan de lo nuevo o esperan a que haya regulación |

> 📝 El "vacío" no es un grupo de personas: es la brecha entre visionarios y pragmáticos (Geoffrey Moore, *Crossing the Chasm*). Por eso son 5 grupos.

**Cómo cambia el desarrollo de software con la IA**
- Los ciclos se están acortando.
- Se requiere mayor atención al detalle.
- Nuevos patrones de desarrollo: formas estándar de incrustar IA.
- Nuevos centros de costos.
- ¿Nuevos estándares de calidad?
  - **Más bajos:** se genera mucho código sin revisar.
  - **Más altos:** queda más tiempo para revisar a detalle lo que se va a hacer.

**Conclusión:** la única salida es la **adaptación**: ser grandes arquitectos. *Los grandes diseños surgen de grandes diseñadores.*

**Definición de arquitectura**

> "La estructura del sistema, compuesta por elementos de software, sus propiedades visibles y sus relaciones."

El software es solo **un componente** de los sistemas. Las diferencias entre lo que hace la IA y lo que hace un arquitecto no son menores:

| Lo que hace la IA en un sistema | Lo que hace el arquitecto |
|---|---|
| Código | Estructuras |
| Software (a veces) | Propiedades |
| | Relaciones |
| | Comunicaciones |
| | Estrategia |
| | Código |

### 3. Qué hace un arquitecto de software

> _Mis notas:_

**4 tipos de tareas**

| Tarea | En qué consiste |
|---|---|
| **Entender** | El software como sistema |
| **Diseñar** | Abstracciones, políticas y secuencias |
| **Convencer** | Involucrar sistemáticamente a los actores |
| **Intervenir** | Codificar, programar, desarrollar, solucionar |

> 💡 No se puede ser arquitecto de software sin saber programar, pero **no hace falta ser el mejor programador**.


### 4. Problemas esenciales vs incidentales en arquitectura de software

> _Mis notas:_


### 5. Malas prácticas de arquitectura y cómo evitarlas

> _Mis notas:_


### 6. Espacio de problema vs solución en arquitectura

> _Mis notas:_


---

## Frugalidad

### 7. Requisitos funcionales y no funcionales en arquitectura de software

> _Mis notas:_


### 8. Costo total de operación en arquitecturas modernas

> _Mis notas:_


### 9. Alineación de arquitectura de software con estrategia empresarial

> _Mis notas:_


### 10. Mindset del arquitecto que abraza el cambio

> _Mis notas:_


---

## Estructura del Software

### 11. Cómo elegir un estilo arquitectónico sin fallar

> _Mis notas:_


### 12. Arquitectura cliente servidor: fundamentos y comunicación por capas

> _Mis notas:_


### 13. Qué son las arquitecturas monolíticas y sus ventajas y desventajas

> _Mis notas:_


### 14. Arquitecturas orientadas a servicios: contratos y especificaciones

> _Mis notas:_


### 15. Cómo funcionan los eventos en sistemas distribuidos

> _Mis notas:_


### 16. Costos ocultos de los microservicios

> _Mis notas:_


---

## Diseño del Software

### 17. Paradigmas y principios SOLID explicados

> _Mis notas:_


### 18. Qué hace limpia a una arquitectura de software

> _Mis notas:_


### 19. Patrones de software para arquitectos

> _Mis notas:_


---

## Proyecto

### 20. Arquitectura MVP: de Telegram a Remarkable

> _Mis notas:_


### 21. Evolucionar un MVP sin rearquitectar desde cero

> _Mis notas:_


### 22. Evolución del software personal hacia el modelo empresarial

> _Mis notas:_


---

## Epílogo

### 23. Preguntas clave que todo arquitecto de software usa

> _Mis notas:_


### 24. Consejos para desarrollar carrera como arquitecto de software

> _Mis notas:_
