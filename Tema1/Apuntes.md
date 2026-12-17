---
unit_title: "Unidad 1. Programación multiproceso."
unidad: 1
seccion: teoria
---

## Indice

1. [CONCEPTOS BÁSICOS](#1-conceptos-básicos)
2. [FORMAS DE EJECUCIÓN](#2-formas-de-ejecución)
3. [KERNEL Y LLAMADAS AL SISTEMA](#3-kernel-y-llamadas-al-sistema)
4. [ESTADOS DE UN PROCESO](#4-estados-de-un-proceso)
5. [COLAS DE PROCESOS](#5-colas-de-procesos)
6. [PLANIFICACIÓN](#6-planificación)
7. [CAMBIO DE CONTEXTO](#7-cambio-de-contexto)
8. [GESTIÓN DE PROCESOS](#8-gestión-de-procesos)
9. [PROCESOS EN JAVA](#9-procesos-en-java)
10. [ENTRADA, SALIDA Y STREAMS](#10-entrada-salida-y-streams)
11. [COMUNICACIÓN Y SINCRONIZACIÓN](#11-comunicación-y-sincronización)
12. [PROGRAMACIÓN MULTIPROCESO](#12-programación-multiproceso)
13. [MAPA CONCEPTUAL](#13-mapa-conceptual)
14. [IDEAS CLAVE](#14-ideas-clave)

### Relación entre teoría, ejemplos y hojas de ejercicios

Al final de cada apartado se indican las **📝 actividades de clase**, los **ejemplos** que lo amplían y los ejercicios de la **💻 hoja de ejercicios** que le corresponden. Las hojas de ejercicios están disponibles en Classroom.

| Teoría | Ejemplos | Hojas de ejercicios |
|---|---|---|
| [8. Gestión de procesos](#8-gestión-de-procesos) | [Ejemplo 3](Ejemplos.md#ejemplo-3-esperar-destruir-el-proceso-y-obtener-su-estado) | Hoja 1.1 |
| [9. Procesos en Java](#9-procesos-en-java) | [Ejemplo 1](Ejemplos.md#ejemplo-1-lanzar-paint-y-esperar-a-que-termine), [Ejemplo 2](Ejemplos.md#ejemplo-2-mismo-programa-pero-crear-un-processbuilder-vacío-y-usar-command), [Ejemplo 7](Ejemplos.md#ejemplo-7-comunicar-el-resultado-con-el-código-de-retorno), [Ejemplo 8](Ejemplos.md#ejemplo-8-directorio-de-trabajo-y-variables-de-entorno) | Hojas 1.1, 1.3 y 1.4 |
| [10. Entrada, salida y streams](#10-entrada-salida-y-streams) | [Ejemplo 4](Ejemplos.md#ejemplo-4-leer-texto-con-bufferedreader-y-aplicarlo-a-un-proceso-hijo), [Ejemplo 5](Ejemplos.md#ejemplo-5-redirigir-la-salida-del-proceso-hijo-a-un-fichero), [Ejemplo 6](Ejemplos.md#ejemplo-6-enviar-datos-a-un-proceso-hijo) | Hojas 1.2 y 1.4 |
| [11. Comunicación y sincronización](#11-comunicación-y-sincronización) | — | Hoja 1.3 |

## 1. CONCEPTOS BÁSICOS

### 1.1. PROGRAMA

Un **programa** es toda la información —código y datos— almacenada en disco que permite resolver una necesidad concreta de los usuarios.

- Es un elemento pasivo: no se está ejecutando.
- Puede convertirse en un proceso cuando el sistema operativo lo carga y lo ejecuta.

### 1.2. PROCESO

Un **proceso** es un programa que se encuentra en ejecución.

Además del código y los datos, un proceso incluye:

- Contador de programa.
- Imagen de memoria.
- Estado del procesador.
- Información necesaria para controlar su ejecución.

### 1.3. EJECUTABLE

Un **ejecutable** es un fichero que contiene la información necesaria para crear un proceso a partir de un programa almacenado.

### 1.4. DEMONIO

Un **demonio** es un proceso no interactivo que se ejecuta continuamente en segundo plano.

- Suele proporcionar servicios básicos al resto de procesos.
- No requiere interacción directa del usuario.

### 1.5. SISTEMA OPERATIVO

El **sistema operativo** actúa como intermediario entre el usuario, las aplicaciones y el hardware.

Sus funciones principales son:

- Proporcionar una interfaz para utilizar los recursos del ordenador.
- Gestionar los recursos de forma eficiente.
- Ejecutar programas de usuario.
- Administrar procesos, memoria, dispositivos y comunicaciones.

#### 📝 Actividades de clase

- [Actividad 1. Programa vs proceso](Actividades.md#actividad-1-programa-vs-proceso)
- [Actividad 2. Servicios en segundo plano](Actividades.md#actividad-2-servicios-en-segundo-plano)

---

## 2. FORMAS DE EJECUCIÓN

### 2.1. MULTIPROGRAMACIÓN

La **multiprogramación** permite que varios programas parezcan ejecutarse a la vez en un único procesador.

- Solo un proceso utiliza realmente la CPU en cada instante.
- El sistema operativo cambia rápidamente de un proceso a otro.
- El usuario percibe una ejecución simultánea.
- No mejora necesariamente el tiempo total de ejecución de un programa.

### 2.2. PROGRAMACIÓN CONCURRENTE

La **programación concurrente** consiste en alternar procesos en la CPU.

- Varios procesos progresan de forma aparentemente simultánea.
- El sistema operativo decide cuándo se intercambian.
- Es útil cuando algunos procesos deben esperar operaciones de entrada/salida.

> **Diferencia entre multiprogramación y programación concurrente:**  
> La multiprogramación es una **técnica del sistema operativo** que alterna varios programas en la CPU para aprovecharla mejor.  
> La programación concurrente es un **concepto más general**: varias tareas progresan de forma aparentemente simultánea, aunque pueden alternarse en una sola CPU.  
> Por tanto, la multiprogramación es una forma de conseguir concurrencia, pero no la única.

### 2.3. PROGRAMACIÓN PARALELA

La **programación paralela** permite ejecutar varias instrucciones de forma real y simultánea.

- Requiere varios núcleos o procesadores.
- Puede mejorar el rendimiento de un programa.
- Los núcleos de un mismo procesador suelen compartir memoria.

### 2.4. PROGRAMACIÓN DISTRIBUIDA

La **programación distribuida** utiliza varios ordenadores conectados mediante una red.

- Cada ordenador posee su propia CPU y memoria.
- Permite aprovechar un gran número de recursos de forma paralela.
- La comunicación entre procesos es más costosa y compleja porque se realiza a través de la red.

#### 📝 Actividades de clase

- [Actividad 3. Concurrencia en la vida cotidiana](Actividades.md#actividad-3-concurrencia-en-la-vida-cotidiana)
- [Actividad 4. Paralelismo y núcleos](Actividades.md#actividad-4-paralelismo-y-núcleos)

---

## 3. KERNEL Y LLAMADAS AL SISTEMA

### 3.1. KERNEL

El **kernel** es la parte central del sistema operativo.

Sus responsabilidades principales son:

- Gestionar los recursos del ordenador.
- Controlar la ejecución de los procesos.
- Atender llamadas al sistema.
- Permitir un acceso controlado al hardware.

El kernel funciona mediante **interrupciones**:

1. Se produce una interrupción.
2. El control pasa a la rutina que trata esa interrupción.
3. Durante su tratamiento se deshabilitan nuevas interrupciones.
4. Al finalizar, se reanuda el proceso en el punto donde se interrumpió.

### 3.2. LLAMADAS AL SISTEMA

Las **llamadas al sistema** son la interfaz entre los programas de usuario y el kernel.

Permiten realizar operaciones protegidas, como:

- Crear o finalizar procesos.
- Acceder a dispositivos.
- Gestionar archivos.
- Solicitar memoria.

### 3.3. MODO DUAL

El procesador dispone de dos modos de funcionamiento:

| Modo | Descripción |
|---|---|
| **Modo kernel** | También llamado modo supervisor o privilegiado. Permite operaciones protegidas del sistema operativo. |
| **Modo usuario** | Se utiliza para ejecutar programas de usuario con restricciones de seguridad. |

#### 📝 Actividades de clase

- [Actividad 5. El kernel y sus funciones](Actividades.md#actividad-5-el-kernel-y-sus-funciones)
- [Actividad 6. Llamadas al sistema](Actividades.md#actividad-6-llamadas-al-sistema)

---

## 4. ESTADOS DE UN PROCESO

Un proceso puede cambiar de estado durante su ejecución.

| Estado | Descripción |
|---|---|
| **Nuevo** | El proceso está siendo creado desde un fichero ejecutable. |
| **Listo** | Está preparado para ejecutarse, pero todavía no tiene asignada la CPU. |
| **En ejecución** | Está utilizando el procesador. |
| **Bloqueado** | Está esperando un evento, como una operación de entrada/salida. |
| **Terminado** | Ha finalizado y libera los recursos asignados. |

### Diagrama de estados

```text
                          ┌──────────────┐
                          │    Nuevo     │
                          └──────┬───────┘
                                 │ Creación
                                 ▼
                          ┌──────────────┐
                    ┌─────│    Listo     │◄────────────────┐
                    │     └──────┬───────┘                 │
                    │            │ Planificación           │ Interrupción
                    │            ▼                         │
                    │     ┌──────────────┐                 │
                    │     │ En ejecución │─────────────────┘
                    │     └───┬──────┬───┘      
                    │         │      │
                    │     E/S │      │ Finalización/Excepción
                    │         ▼      ▼
                    │  ┌──────────┐ ┌────────────┐
                    │  │Bloqueado │ │ Terminado  │
                    │  └────┬─────┘ └────────────┘
                    │       │
                    │       │ Evento recibido
                    └───────┘
```

#### 📝 Actividades de clase

- [Actividad 7. Identificación de estados](Actividades.md#actividad-7-identificación-de-estados)

---

## 5. COLAS DE PROCESOS

El sistema operativo organiza los procesos en distintas colas:

| Cola | Contenido |
|---|---|
| **Cola de procesos** | Todos los procesos existentes en el sistema. |
| **Cola de preparados** | Procesos listos que esperan para utilizar la CPU. |
| **Cola de dispositivo** | Procesos que esperan una operación de entrada/salida en un dispositivo concreto. |

#### 📝 Actividades de clase

- [Actividad 8. Diseñar una política de cola](Actividades.md#actividad-8-diseñar-una-política-de-cola)

---

## 6. PLANIFICACIÓN

### 6.1. PLANIFICACIÓN A CORTO PLAZO

El planificador de corto plazo:

- Selecciona qué proceso preparado pasa a ejecución.
- Se activa con mucha frecuencia, normalmente cada pocos milisegundos.
- Debe tomar decisiones rápidas.
- Utiliza algoritmos de planificación eficientes.

### 6.2. PLANIFICACIÓN A LARGO PLAZO

El planificador de largo plazo:

- Decide qué procesos nuevos pasan a la cola de preparados.
- Se ejecuta con menos frecuencia.
- Controla el grado de multiprogramación.
- Regula el número de procesos cargados en memoria.

### 6.3. TIPOS DE PLANIFICACIÓN

| Tipo | Funcionamiento |
|---|---|
| **Sin desalojo** | El proceso conserva la CPU hasta que termina o se bloquea. |
| **Apropiativa** | El sistema operativo puede retirar la CPU a un proceso si aparece otro de mayor prioridad. |
| **Tiempo compartido** | Cada proceso usa la CPU durante un intervalo llamado *cuanto* y después se selecciona otro. |

#### 📝 Actividades de clase

- [Actividad 9. Verdadero o falso](Actividades.md#actividad-9-verdadero-o-falso)

---

## 7. CAMBIO DE CONTEXTO

Un **cambio de contexto** se produce cuando el procesador interrumpe temporalmente la ejecución de un proceso para ejecutar otro.

Para realizar este cambio, el sistema operativo:

1. Guarda la información necesaria para continuar posteriormente el proceso actual.
2. Decide qué proceso se ejecutará a continuación.
3. Carga la información que tenía guardada del nuevo proceso.
4. Hace que el nuevo proceso continúe desde el punto en el que se había detenido.

El contexto incluye principalmente:

- El estado del proceso: indica si está preparado, en ejecución, bloqueado o terminado.
- El estado del procesador: contiene información como la siguiente instrucción que debe ejecutarse y los valores de los registros.
- La información de gestión de memoria: indica qué espacio de memoria utiliza el proceso y cómo está organizado.

> El cambio de contexto consume tiempo. Durante ese periodo, el procesador no realiza trabajo útil para los procesos de usuario.

#### 📝 Actividades de clase

- [Actividad 10. Representación del cambio de contexto](Actividades.md#actividad-10-representación-del-cambio-de-contexto)

---

## 8. GESTIÓN DE PROCESOS

### 8.1. CREACIÓN DE PROCESOS

Un proceso puede solicitar al sistema operativo la creación de otro proceso.

- El proceso que solicita la creación se denomina **proceso padre**.
- El proceso creado se denomina **proceso hijo** o subproceso.
- El padre y el hijo pueden ejecutarse de forma concurrente.
- Cada proceso tiene su propio espacio de memoria, aunque puede heredar algunos recursos o información del proceso padre.
- Un proceso hijo también puede crear nuevos procesos, formando una estructura jerárquica o **árbol de procesos**.

### 8.2. TERMINACIÓN DE PROCESOS

Un proceso termina cuando finaliza su trabajo o cuando se produce algún error que obliga a detenerlo.

Cuando termina un proceso:
- El sistema operativo libera los recursos que tenía asignados, como memoria, archivos y otros recursos.
- El proceso puede comunicar al sistema operativo un código de finalización.
- El proceso padre puede recibir información sobre el resultado de la terminación del proceso hijo.
- En muchos sistemas, la operación utilizada para indicar una terminación normal se denomina `exit`.

### 8.3. TERMINACIÓN FORZADA

Un proceso puede ser terminado antes de completar su ejecución. Esta terminación puede ser solicitada por el sistema operativo, por el usuario o por otro proceso con los permisos necesarios.

En Java, si se ha creado un proceso mediante `ProcessBuilder` o `Runtime.exec()`, se puede solicitar su terminación con:

```java
process.destroy();
```

Este método solicita la terminación del subproceso representado por el objeto `Process`. Después, se pueden utilizar métodos como `isAlive()` o `waitFor()` para comprobar si realmente ha terminado.

`destroy()` no espera a que el proceso termine. Si justo después se llama a `exitValue()`, es probable que el proceso todavía no haya finalizado y se produzca una `IllegalThreadStateException`. Si `destroy()` no consigue terminarlo, existe `destroyForcibly()`, que lo finaliza de forma inmediata.

#### Ejemplos

- [Ejemplo 3: Esperar, destruir el proceso y obtener su estado](Ejemplos.md#ejemplo-3-esperar-destruir-el-proceso-y-obtener-su-estado)

#### 💻 Hoja de ejercicios

Las hojas de ejercicios están disponibles en Classroom.

- Hoja 1.1, ejercicio 10 (Destruir un proceso y obtener su valor de salida): qué ocurre al consultar el valor de salida justo después de `destroy()`.
- Hoja 1.1, ejercicio 11 (Destruir un proceso al cabo de un tiempo): diferencia entre Paint y el Bloc de notas al destruir el proceso.
- Hoja 1.1, ejercicio 12 (Esperar después de destruir): consultar el valor de salida cuando el proceso ya ha terminado.

---

## 9. PROCESOS EN JAVA

En Java, la clase `Process` representa un **proceso externo** creado por el sistema operativo: por ejemplo, el Bloc de notas, la calculadora o cualquier otro programa ejecutable.

Cuando un programa Java lanza otro programa, se producen dos procesos:
- **Proceso padre**: el programa Java.
- **Proceso hijo**: el programa externo ejecutado, como notepad.

La clase `Process` permite controlar ese proceso hijo: esperar a que termine, consultar su código de salida, enviarle datos o leer su salida.

### 9.1. ProcessBuilder

`ProcessBuilder` permite configurar y lanzar un proceso externo. Es la forma recomendada en Java para crear procesos.

```java
ProcessBuilder pb = new ProcessBuilder("notepad");
Process proceso = pb.start();
```

En este ejemplo:
1. Se crea un objeto `ProcessBuilder` con el programa notepad.
2. `start()` solicita al sistema operativo que ejecute Notepad.
3. `start()` devuelve un objeto Process, que representa al proceso hijo.

El método `start()` crea realmente el proceso utilizando el comando, los argumentos, el directorio de trabajo y las variables de entorno configurados en el `ProcessBuilder`.

### Métodos principales

| Método | Función |
|---|---|
| `start()` | Lanza el proceso y devuelve un objeto `Process`. |
| `command()` | Define o consulta el programa y sus argumentos. |
| `directory()` | Establece el directorio de trabajo del proceso hijo. |
| `environment()` | Permite consultar o modificar las variables de entorno. |

Por defecto, el proceso hijo utiliza el mismo directorio de trabajo y una copia de las variables de entorno del proceso Java que lo lanza.

### Ejemplo con argumentos

```java
ProcessBuilder pb = new ProcessBuilder("miPrograma", "arg1", "arg2");
Process proceso = pb.start();
```

Cada valor entre comillas es una parte independiente del comando:

- `"miPrograma"`: programa a ejecutar.
- `"arg1"`: primer argumento.
- `"arg2"`: segundo argumento.

Equivale a escribir en la consola:

```bash
miPrograma arg1 arg2
```

### 9.2. Runtime.exec()

La clase `Runtime` también permite ejecutar comandos del sistema.

```java
Runtime runtime = Runtime.getRuntime();
Process proceso = runtime.exec("notepad");
```

También puede recibir argumentos, variables de entorno y directorio de trabajo. Para pasar argumentos, se recomienda utilizar un array de `String`:

```java
Runtime runtime = Runtime.getRuntime();
Process proceso = runtime.exec(new String[] {"miPrograma", "arg1", "arg2"});
```

### ProcessBuilder o Runtime.exec()

| Aspecto | `ProcessBuilder` | `Runtime.exec()` |
|---|---|---|
| Recomendación actual | Opción moderna y más flexible. | Alternativa más antigua. |
| Configuración | Permite configurar comando, argumentos, directorio y entorno antes de lanzar. | Permite ejecutar directamente un comando. |
| Argumentos | Se indican como elementos separados. | Conviene usar un array de `String`. |
| Uso habitual | `new ProcessBuilder("programa", "arg1").start()` | `Runtime.getRuntime().exec("programa")` |

### 9.3. ESPERAR AL PROCESO HIJO

El método `waitFor()` bloquea el proceso padre hasta que termina el proceso hijo.

```java
int codigoRetorno = proceso.waitFor();
```

Mientras el proceso hijo sigue ejecutándose, el programa Java queda detenido en esa línea.
Cuando el hijo termina, `waitFor()` devuelve su código de salida.

### Código de retorno

Por convenio:

- `0`: el proceso terminó correctamente.
- Distinto de `0`: normalmente indica un error o una finalización anormal.

El código de retorno NO representa los mensajes que el proceso hijo escribe por pantalla. Esos mensajes se transmiten mediante los streams de salida o de error del proceso; el código de retorno es solo un número que indica cómo terminó.

### Devolver un código de retorno desde Java

Cuando el proceso hijo es un programa Java, puede indicar su código de retorno con `System.exit()`:

```java
if (args.length == 0) {
    System.exit(1);     // termina el programa con el código 1
}
// ...
System.exit(0);         // termina correctamente
```

- `System.exit(n)` finaliza el programa en ese mismo momento y entrega el número `n` al proceso padre, que lo recibe como valor devuelto por `waitFor()`.
- Si el programa termina sin llamar a `System.exit()`, el código de retorno es `0`.
- El código de retorno sirve para indicar **cómo ha ido** la ejecución (correcta, error de argumentos, fichero no encontrado...), no para devolver datos. Los datos se envían por la salida estándar.

El [Ejemplo 7](Ejemplos.md#ejemplo-7-comunicar-el-resultado-con-el-código-de-retorno) muestra un programa que utiliza distintos códigos según el resultado.

### `exitValue()`

`exitValue()` también devuelve el código de retorno, pero **no espera**: si el proceso todavía no ha terminado, lanza una `IllegalThreadStateException`. Por eso solo debe utilizarse cuando se sabe que el proceso ha finalizado, por ejemplo después de `waitFor()`.

### Ejemplo completo

```java
import java.io.IOException;

public class EjemploProcesos {
    public static void main(String[] args) throws IOException, InterruptedException {
        ProcessBuilder pb = new ProcessBuilder("notepad");
        Process proceso = pb.start();

        System.out.println("Notepad abierto. Esperando a que se cierre...");

        int codigo = proceso.waitFor();

        System.out.println("Terminó con código: " + codigo);
    }
}
```

### ¿Qué ocurre paso a paso?

1. `pb.start()` abre Notepad.
2. Java muestra el mensaje `Notepad abierto. Esperando a que se cierre...`.
3. `waitFor()` detiene el programa Java.
4. El usuario utiliza Notepad.
5. Cuando el usuario cierra Notepad, `waitFor()` devuelve el código de salida.
6. Java muestra, por ejemplo, `Terminó con código: 0`.

#### 📝 Actividades de clase

- [Actividad 11. Predicción de comportamiento y modificación de código](Actividades.md#actividad-11-predicción-de-comportamiento-y-modificación-de-código)

#### Ejemplos

- [Ejemplo 1: Lanzar Paint y esperar a que termine](Ejemplos.md#ejemplo-1-lanzar-paint-y-esperar-a-que-termine)
- [Ejemplo 2: Mismo programa, pero crear un `ProcessBuilder` vacío y usar `command()`](Ejemplos.md#ejemplo-2-mismo-programa-pero-crear-un-processbuilder-vacío-y-usar-command)
- [Ejemplo 7: Comunicar el resultado con el código de retorno](Ejemplos.md#ejemplo-7-comunicar-el-resultado-con-el-código-de-retorno)

### 9.4. CONFIGURAR EL ENTORNO DEL PROCESO HIJO

Antes de llamar a `start()`, se puede configurar el entorno en el que se ejecutará el proceso hijo:

| Método | Qué configura | Ejemplo |
|---|---|---|
| `directory(File)` | El directorio de trabajo del hijo: la carpeta desde la que se ejecuta. | `pb.directory(new File("scripts"));` |
| `environment()` | Las variables de entorno del hijo. Devuelve un `Map` que se puede modificar. | `pb.environment().put("mensaje", "Hola");` |

```java
ProcessBuilder pb = new ProcessBuilder("cmd", "/c", "saludo.bat");
pb.directory(new File("scripts"));                  // el hijo se ejecuta en la carpeta scripts
pb.environment().put("mensaje", "Bienvenido");      // el script puede leer %mensaje%
Process proceso = pb.start();
```

Los cambios solo afectan al proceso hijo: el directorio de trabajo y las variables de entorno del programa Java no se modifican.

> **Cuidado con las rutas relativas:** el directorio de trabajo afecta a lo que hace el hijo, pero las rutas que se escriben en Java, como `new File("salida.txt")`, las resuelve el padre. Por eso, un fichero de redirección con ruta relativa se crea en el directorio del padre aunque el hijo se ejecute en otra carpeta.

### 9.5. LANZAR UN PROGRAMA JAVA COMO PROCESO HIJO

El proceso hijo también puede ser un programa Java escrito por nosotros. Se lanza con el comando `java`, igual que desde la consola:

```java
ProcessBuilder pb = new ProcessBuilder("java", "-cp", "bin", "unidad1.hoja2.Aleatorio");
```

- `java` es el programa que ejecuta clases Java.
- `-cp bin` indica la carpeta donde están las clases compiladas. En Eclipse es la carpeta `bin` del proyecto; en IntelliJ IDEA, `out/production/<nombre del proyecto>`.
- `unidad1.hoja2.Aleatorio` es el nombre completo de la clase, incluido su paquete.

La clase debe estar compilada antes de ejecutar el padre. Si el nombre del paquete o la carpeta no son correctos, Java no encuentra la clase y el hijo termina con un error que se escribe en su salida de error.

Un programa Java que se ejecuta como hijo no sabe que es un hijo: escribe con `System.out.println()` y lee con `System.in` como cualquier otro programa. Es el padre quien conecta esos canales con los suyos (apartado 10).

#### Ejemplos

- [Ejemplo 8: Directorio de trabajo y variables de entorno](Ejemplos.md#ejemplo-8-directorio-de-trabajo-y-variables-de-entorno)

#### 💻 Hoja de ejercicios

Las hojas de ejercicios están disponibles en Classroom.

- Hoja 1.1, ejercicios 1 a 4: lanzar el Bloc de notas con `ProcessBuilder`, con `command()`, con argumentos y con los argumentos recibidos por línea de comandos.
- Hoja 1.1, ejercicios 5 y 6: diferencia entre que el padre continúe o espere con `waitFor()`.
- Hoja 1.1, ejercicios 7, 8 y 9: valor de salida, errores al lanzar un proceso y `exitValue()`.
- Hoja 1.3, ejercicio 1 (Ejecutar un script con variables de entorno): `directory()` y `environment()`.
- Hoja 1.4, ejercicio 1 (Códigos de salida): un programa Java que informa de su resultado con `System.exit()`.

---

## 10. ENTRADA, SALIDA Y STREAMS

Un proceso recibe datos, los transforma y genera resultados:

```text
Entrada ──► Proceso ──► Salida
```

Un **stream** o flujo es un canal de comunicación por el que un proceso envía o recibe datos de forma secuencial.

Por defecto, todo proceso tiene tres canales estándar:

| Canal | Nombre | Descriptor | Función habitual |
|---|---|---:|---|
| Entrada estándar | `stdin` | `0` | Recibe datos, normalmente desde el teclado. |
| Salida estándar | `stdout` | `1` | Muestra resultados normales, normalmente en pantalla. |
| Salida de error | `stderr` | `2` | Envía mensajes de error o diagnóstico. |

Estos canales no están obligatoriamente conectados al teclado o a la pantalla: pueden redirigirse a ficheros, a otros procesos o a dispositivos.

### Streams asociados a `Process`

Cuando Java crea un proceso hijo, el proceso padre puede comunicarse con él mediante flujos.

**Importante:** la perspectiva es la del proceso padre.

| Método de `Process` | Tipo devuelto | Comunicación |
|---|---|---|
| `getOutputStream()` | `OutputStream` | El padre escribe datos que el hijo recibe por su `stdin`. |
| `getInputStream()` | `InputStream` | El padre lee la salida normal (`stdout`) generada por el hijo. |
| `getErrorStream()` | `InputStream` | El padre lee los mensajes de error (`stderr`) generados por el hijo. |

El nombre `getInputStream()` puede confundir: no se refiere a la entrada del proceso hijo, sino al flujo desde el cual el proceso padre lee la salida del hijo.

### 10.1. REDIRECCIONES

Si no se indica nada, los tres canales del hijo se conectan con el proceso padre mediante tuberías, y el padre los utiliza con los métodos de la tabla anterior. Antes de llamar a `start()`, se puede cambiar este comportamiento con los métodos de redirección de `ProcessBuilder`:

| Método | Efecto |
|---|---|
| `redirectOutput(File)` | La salida estándar del hijo se escribe en el fichero. Si ya existe, se sobrescribe. |
| `redirectError(File)` | La salida de error del hijo se escribe en el fichero. |
| `redirectInput(File)` | El hijo lee su entrada estándar del fichero, en lugar de recibirla del padre. |
| `redirectOutput(ProcessBuilder.Redirect.appendTo(File))` | La salida se añade al final del fichero, sin borrar su contenido. |
| `redirectErrorStream(true)` | La salida de error se une a la salida estándar: el padre lee las dos por `getInputStream()`. |
| `inheritIO()` | El hijo utiliza directamente la consola del padre: su salida aparece en pantalla sin que el padre tenga que leerla. |

Cuando un canal se redirige a un fichero, deja de estar conectado con el padre. Por ejemplo, después de `redirectOutput(fichero)`, el padre ya no recibe nada por `getInputStream()`.

### 10.2. ESCRIBIR EN LA ENTRADA DEL PROCESO HIJO

Para enviar datos al hijo, el padre escribe en el stream que obtiene con `getOutputStream()`. Igual que en la lectura, se encadenan varias clases:

```java
BufferedWriter escritor = new BufferedWriter(
        new OutputStreamWriter(proceso.getOutputStream()));

escritor.write("Hola mundo");
escritor.newLine();     // el hijo suele leer por líneas
escritor.flush();       // envía los datos al hijo
// ...
escritor.close();       // indica al hijo que no hay más datos
```

- `OutputStreamWriter` convierte los caracteres en bytes; `BufferedWriter` permite escribir líneas completas.
- `flush()` obliga a enviar lo que hay en el búfer. Sin `flush()`, los datos pueden quedarse en el búfer del padre: el hijo espera datos que no llegan y el padre espera una respuesta que el hijo no puede dar. Ninguno avanza y el programa se queda bloqueado sin mostrar ningún error.
- `close()` indica el **fin de la entrada**: el `readLine()` del hijo devuelve `null` y su bucle de lectura termina. Si el padre llama a `waitFor()` sin haber cerrado el stream, puede esperar indefinidamente a un hijo que sigue esperando datos.

El [Ejemplo 6](Ejemplos.md#ejemplo-6-enviar-datos-a-un-proceso-hijo) muestra un padre que envía frases a un hijo y lee sus respuestas.

### 10.3. CODIFICACIÓN DE CARACTERES

Los streams transmiten **bytes**. `InputStreamReader` y `OutputStreamWriter` los convierten en caracteres utilizando una **codificación**. Si el hijo escribe con una codificación y el padre lee con otra, las tildes y la letra ñ se muestran de forma incorrecta.

| Situación | Codificación del hijo | Solución en el padre |
|---|---|---|
| Comandos de la consola de Windows en español (`cmd`, `dir`, `ipconfig`) | CP850 | `new InputStreamReader(proceso.getInputStream(), "CP850")` |
| Programa Java lanzado como hijo | La del sistema operativo | `new InputStreamReader(proceso.getInputStream(), System.getProperty("native.encoding"))` |
| Linux y macOS | UTF-8 | No es necesario indicarla. |

Desde Java 18, si no se indica nada, Java utiliza UTF-8.

#### 📝 Actividades de clase

- [Actividad 12. Identificación de canales](Actividades.md#actividad-12-identificación-de-canales)
- [Actividad 13. Redirección de salida](Actividades.md#actividad-13-redirección-de-salida)

#### Ejemplos

- [Ejemplo 4: Leer texto con BufferedReader y aplicarlo a un proceso hijo](Ejemplos.md#ejemplo-4-leer-texto-con-bufferedreader-y-aplicarlo-a-un-proceso-hijo)
- [Ejemplo 5: Redirigir la salida del proceso hijo a un fichero](Ejemplos.md#ejemplo-5-redirigir-la-salida-del-proceso-hijo-a-un-fichero)
- [Ejemplo 6: Enviar datos a un proceso hijo](Ejemplos.md#ejemplo-6-enviar-datos-a-un-proceso-hijo)

#### 💻 Hoja de ejercicios

Las hojas de ejercicios están disponibles en Classroom.

- Hoja 1.2, ejercicio 1 (Redirigir la salida a ficheros): `redirectOutput()`, `redirectError()` y `Redirect.appendTo()`.
- Hoja 1.2, ejercicios 2, 3 y 4: leer la salida y los errores del hijo, y procesarlos. Incluyen el problema de la codificación CP850.
- Hoja 1.2, ejercicios 5 y 6: lanzar un programa Java propio y comunicarse con él en los dos sentidos, con `flush()` y `close()`.
- Hoja 1.4, ejercicios 2 a 6: pasar datos al hijo por argumentos y por su entrada estándar, y redirigir su entrada, su salida y sus errores a ficheros.

---

## 11. COMUNICACIÓN Y SINCRONIZACIÓN

En el apartado anterior se han visto los streams estándar de un proceso: `stdin`, `stdout` y `stderr`.  
Estos streams no solo sirven para comunicarse con el teclado o la pantalla: también pueden utilizarse para que dos procesos se comuniquen entre sí.

Cada proceso tiene su propio espacio de memoria. Por eso, cuando varios procesos necesitan intercambiar información o coordinar su ejecución, el sistema operativo les proporciona mecanismos de **comunicación entre procesos** (*IPC, Inter-Process Communication*).

Hay dos necesidades relacionadas pero distintas:

- **Comunicación:** enviar o recibir datos entre procesos.
- **Sincronización:** coordinar el orden o el momento en que los procesos realizan sus acciones.

### 11.1. Comunicación entre procesos

Los procesos pueden intercambiar datos mediante varios mecanismos:

| Mecanismo | Utilidad | Ejemplo |
|---|---|---|
| **Streams** | Comunicación mediante la entrada, salida y error estándar de un proceso. | Un programa Java ejecuta un comando y lee su salida mediante `getInputStream()`. |
| **Pipes** | Canal de comunicación, normalmente unidireccional, que conecta la salida de un proceso con la entrada de otro. | En Linux: `comando1 | comando2`. |
| **Sockets** | Comunicación bidireccional entre procesos, incluso si están en ordenadores distintos conectados por red. | Un cliente y un servidor se comunican mediante TCP. |
| **Memoria compartida** | Varios procesos acceden a una misma región de memoria para intercambiar datos rápidamente. | Dos procesos comparten una variable o una estructura de datos. |
| **Semáforos** | Mecanismo de coordinación que controla el acceso a recursos compartidos y evita accesos simultáneos conflictivos. | Varios procesos acceden a una misma zona de memoria compartida. |
| **JNI** | Permite que código Java invoque o sea invocado por código escrito en otros lenguajes, como C o C++. | Una aplicación Java utiliza una librería nativa escrita en C. |

Los streams vistos en el apartado anterior son un mecanismo de comunicación entre procesos. Cuando un proceso padre crea un proceso hijo, puede escribir en el `stdin` del hijo o leer su `stdout` y `stderr`.

La memoria compartida es rápida, pero como varios procesos pueden leer y escribir a la vez, normalmente necesita mecanismos de sincronización, como semáforos, para evitar condiciones de carrera.

### 11.2. Sincronización

La **sincronización** permite coordinar el orden y el ritmo de ejecución de los procesos o hilos.

Sirve, por ejemplo, para:

- Esperar a que otro proceso termine antes de continuar.
- Evitar que dos procesos modifiquen el mismo recurso al mismo tiempo.
- Establecer qué proceso debe actuar primero.
- Coordinar el acceso a memoria compartida, ficheros, impresoras u otros recursos.

Un ejemplo sencillo en Java es `waitFor()`:

```java
Process proceso = new ProcessBuilder(args).start();

int retorno = proceso.waitFor();

System.out.println("Código de retorno: " + retorno);
```

En este ejemplo:

1. El proceso padre crea e inicia un proceso hijo.
2. El padre llama a `waitFor()`.
3. El proceso padre queda bloqueado hasta que el hijo termina.
4. Cuando el hijo finaliza, `waitFor()` devuelve su código de retorno.
5. Por convención, el código `0` indica que el proceso hijo terminó correctamente; un valor distinto de `0` suele indicar un error o una terminación anormal.

### 11.3. TUBERÍAS ENTRE PROGRAMAS

Una **tubería** (*pipe*) conecta la salida estándar de un programa con la entrada estándar de otro. En la consola de Windows (`cmd`), igual que en Linux, se indica con el carácter `|`:

```text
java -jar aleatorios.jar | java -jar ordenar.jar
```

En este ejemplo:

1. La consola crea los dos procesos a la vez.
2. Lo que `aleatorios.jar` escribe por su salida estándar no aparece en pantalla: entra en la tubería.
3. `ordenar.jar` lee de la tubería como si leyera del teclado.
4. Cuando el primer programa termina, la tubería se cierra y el segundo detecta el fin de la entrada.

Ninguno de los dos programas sabe que está conectado con el otro: cada uno lee y escribe por sus canales estándar. Es el mismo mecanismo que utiliza Java cuando conecta un proceso hijo con el padre (apartado 10), pero aquí es la consola la que crea la tubería.

Para ejecutar un programa con `java -jar`, se genera antes un archivo JAR ejecutable. En Eclipse: menú *File*, opción *Export*, tipo *Java* y *Runnable JAR file*.

#### 💻 Hoja de ejercicios

Las hojas de ejercicios están disponibles en Classroom.

- Hoja 1.3, ejercicio 2 (Tuberías entre programas): dos programas independientes conectados con `|`.
- Hoja 1.3, ejercicio 3 (Encadenar dos procesos hijo): el padre hace de tubería entre dos hijos, leyendo la salida de uno y enviándola a la entrada del otro.

---

## 12. PROGRAMACIÓN MULTIPROCESO

La **programación multiproceso** permite que diferentes procesos cooperen para resolver una tarea.

El sistema operativo se encarga de:

- Gestionar la multiprogramación.
- Decidir qué proceso utiliza la CPU.
- Ocultar gran parte de la complejidad al usuario.

El programador debe encargarse de:

- Diseñar los procesos que cooperan.
- Implementar la comunicación.
- Sincronizar las operaciones.
- Gestionar posibles errores y finalizaciones.

### Fases de diseño

#### 1. Descomposición funcional

Identificar las tareas que debe realizar la aplicación y las relaciones entre ellas.

#### 2. Partición

Distribuir las tareas entre varios procesos.

Objetivos:

- Maximizar la independencia entre procesos.
- Minimizar la comunicación entre ellos.
- Definir cómo se intercambiarán los datos.

> La comunicación y la sincronización introducen un coste temporal y aumentan la complejidad de la aplicación.

#### 3. Implementación

Crear los procesos y programar los mecanismos necesarios de comunicación y sincronización.

#### 📝 Actividades de clase

- [Actividad 14. Cuándo usar varios procesos](Actividades.md#actividad-14-cuándo-usar-varios-procesos)

---

## RESUMEN

- `ProcessBuilder` permite configurar y lanzar procesos hijos.
- `start()` crea el proceso y devuelve un objeto `Process`.
- `waitFor()` bloquea el proceso padre hasta que el hijo termina y devuelve su código de salida.
- `exitValue()` devuelve el código de salida, pero solo si el proceso ya ha terminado.
- `destroy()` solicita la terminación del proceso.
- `destroyForcibly()` termina el proceso de forma forzada.
- Los métodos `getInputStream()`, `getOutputStream()` y `getErrorStream()` permiten comunicarse con el proceso hijo mediante sus streams estándar.
- `redirectOutput()`, `redirectError()` y `redirectInput()` permiten redirigir los streams del proceso hijo.
- Para escribir en la entrada del hijo hay que hacer `flush()` después de cada envío y `close()` al terminar.
- Un programa Java hijo comunica su resultado con `System.exit()`, y el padre lo recibe con `waitFor()`.
- `directory()` y `environment()` configuran el directorio de trabajo y las variables de entorno del hijo.

---

## 13. MAPA CONCEPTUAL

```text
PROGRAMACIÓN DE SERVICIOS Y PROCESOS
│
├── Programa
│   └── Código y datos almacenados
│
├── Proceso
│   ├── Programa en ejecución
│   ├── Contador de programa
│   ├── Imagen de memoria
│   └── Estado del procesador
│
├── Sistema operativo
│   ├── Gestiona recursos
│   ├── Ejecuta programas
│   ├── Controla procesos
│   ├── Kernel
│   │   ├── Interrupciones
│   │   └── Llamadas al sistema
│   └── Modo dual
│       ├── Modo usuario
│       └── Modo kernel
│
├── Ejecución de programas
│   ├── Multiprogramación
│   ├── Programación concurrente
│   ├── Programación paralela
│   └── Programación distribuida
│
├── Estados del proceso
│   ├── Nuevo
│   ├── Listo
│   ├── En ejecución
│   ├── Bloqueado
│   └── Terminado
│
├── Planificación
│   ├── Corto plazo
│   ├── Largo plazo
│   ├── Sin desalojo
│   ├── Apropiativa
│   └── Tiempo compartido
│
├── Gestión de procesos
│   ├── Creación
│   │   ├── Padre
│   │   └── Hijo
│   ├── Árbol de procesos
│   ├── exit / System.exit()
│   ├── waitFor() / exitValue()
│   ├── destroy()
│   └── Entorno del hijo
│       ├── directory()
│       └── environment()
│
├── Comunicación
│   ├── stdin
│   ├── stdout
│   ├── stderr
│   ├── Streams
│   │   ├── Redirecciones
│   │   ├── flush() y close()
│   │   └── Codificación de caracteres
│   ├── Sockets
│   ├── Pipes
│   ├── Memoria compartida
│   ├── Semáforos
│   └── JNI
│
└── Programación multiproceso
    ├── Descomposición funcional
    ├── Partición
    └── Implementación
```

---

## 14. IDEAS CLAVE

- Un **programa** es código y datos almacenados; un **proceso** es ese programa en ejecución.
- El **sistema operativo** administra recursos y controla los procesos.
- La **concurrencia** alterna procesos en la CPU; el **paralelismo** ejecuta instrucciones simultáneamente.
- Un proceso puede estar en estado nuevo, listo, ejecución, bloqueado o terminado.
- El **planificador** decide qué proceso utiliza la CPU.
- El **cambio de contexto** permite alternar procesos, pero consume tiempo.
- Los procesos pueden establecer relaciones de padre e hijo.
- En Java, `ProcessBuilder` y `Runtime.exec()` permiten crear procesos externos.
- `waitFor()` permite esperar a que un proceso hijo termine.
- `stdin`, `stdout` y `stderr` representan los canales estándar de un proceso.
- El padre lee al hijo con `getInputStream()` y le escribe con `getOutputStream()`; al escribir, son imprescindibles `flush()` y `close()`.
- El código de retorno indica cómo terminó un proceso; los datos se envían por los streams.
- La **comunicación** intercambia datos; la **sincronización** coordina cuándo se ejecutan las operaciones.
- Una aplicación multiproceso debe minimizar la comunicación innecesaria entre procesos.

---

<small>Material de estudio elaborado a partir del Capítulo 1 de Programación de Servicios y Procesos.</small>
