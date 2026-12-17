---
unit_title: "Unidad 1. Programación multiproceso."
unidad: 1
seccion: actividades
---

📝 Actividades para trabajar en clase la teoría de la unidad. Se hacen después de explicar cada apartado: cada bloque indica el apartado de la [teoría](Apuntes.md) con el que se relaciona.

## Índice

- [Actividad 1. Programa vs proceso](#actividad-1-programa-vs-proceso)
- [Actividad 2. Servicios en segundo plano](#actividad-2-servicios-en-segundo-plano)
- [Actividad 3. Concurrencia en la vida cotidiana](#actividad-3-concurrencia-en-la-vida-cotidiana)
- [Actividad 4. Paralelismo y núcleos](#actividad-4-paralelismo-y-núcleos)
- [Actividad 5. El kernel y sus funciones](#actividad-5-el-kernel-y-sus-funciones)
- [Actividad 6. Llamadas al sistema](#actividad-6-llamadas-al-sistema)
- [Actividad 7. Identificación de estados](#actividad-7-identificación-de-estados)
- [Actividad 8. Diseñar una política de cola](#actividad-8-diseñar-una-política-de-cola)
- [Actividad 9. Verdadero o falso](#actividad-9-verdadero-o-falso)
- [Actividad 10. Representación del cambio de contexto](#actividad-10-representación-del-cambio-de-contexto)
- [Actividad 11. Predicción de comportamiento y modificación de código](#actividad-11-predicción-de-comportamiento-y-modificación-de-código)
- [Actividad 12. Identificación de canales](#actividad-12-identificación-de-canales)
- [Actividad 13. Redirección de salida](#actividad-13-redirección-de-salida)
- [Actividad 14. Cuándo usar varios procesos](#actividad-14-cuándo-usar-varios-procesos)

---

## 1. CONCEPTOS BÁSICOS

Teoría relacionada: [1. Conceptos básicos](Apuntes.md#1-conceptos-básicos)

#### Actividad 1. Programa vs proceso

Elabora una tabla comparativa entre *programa* y *proceso*. Incluye al menos tres diferencias clave (por ejemplo: ubicación, estado, elementos que lo componen, etc.).

#### Actividad 2. Servicios en segundo plano

Investiga qué es un demonio o servicio en segundo plano en tu sistema operativo (Windows, Linux o macOS). Elige un ejemplo concreto, describe brevemente qué función realiza y explica por qué es importante que esté siempre en ejecución.

---

## 2. FORMAS DE EJECUCIÓN

Teoría relacionada: [2. Formas de ejecución](Apuntes.md#2-formas-de-ejecución)

#### Actividad 3. Concurrencia en la vida cotidiana

Describe dos situaciones de tu día a día en las que realices varias tareas alternándolas (no realmente a la vez). Explica cómo se relacionan con el concepto de *programación concurrente*.

#### Actividad 4. Paralelismo y núcleos

Investiga cuántos núcleos tiene tu procesador. Busca un ejemplo de tarea informática que se beneficie claramente del paralelismo (varios núcleos trabajando a la vez) y explica por qué esa tarea mejora su rendimiento al ejecutarse en paralelo.

---

## 3. KERNEL Y LLAMADAS AL SISTEMA

Teoría relacionada: [3. Kernel y llamadas al sistema](Apuntes.md#3-kernel-y-llamadas-al-sistema)

#### Actividad 5. El kernel y sus funciones

Explica con tus propias palabras qué es el kernel de un sistema operativo y describe sus funciones principales (gestión de recursos, control de procesos, llamadas al sistema y acceso al hardware).

#### Actividad 6. Llamadas al sistema

Investiga el nombre de al menos dos llamadas al sistema relacionadas con procesos (por ejemplo, en Linux o en documentación general). Para cada una, indica su nombre y describe brevemente qué acción realiza (crear proceso, terminar proceso, etc.).

---

## 4. ESTADOS DE UN PROCESO

Teoría relacionada: [4. Estados de un proceso](Apuntes.md#4-estados-de-un-proceso)

#### Actividad 7. Identificación de estados

Lee los siguientes casos e indica en qué estado se encontraría el proceso en cada situación:
- Un programa que está esperando a que el usuario pulse una tecla.
- Un programa que está calculando una operación en este instante.
- Un programa que ha finalizado y ha cerrado su ventana.
- Un programa que está cargado en memoria pero aún no ha recibido tiempo de CPU.

---

## 5. COLAS DE PROCESOS

Teoría relacionada: [5. Colas de procesos](Apuntes.md#5-colas-de-procesos)

#### Actividad 8. Diseñar una política de cola

Imagina que eres el sistema operativo y tienes tres procesos: uno de alarma (muy prioritario), uno de usuario (prioridad media) y una copia de seguridad (prioridad baja). Describe cómo organizarías las colas y en qué orden atenderías cada proceso, justificando tu decisión.

---

## 6. PLANIFICACIÓN

Teoría relacionada: [6. Planificación](Apuntes.md#6-planificación)

#### Actividad 9. Verdadero o falso

Indica si las siguientes afirmaciones son verdaderas (V) o falsas (F).
Cuando sea falsa, corrígela brevemente en una línea.

A) El planificador de corto plazo selecciona qué proceso de la cola de preparados pasa a ejecución.
B) El planificador de largo plazo se activa cada pocos milisegundos para decidir qué proceso se ejecuta ahora.
C) El planificador de largo plazo controla el grado de multiprogramación regulando cuántos procesos hay cargados en memoria.
D) En la planificación sin desalojo, el sistema operativo puede quitar la CPU a un proceso si llega otro de mayor prioridad.
E) En la planificación apropiativa, el sistema operativo puede retirar la CPU a un proceso antes de que termine.
F) En la planificación por tiempo compartido, cada proceso usa la CPU durante un intervalo llamado *cuanto* antes de ceder el turno a otro proceso.

---

## 7. CAMBIO DE CONTEXTO

Teoría relacionada: [7. Cambio de contexto](Apuntes.md#7-cambio-de-contexto)

#### Actividad 10. Representación del cambio de contexto

Dibuja un diagrama que represente el proceso de cambio de contexto.

---

## 9. PROCESOS EN JAVA

Teoría relacionada: [9. Procesos en Java](Apuntes.md#9-procesos-en-java)

#### Actividad 11. Predicción de comportamiento y modificación de código

Partiendo del ejemplo anterior

Responde:
- ¿Qué pasaría si se elimina la llamada a `waitFor()`?
- ¿Cómo modificarías el código para ejecutar la calculadora en lugar del bloc de notas?

---

## 10. ENTRADA, SALIDA Y STREAMS

Teoría relacionada: [10. Entrada, salida y streams](Apuntes.md#10-entrada-salida-y-streams)

#### Actividad 12. Identificación de canales

Para cada uno de los siguientes programas, indica qué usaría como `stdin`, `stdout` y `stderr`:
- Una calculadora por consola que pide dos números y muestra el resultado.
- Un compilador que muestra errores de sintaxis.
- Un programa que lee un fichero y escribe el resultado en otro.

#### Actividad 13. Redirección de salida

Investiga qué significan las siguientes órdenes en un sistema tipo Unix/Linux:
```bash
programa > salida.txt
programa 2> errores.txt
```
Describe brevemente qué ocurre con `stdout` y `stderr` en cada caso y explica por qué puede ser útil separar la salida normal de los errores.

---

## 12. PROGRAMACIÓN MULTIPROCESO

Teoría relacionada: [12. Programación multiproceso](Apuntes.md#12-programación-multiproceso)

#### Actividad 14. Cuándo usar varios procesos

Completa las siguientes frases con tus propias palabras:
- Usar varios procesos tiene sentido cuando…
- No merece la pena usar varios procesos cuando…
- Un riesgo de usar muchos procesos es…
