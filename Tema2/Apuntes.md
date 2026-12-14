---
unit_title: "Unidad 2. Programación multihilo."
---
[Volver a Inicio](../README.md)

## Indice

1. [CONCEPTO DE HILO](#1-concepto-de-hilo)
2. [MULTITAREA CON HILOS](#2-multitarea-con-hilos)
3. [RECURSOS COMPARTIDOS POR HILOS](#3-recursos-compartidos-por-hilos)
4. [ESTADOS DE UN HILO](#4-estados-de-un-hilo)
5. [CREACIÓN DE HILOS EN JAVA](#5-creación-de-hilos-en-java)
6. [GESTIÓN DE HILOS](#6-gestión-de-hilos)
7. [PLANIFICACIÓN DE HILOS](#7-planificación-de-hilos)
8. [PROBLEMAS DE LA CONCURRENCIA](#8-problemas-de-la-concurrencia)
9. [SINCRONIZACIÓN](#9-sincronización)
10. [MECANISMOS DE SINCRONIZACIÓN](#10-mecanismos-de-sincronización)
11. [PROGRAMACIÓN MULTIHILO](#11-programación-multihilo)
12. [MAPA CONCEPTUAL](#12-mapa-conceptual)
13. [IDEAS CLAVE](#13-ideas-clave)

### Recorrido de la unidad

Cada bloque de teoría va acompañado de ejemplos para ejecutar en clase y de una hoja de ejercicios para practicar. Al final de cada apartado encontrarás un recuadro **📂 Material de clase** con lo que corresponde a ese punto.

| Paso | Teoría | Ejemplos de clase | Ejercicios |
|---|---|---|---|
| 1 | [Concepto de hilo](#1-concepto-de-hilo) y [multitarea](#2-multitarea-con-hilos) | `1.Ejemplo1` | Hoja 3.1 (supermercado) |
| 2 | [Creación de hilos](#5-creación-de-hilos-en-java) | `2.CreaDosHilos`, `3.CreaDosHilosRunnable` | Hoja 3 (ej. 1, 4, 5) y Hoja 3.2 |
| 3 | [Gestión de hilos](#6-gestión-de-hilos) y [planificación](#7-planificación-de-hilos) | `4.UsoYield`, `5.UsoSleep`, `6.UsoJoin` | Hoja 3 (ej. 2, 3, 6, 7) |
| 4 | [Problemas de la concurrencia](#8-problemas-de-la-concurrencia) y [sección crítica](#9-sincronización) | `7.EjemploSinSincronizar`, `7.1.SinSincronizar`, `7.3.SinSincronizarObj` | Hoja 4 (ej. 3) |
| 5 | [Métodos y bloques sincronizados](#104-métodos-sincronizados) | `7.EjemploSincronizado`, `7.EjemploSincronizadoObjeto`, `7.2`, `7.4` | Hoja 4 (resto) |
| 6 | [Monitores: `wait()` y `notify()`](#106-condiciones-wait-y-notify) | `8.ProductorConsumidor` | Hoja 5, Hoja 7, Hoja 8, Fumadores |
| 7 | [Semáforos](#101-semáforos) | `9.SinSemaforos`, `10.UsoSemaforos`, `11.AccesoServidor`, `12.LectoresEscritores` | Hoja 6, Más ejercicios (robots) |
| 8 | [Programación multihilo](#11-programación-multihilo) | — | Examen de los globos |

## 1. CONCEPTO DE HILO

### 1.1. HILO

Un **hilo** (*thread*) es una secuencia de instrucciones que se está ejecutando **dentro de un proceso**.

- Es la unidad básica de utilización de la CPU: cada núcleo del procesador ejecuta un hilo en cada instante.
- No puede existir por sí solo: siempre pertenece a un proceso.
- Un proceso puede tener **varios hilos** ejecutándose a la vez.
- Todos los hilos de un mismo proceso **comparten la memoria** de ese proceso.

Todo programa tiene al menos un hilo: el **hilo principal**. En Java, es el hilo que ejecuta el método `main`, y se llama precisamente `main`:

```java
System.out.println(Thread.currentThread().getName());   // main
```

### 1.2. HILOS Y PROCESOS

| | Proceso | Hilo |
|---|---|---|
| **Qué es** | Un programa en ejecución. | Una secuencia de ejecución dentro de un proceso. |
| **Memoria** | Propia y aislada del resto de procesos. | Compartida con los demás hilos del mismo proceso. |
| **Comunicación** | Mediante streams, ficheros, sockets… (Unidad 1). | Mediante variables y objetos en memoria. |
| **Coste de creación** | Alto: el sistema operativo reserva memoria y recursos. | Bajo: aprovecha los recursos del proceso. |
| **Si falla** | Los demás procesos no se ven afectados. | Puede afectar a todo el proceso. |
| **En Java** | `ProcessBuilder`, `Process`. | `Thread`, `Runnable`. |

> **Analogía:** un proceso es como una **casa** y los hilos son las **personas que viven en ella**. Todas comparten la cocina y la nevera (la memoria). Las personas de otra casa (otro proceso) no pueden abrir esa nevera: si quieren algo, tienen que pedirlo por teléfono (comunicación entre procesos).

### 1.3. EJEMPLOS DE APLICACIONES CON VARIOS HILOS

```text
┌──────────────────────────── Sistema operativo ────────────────────────────┐
│                                                                           │
│   ┌──────── Proceso Word ────────┐        ┌──── Proceso Reproductor ────┐ │
│   │  ( Hilo escritura )          │        │  ( Hilo descarga )          │ │
│   │  ( Hilo corrector )          │        │  ( Hilo reproducción )      │ │
│   │  ( Hilo autoguardado )       │        │  ( Hilo interfaz )          │ │
│   └──────────────────────────────┘        └─────────────────────────────┘ │
│                                                                           │
└───────────────────────────────────────────────────────────────────────────┘
```

- **Procesador de textos:** un hilo recoge lo que escribes, otro **corrige la ortografía** y otro **guarda automáticamente**. Por eso aparece el subrayado rojo sin que tengas que dejar de escribir.
- **Plataforma de vídeo o música:** un hilo descarga el contenido, otro lo reproduce y otro atiende los botones. Puedes pausar o subir el volumen mientras se sigue descargando.

> **📂 Material de clase**
> - **Ejemplo `1.Ejemplo1`:** obtiene el hilo principal con `Thread.currentThread()` y muestra su nombre, su identificador y su prioridad. Demuestra que todo programa, aunque no cree hilos, ya se ejecuta en uno.

#### 📝 Actividades

> **Actividad 1. Proceso o hilo**.  
> 
> Indica en cada caso si se trata de **dos procesos** o de **dos hilos** de un mismo proceso, y justifica tu respuesta:
> - Tienes abiertos a la vez Spotify y Visual Studio Code.
> - WhatsApp Desktop recibe un mensaje mientras estás escribiendo otro.
> - Un videojuego calcula las físicas mientras dibuja la pantalla.
> - El programa Java del ejercicio 17 de la Hoja 2 lanza `Aleatorio`.

> **Actividad 2. Hilos en tu día a día**.  
> 
> Elige una aplicación que uses habitualmente (navegador, juego, app de mensajería, editor de vídeo…) y describe **tres tareas** que creas que realiza en hilos distintos. Explica qué pasaría si todas se hicieran en un solo hilo.

[Volver a Inicio](../README.md)

---

## 2. MULTITAREA CON HILOS

La **multitarea** con hilos consiste en ejecutar varios hilos de forma simultánea dentro de un mismo programa. Sus ventajas principales son:

| Ventaja | Descripción | Ejemplo |
|---|---|---|
| **Capacidad de respuesta** | El programa sigue atendiendo al usuario aunque una tarea sea muy larga. | Descargar un archivo en WhatsApp mientras sigues escribiendo. |
| **Compartición de recursos** | Los hilos comparten la memoria y los recursos del proceso, así que comunicarse es inmediato. | El hilo corrector lee directamente el texto que escribe el hilo de escritura. |
| **Menor coste** | Crear un hilo necesita mucha menos memoria y tiempo que crear un proceso. | Un servidor web crea un hilo por cada usuario conectado. |
| **Paralelismo real** | En un procesador con varios núcleos, varios hilos se ejecutan realmente a la vez. | Un editor de vídeo exporta usando todos los núcleos. |

> **Precisión:** crear un hilo **no es gratis**. Cada hilo necesita su propia pila y sus propios registros (apartado 3). Lo que ocurre es que necesita **mucha menos memoria** que un proceso, porque no duplica el código ni los datos.

> **📂 Material de clase**
> - **Hoja 3.1 (supermercado):** dos cajeras cobran a dos clientes, primero sin hilos y después con hilos. Al comparar el tiempo total se ve la ventaja de la multitarea: mientras una cajera espera, la otra avanza.

#### 📝 Actividades

> **Actividad 3. Una aplicación que se congela**.  
> 
> Seguro que alguna vez una aplicación se ha quedado "congelada" (*No responde*) mientras hacía algo. Describe un caso que te haya pasado y explica, usando el concepto de hilo, por qué crees que ocurrió y cómo se podría haber evitado.

---

## 3. RECURSOS COMPARTIDOS POR HILOS

Los procesos mantienen su propio espacio de memoria y sus propios recursos. Los hilos, en cambio, dependen del proceso al que pertenecen:

| Compartido por todos los hilos del proceso | Propio de cada hilo |
|---|---|
| **Código**: las instrucciones del programa. | **Contador de programa**: indica por qué instrucción va el hilo. |
| **Datos**: variables globales y objetos. | **Registros** de la CPU. |
| **Recursos**: ficheros abiertos, conexiones… | **Pila**: variables locales y llamadas a métodos en curso. |

```text
  Proceso con un único hilo              Proceso con varios hilos
┌───────────────────────────┐   ┌──────────────────────────────────────┐
│  Código   Datos  Recursos │   │   Código        Datos       Recursos │  ◄ compartido
│                           │   ├────────────┬────────────┬────────────┤
│   Registros      Pila     │   │ Registros  │ Registros  │ Registros  │  ◄ propio
│                           │   │ Pila       │ Pila       │ Pila       │    de cada hilo
│      ( Hilo principal )   │   │ ( Hilo 1 ) │ ( Hilo 2 ) │ ( Hilo 3 ) │
└───────────────────────────┘   └────────────┴────────────┴────────────┘
```

> **Analogía:** todos los hilos leen **el mismo libro** (el código), pero cada uno tiene **su propio marcapáginas** (contador de programa) y **su propio cuaderno de notas** (la pila). La **pizarra** (los datos) es común: lo que escribe uno lo ven todos.

**Consecuencia práctica en Java:**

- Las **variables locales** de un método son seguras: cada hilo tiene la suya en su pila.
- Los **atributos de un objeto compartido** y las variables `static` los ven todos los hilos. Ahí es donde aparecen los problemas del apartado 8.

#### 📝 Actividades

> **Actividad 4. ¿Compartido o propio?**  
> 
> En el siguiente código, dos hilos ejecutan el método `contar()` sobre el mismo objeto. Indica qué variables son **compartidas** por los dos hilos y cuáles son **propias** de cada uno:
> ```java
> class Contador {
>     static int total = 0;
>     int visitas = 0;
>
>     void contar() {
>         int parcial = 0;
>         for (int i = 0; i < 10; i++) {
>             parcial++;
>         }
>         visitas += parcial;
>         total += parcial;
>     }
> }
> ```

[Volver a Inicio](../README.md)

---

## 4. ESTADOS DE UN HILO

Igual que un proceso, un hilo cambia de estado a lo largo de su ejecución.

| Estado | Descripción |
|---|---|
| **Nuevo** | El hilo se ha creado, pero todavía no se ha llamado a `start()`. |
| **Listo** | Está preparado para ejecutarse, pero aún no tiene un núcleo asignado. |
| **En ejecución** | Está utilizando un núcleo del procesador. |
| **Bloqueado** | Está esperando algo: que pase un tiempo, que termine otro hilo, que llegue un dato… |
| **Terminado** | Ha finalizado su método `run()`. |

### Diagrama de estados

```text
                          ┌──────────────┐
                          │    Nuevo     │
                          └──────┬───────┘
                                 │ start()
                                 ▼
                          ┌──────────────┐
                    ┌────►│    Listo     │◄────────────────┐
                    │     └──────┬───────┘                 │
                    │            │ Planificador            │ Pierde la CPU
                    │            ▼                         │
                    │     ┌──────────────┐                 │
                    │     │ En ejecución │─────────────────┘
                    │     └───┬──────┬───┘
                    │         │      │
                    │ sleep() │      │ Fin de run()
                    │ join()  │      │
                    │ wait()  ▼      ▼
                    │  ┌──────────┐ ┌────────────┐
                    │  │Bloqueado │ │ Terminado  │
                    │  └────┬─────┘ └────────────┘
                    │       │
                    │       │ Fin de la espera
                    └───────┘
```

### Estados de un hilo en Java

Java no utiliza exactamente los mismos nombres. El método `getState()` devuelve uno de estos valores:

| Estado en Java | Equivale a |
|---|---|
| `NEW` | Nuevo. |
| `RUNNABLE` | Listo **o** en ejecución: Java no distingue entre los dos. |
| `BLOCKED` | Bloqueado esperando entrar en un bloque `synchronized` (apartado 10). |
| `WAITING` | Bloqueado sin límite de tiempo: `join()`, `wait()`. |
| `TIMED_WAITING` | Bloqueado con límite de tiempo: `sleep(ms)`, `join(ms)`. |
| `TERMINATED` | Terminado. |

```java
Thread hilo = new Thread(() -> {
    try { Thread.sleep(500); } catch (InterruptedException e) { }
});

System.out.println(hilo.getState());   // NEW
hilo.start();
System.out.println(hilo.getState());   // RUNNABLE
Thread.sleep(100);
System.out.println(hilo.getState());   // TIMED_WAITING (está durmiendo)
hilo.join();
System.out.println(hilo.getState());   // TERMINATED
```

> **Un hilo terminado no se puede reiniciar.** Si se vuelve a llamar a `start()` sobre un hilo que ya ha terminado (o que ya se había arrancado), Java lanza `IllegalThreadStateException`. Para repetir la tarea hay que crear un objeto `Thread` nuevo.

#### 📝 Actividades

> **Actividad 5. Los estados en un supermercado**.  
> 
> Una cajera de supermercado se comporta como un hilo. Indica qué estado corresponde a cada situación:
> - Ha fichado, pero todavía no ha abierto su caja.
> - Está pasando los productos de un cliente por el lector.
> - Está esperando a que un cliente encuentre la tarjeta en el bolso.
> - Su caja está abierta y lista, pero el encargado le ha pedido que espere porque otra cajera está usando la impresora de tickets compartida.
> - Ha terminado su turno y se ha ido a casa.

[Volver a Inicio](../README.md)

---

## 5. CREACIÓN DE HILOS EN JAVA

En Java, un hilo necesita dos cosas:

- **Qué tiene que hacer:** el código, que se escribe en el método `run()`.
- **Alguien que lo arranque:** el método `start()` de la clase `Thread`.

| Método | Qué hace |
|---|---|
| `run()` | Contiene el código que ejecutará el hilo. Es como el `main` del hilo. |
| `start()` | Crea el hilo nuevo y, dentro de él, llama a `run()`. |

> **Relación con la Unidad 1:** igual que con `ProcessBuilder`, preparar el objeto no lanza nada. Lo que pone en marcha el proceso o el hilo es `start()`.

Hay dos formas de indicar el código del hilo.

### 5.1. IMPLEMENTANDO LA INTERFAZ `Runnable`

Se crea una clase que implementa `Runnable` y se escribe el código en `run()`. Después, se le pasa un objeto de esa clase a un `Thread`:

```java
class Saludo implements Runnable {
    @Override
    public void run() {
        System.out.println("Hola desde " + Thread.currentThread().getName());
    }
}

public class Principal {
    public static void main(String[] args) {
        Thread hilo = new Thread(new Saludo(), "Hilo-Runnable");
        hilo.start();
        System.out.println("Hola desde " + Thread.currentThread().getName());
    }
}
```

### 5.2. EXTENDIENDO LA CLASE `Thread`

Se crea una subclase de `Thread` y se sobrescribe `run()`. La clase **ya es un hilo**, así que basta con crearla y arrancarla:

```java
class SaludoThread extends Thread {
    @Override
    public void run() {
        System.out.println("Hola desde " + getName());
    }
}

public class Principal {
    public static void main(String[] args) {
        SaludoThread hilo = new SaludoThread();
        hilo.start();
        System.out.println("Hola desde " + Thread.currentThread().getName());
    }
}
```

### 5.3. CON UNA EXPRESIÓN LAMBDA

Como `Runnable` solo tiene un método, cuando la tarea es corta se puede escribir directamente con una lambda:

```java
Thread hilo = new Thread(() -> System.out.println("Hola desde un hilo"));
hilo.start();
```

### 5.4. ¿`Runnable` O `Thread`?

| | `implements Runnable` | `extends Thread` |
|---|---|---|
| **Herencia** | La clase puede heredar de cualquier otra. | La clase ya no puede heredar de otra: Java no permite herencia múltiple. |
| **Diseño** | Separa la **tarea** (qué hay que hacer) del **hilo** (quién la hace). | Tarea e hilo son lo mismo. |
| **Comodidad** | Hay que crear un `Thread` y pasarle el objeto. | Más directo: se crea y se arranca. |

**Recomendación:** utilizar `Runnable` en la mayoría de los casos, porque es más flexible.

> **Analogía:** `Runnable` es **un encargo escrito en un papel**, que se puede entregar a cualquier trabajador. `extends Thread` es **contratar a alguien que solo sabe hacer ese encargo**.

### 5.5. EL ORDEN DE EJECUCIÓN NO ESTÁ GARANTIZADO

En los ejemplos anteriores, unas veces se imprime primero el mensaje del hilo principal y otras el del hilo nuevo. **Es normal**: a partir de `start()` hay dos hilos ejecutándose a la vez, y el orden lo decide el planificador del sistema operativo (apartado 7).

> **Importante:** un programa con varios hilos puede dar resultados distintos en cada ejecución. Que funcione una vez no demuestra que sea correcto.

> **📂 Material de clase**
> - **Ejemplo `2.CreaDosHilos`:** dos hilos que heredan de `Thread` escriben sus iteraciones. El mensaje "adios" del `main` puede salir antes que los de los hilos.
> - **Ejemplo `3.CreaDosHilosRunnable`:** el mismo programa implementando `Runnable`.
> - **Hoja 3, ejercicio 1:** tres hilos suman en paralelo los números pares, los impares y los que terminan en 2 o en 3.
> - **Hoja 3, ejercicio 5 (TIC-TAC):** dos hilos escriben TIC y TAC. Su pregunta final (¿salen ordenados?) es la idea de este apartado: el orden no está garantizado.
> - **Hoja 3.2:** palíndromos y operaciones básicas con hilos, comparando con la versión sin hilos.

#### 📝 Actividades

> **Actividad 6. Varias ejecuciones**.  
> 
> Copia el ejemplo del apartado 5.1, ejecútalo **cinco veces** y anota en qué orden aparecen los mensajes. ¿Sale siempre igual? Explica por qué.

> **Actividad 7. `start()` o `run()`**.  
> 
> Ejecuta el siguiente código y explica la diferencia entre las dos líneas de salida:
> ```java
> Runnable tarea = () -> System.out.println("Me ejecuta: " + Thread.currentThread().getName());
> Thread hilo = new Thread(tarea);
> hilo.run();
> hilo.start();
> ```

[Volver a Inicio](../README.md)

---

## 6. GESTIÓN DE HILOS

Además de crear y arrancar hilos, es habitual necesitar **esperarlos**, **dormirlos** o **pedirles que paren**.

| Método | Qué hace | Equivalente en procesos (Unidad 1) |
|---|---|---|
| `start()` | Crea y arranca el hilo. | `ProcessBuilder.start()` |
| `join()` | El hilo actual espera a que **otro hilo** termine. | `waitFor()` |
| `Thread.sleep(ms)` | **Duerme el hilo actual** durante unos milisegundos. | — |
| `Thread.yield()` | El hilo actual **cede voluntariamente la CPU** a otros hilos. | — |
| `interrupt()` | **Avisa** a un hilo de que debería dejar lo que está haciendo. | Parecido a `destroy()` |
| `isAlive()` | Indica si el hilo sigue en marcha. | `isAlive()` |
| `getName()` / `setName()` | Consulta o cambia el nombre del hilo. | — |
| `getId()` | Devuelve el identificador numérico del hilo. | PID del proceso |
| `getPriority()` / `setPriority()` | Consulta o cambia la prioridad del hilo (apartado 7). | — |
| `Thread.currentThread()` | Devuelve el hilo que está ejecutando esa línea. | — |

### 6.1. ESPERAR A OTRO HILO: `join()`

`join()` bloquea el hilo que lo llama hasta que el otro hilo termina.

> **Ejemplo real:** preparas la cena con otra persona. Tú haces la ensalada y ella la carne (dos hilos). Antes de sentaros a cenar, esperas a que ella termine (`join()`).

### 6.2. DORMIR UN HILO: `sleep()`

`Thread.sleep(ms)` pone el hilo actual en estado bloqueado durante el tiempo indicado. Mientras duerme, no consume CPU, así que otros hilos pueden aprovecharla.

### 6.3. CEDER LA CPU: `yield()`

`Thread.yield()` indica al planificador que el hilo actual está dispuesto a **dejar la CPU** para que se ejecute otro hilo. A diferencia de `sleep()`, el hilo **no se bloquea**: pasa directamente a *listo* y puede volver a ejecutarse enseguida.

> **Es solo una sugerencia:** el planificador puede ignorarla. Por eso `yield()` no sirve para garantizar un orden entre hilos; para eso se usan los mecanismos de sincronización del apartado 10.

### 6.4. INTERRUMPIR UN HILO: `interrupt()`

Una **interrupción** es un aviso a un hilo para que deje de hacer lo que está haciendo.

- Un hilo envía una interrupción llamando a `interrupt()` sobre el hilo que quiere avisar.
- Si el hilo avisado está dormido (`sleep()`) o esperando (`join()`, `wait()`), esa espera se corta y se lanza una `InterruptedException`.
- **El hilo decide qué hacer** al recibir el aviso: normalmente, terminar de forma ordenada.

```java
public void run() {
    for (int i = 0; i < 10; i++) {
        try {
            System.out.println("Esperando a recibir el dato " + i);
            Thread.sleep(500);
        } catch (InterruptedException e) {
            System.out.println("Hilo interrumpido.");
            return;                          // el hilo decide terminar
        }
        // procesar el dato i
    }
    System.out.println("Hilo finalizado correctamente.");
}
```

> **Diferencia con `destroy()`:** `destroy()` **termina** un proceso desde fuera. `interrupt()` solo **avisa**: es el propio hilo el que decide parar y cómo. Es como tocar en el hombro a alguien en lugar de sacarlo de la sala a empujones.

> **Relación con la Unidad 1:** por eso `Thread.sleep()` y `waitFor()` obligaban a capturar o declarar `InterruptedException`: es la excepción que se lanza si otro hilo interrumpe la espera.

> **📂 Material de clase**
> - **Ejemplo `4.UsoYield`:** dos hilos que llaman a `yield()` en cada iteración. Las salidas tienden a alternarse, pero no siempre: el planificador puede ignorar la sugerencia.
> - **Ejemplo `5.UsoSleep`:** dos hilos que duermen un segundo en cada iteración.
> - **Ejemplo `6.UsoJoin`:** el `main` arranca cuatro hilos y espera con `join()` a que terminen antes de escribir "Fin - main".
> - **Hoja 3, ejercicio 2:** un hilo por fichero para contar líneas; el `main` espera a todos con `join()`.
> - **Hoja 3, ejercicio 3 (adivinar el número):** un hilo controla el tiempo con `sleep()` y consulta una variable booleana de otro hilo.
> - **Hoja 3, ejercicio 6 (`pararHilo`):** detener un hilo desde fuera con una variable booleana. Es la forma "manual" de lo que hace `interrupt()`. La variable debe declararse `volatile` (apartado [8.2](#82-inconsistencia-de-memoria)).
> - **Hoja 3, ejercicio 7:** cadena de cinco hilos en la que cada uno crea a su hijo y espera con `join()` a que termine.

#### 📝 Actividades

> **Actividad 8. Equivalencias**.  
> 
> Relaciona cada situación con el método de `Thread` que utilizarías:
> - Un programa de copias de seguridad debe esperar a que terminen los tres hilos que copian carpetas antes de mostrar "Copia completada".
> - Un juego quiere que un enemigo se mueva una casilla cada segundo.
> - El usuario pulsa "Cancelar" en una descarga que se está haciendo en otro hilo.
> - Antes de mostrar los resultados, el programa quiere comprobar si el hilo de cálculo sigue trabajando.

[Volver a Inicio](../README.md)

---

## 7. PLANIFICACIÓN DE HILOS

El **planificador** del sistema operativo decide qué hilo se ejecuta en cada núcleo en cada momento.

- En cada núcleo se ejecuta **un único hilo** en cada instante.
- Si hay más hilos que núcleos, se **turnan**: cada uno usa la CPU durante un pequeño intervalo de tiempo (**tiempo compartido**). Ocurre tan rápido que parece que todos se ejecutan a la vez.
- La planificación es **apropiativa**: el sistema operativo puede quitarle la CPU a un hilo en cualquier momento para dársela a otro.

En Java, cada hilo de la máquina virtual corresponde a un hilo del sistema operativo, así que **es el sistema operativo quien los planifica**.

Java permite indicar una **prioridad** entre 1 (`Thread.MIN_PRIORITY`) y 10 (`Thread.MAX_PRIORITY`) con `setPriority()`. La prioridad por defecto es 5. Sin embargo, solo es una **sugerencia**: el sistema operativo puede no tenerla en cuenta.

> **Consecuencia:** el programador **no puede controlar** en qué orden se ejecutan los hilos ni en qué momento se interrumpe cada uno. Por eso, cuando varios hilos comparten datos, hay que **sincronizarlos** (apartados 9 y 10).

> **📂 Material de clase**
> - **Ejemplo `1.Ejemplo1`:** consulta y cambia la prioridad del hilo principal con `getPriority()` y `setPriority()`.
> - **Hoja 3, ejercicio 4:** tres hilos con distinto nombre y prioridad que muestran su nombre, prioridad e identificador. Sirve para comprobar que una prioridad mayor **no garantiza** ejecutarse antes.

---

## 8. PROBLEMAS DE LA CONCURRENCIA

Los hilos se comunican principalmente a través de **variables y objetos en memoria**. Es el método de comunicación más rápido, porque todos los hilos de un proceso pueden acceder directamente a esa memoria.

Pero cuando varios hilos manipulan **a la vez** los mismos datos, pueden aparecer distintos problemas:

| Problema | En pocas palabras |
|---|---|
| **Condición de carrera** | El resultado depende del orden en que se ejecutan los hilos. |
| **Inconsistencia de memoria** | Dos hilos ven valores distintos del mismo dato. |
| **Inanición** | Un hilo nunca consigue el recurso que necesita. |
| **Interbloqueo** | Varios hilos se esperan mutuamente y ninguno avanza. |
| **Bloqueo activo** | Varios hilos cambian de estado continuamente sin avanzar. |

> **Comparación con la Unidad 1:** los procesos se comunican por streams, que es más lento pero más seguro porque no comparten memoria. Los hilos comparten memoria, lo que es más rápido pero exige más cuidado.

### 8.1. CONDICIÓN DE CARRERA

Se produce una **condición de carrera** cuando el resultado de un programa depende del orden concreto en que los hilos acceden a la memoria.

Una instrucción tan sencilla como `cuenta++` no se ejecuta de una vez. En realidad son **tres pasos**:

```text
registro = cuenta          (1. leer)
registro = registro + 1    (2. calcular)
cuenta = registro          (3. guardar)
```

Supongamos que `cuenta` vale 10 y dos hilos, uno que suma 1 y otro que resta 1, se ejecutan a la vez. Puede ocurrir:

| Momento | Hilo sumador | Hilo restador | `cuenta` |
|---|---|---|---|
| T0 | Lee `cuenta` → 10 | | 10 |
| T1 | Calcula 10 + 1 = 11 | | 10 |
| T2 | | Lee `cuenta` → **10** (todavía) | 10 |
| T3 | | Calcula 10 − 1 = 9 | 10 |
| T4 | Guarda 11 | | 11 |
| T5 | | Guarda 9 (machaca el 11) | **9** ❌ |

El resultado debería ser 10 (+1 −1), pero es 9: **la suma se ha perdido**. Si los pasos se hubieran mezclado de otra forma, el resultado podría haber sido 11 o el correcto, 10.

> **Ejemplo real:** queda **una sola entrada** para un concierto y dos personas pulsan "Comprar" a la vez. Las dos comprueban que queda una, las dos pagan y se venden dos entradas para el mismo asiento. Lo puedes ver en el [Ejemplo 5](#ejemplo-5-condición-de-carrera-la-última-entrada).

### 8.2. INCONSISTENCIA DE MEMORIA

Se produce cuando distintos hilos tienen una **visión diferente** de lo que debería ser el mismo dato.

Cada núcleo del procesador puede guardar una **copia** de los datos en su memoria caché. Si un hilo cambia su copia, otro hilo que se ejecuta en otro núcleo puede seguir viendo el valor antiguo durante un tiempo.

> **Ejemplo real:** en un grupo de WhatsApp con mala cobertura, tú ya has cambiado la hora de quedada, pero un amigo sigue viendo el mensaje anterior y llega tarde.

### 8.3. INANICIÓN

Se produce cuando un hilo **nunca llega a obtener** un recurso porque los demás siempre se le adelantan.

> **Ejemplo real:** en la barra de un bar lleno, el camarero siempre atiende a quien levanta más la voz, y tú nunca consigues pedir.

### 8.4. INTERBLOQUEO

Se produce un **interbloqueo** (*deadlock*) cuando dos o más hilos esperan indefinidamente un evento que solo puede provocar otro de los hilos bloqueados. Como todos esperan, ninguno avanza.

> **Ejemplo real:** dos personas quieren cenar y necesitan tenedor **y** cuchillo. Ana coge el tenedor y Luis coge el cuchillo. Ana espera a que Luis suelte el cuchillo y Luis espera a que Ana suelte el tenedor. Nadie cena nunca. Lo puedes ver en el [Ejemplo 8](#ejemplo-8-interbloqueo-el-tenedor-y-el-cuchillo).

> **Relación con la Unidad 1:** en el ejercicio 18 de la Hoja 2, si el padre no hace `flush()`, el padre espera la respuesta del hijo y el hijo espera los datos del padre. Es un interbloqueo entre procesos.

### 8.5. BLOQUEO ACTIVO

El **bloqueo activo** (*livelock*) es parecido al interbloqueo, pero los hilos **no están parados**: cambian de estado continuamente en respuesta al otro, sin llegar a avanzar.

> **Ejemplo real:** dos personas se cruzan en un pasillo estrecho. Las dos se apartan hacia el mismo lado, luego las dos hacia el otro, y así una y otra vez. Se están moviendo, pero ninguna pasa.

> **📂 Material de clase**
> - **Ejemplo `7.EjemploSinSincronizar`:** cuatro hilos incrementan tres veces un contador compartido. Debería llegar a 12 de forma ordenada, pero los valores se repiten y se desordenan: es una **condición de carrera**.
> - **Ejemplos `7.1.SinSincronizar` y `7.3.SinSincronizarObj`:** el mismo problema con un objeto compartido `algo` cuyo método `anadir()` incrementa una suma.

#### 📝 Actividades

> **Actividad 9. Identifica el problema**.  
> 
> Indica qué problema de concurrencia describe cada situación:
> - Dos cajeros automáticos retiran 100 € a la vez de una cuenta con 150 €, y los dos lo permiten.
> - En una rotonda colapsada, cada coche espera a que se mueva el de delante, que a su vez espera al siguiente, hasta cerrar el círculo.
> - En una impresora compartida, los trabajos cortos siempre pasan delante y un documento largo nunca llega a imprimirse.
> - Dos robots de un almacén se encuentran de frente y los dos giran a la vez hacia el mismo lado una y otra vez.
> - Un hilo marca `terminado = true`, pero otro hilo sigue viendo `false` y no se entera.

> **Actividad 10. Reproduce la tabla**.  
> 
> Partiendo de `cuenta = 10`, construye una tabla como la del apartado 8.1 en la que el resultado final sea **11** en lugar de 9.

[Volver a Inicio](../README.md)

---

## 9. SINCRONIZACIÓN

Las condiciones de carrera y las inconsistencias de memoria aparecen porque varios hilos acceden a la vez a datos compartidos, en un orden que no controlamos.

La solución es:

- **Cuando los hilos acceden a datos compartidos**, hacer que los accesos se produzcan **de forma ordenada**, de uno en uno: **ejecución síncrona**.
- **Cuando ejecutan código que no afecta a datos compartidos**, dejar que se ejecuten **libremente en paralelo**: **ejecución asíncrona**.

> **Ejemplo real:** en una oficina, cada persona trabaja en su mesa a la vez que las demás (asíncrono), pero a la única impresora se envían los documentos **de uno en uno** (síncrono).

### 9.1. CONDICIONES DE BERNSTEIN

Las **condiciones de Bernstein** indican cuándo dos fragmentos de código *i* y *j* son **independientes** y pueden ejecutarse en paralelo sin problemas.

Llamamos **L** al conjunto de variables que un fragmento **lee** y **E** al conjunto de variables que **escribe**. Los fragmentos son independientes si se cumplen las tres condiciones:

| Condición | Significado | Se cumple si… |
|---|---|---|
| **1. Dependencia de flujo** | *j* no lee lo que escribe *i*. | L(*j*) ∩ E(*i*) = ∅ |
| **2. Antidependencia** | *i* no lee lo que escribe *j*. | L(*i*) ∩ E(*j*) = ∅ |
| **3. Dependencia de salida** | No escriben en la misma variable. | E(*i*) ∩ E(*j*) = ∅ |

**Ejemplo:**

```java
S1: a = x + y;     // L = {x, y}   E = {a}
S2: b = x * 2;     // L = {x}      E = {b}
S3: x = 5;         // L = { }      E = {x}
```

- **S1 y S2** solo leen `x` y escriben en variables distintas: se cumplen las tres condiciones y **pueden ejecutarse en paralelo**.
- **S1 y S3** no son independientes: S3 escribe `x`, que S1 lee. El resultado de S1 depende de cuál se ejecute primero.

> **Regla sencilla:** que varios hilos **lean** el mismo dato a la vez no es un problema. El problema aparece en cuanto uno **escribe** algo que otro usa.

### 9.2. OPERACIÓN ATÓMICA

Una **operación atómica** es una operación que se realiza **completa y sin interrupciones**: ningún otro hilo puede leer o modificar los datos implicados mientras se está ejecutando.

- El problema del apartado 8.1 es que `cuenta++` **no es atómica**: son tres pasos y otro hilo puede meterse entre ellos.
- Para que una operación como `cuenta++` sea segura, hay que hacerla atómica con `synchronized` (apartado 10) o con las clases del paquete `java.util.concurrent.atomic`:

```java
AtomicInteger cuenta = new AtomicInteger(0);
cuenta.incrementAndGet();   // equivale a cuenta++, pero de forma atómica
```

> **Cuidado con `volatile`:** declarar una variable como `volatile` garantiza la **visibilidad**: cuando un hilo la modifica, los demás ven el valor actualizado. Por tanto, evita la **inconsistencia de memoria**. Pero **no hace atómico** `cuenta++`: una variable `volatile` sigue sufriendo condiciones de carrera. Lo puedes comprobar en el [Ejemplo 6](#ejemplo-6-condición-de-carrera-con-un-contador-y-sus-soluciones).

### 9.3. SECCIÓN CRÍTICA

Una **sección crítica** es una región de código en la que se accede a **variables o recursos compartidos**, y que por tanto debe ejecutarse **de forma ordenada**.

**Regla fundamental:** si un hilo está ejecutando su sección crítica, ningún otro hilo puede estar ejecutando la suya.

Estructura general de un hilo que tiene una sección crítica:

```text
do {
    Sección de entrada      ← pedir permiso para entrar
        SECCIÓN CRÍTICA     ← acceder a los datos compartidos
    Sección de salida       ← avisar de que se ha terminado
    Sección restante        ← resto del código (puede ir en paralelo)
} while (true);
```

> **Ejemplo real:** el **probador de una tienda**. Entrada: compruebas que está libre y cierras la cortina. Sección crítica: te pruebas la ropa. Salida: abres la cortina. Sección restante: sigues mirando ropa por la tienda mientras otra persona usa el probador.

El concepto se aplica tanto a **hilos** como a **procesos**: la única condición es que compartan datos o recursos.

### 9.4. REQUISITOS DE UNA SOLUCIÓN

Cualquier mecanismo que proteja una sección crítica debe cumplir tres condiciones:

| Requisito | Significado | En el probador… |
|---|---|---|
| **Exclusión mutua** | Si un hilo está en su sección crítica, ningún otro puede estar en la suya. | Nunca hay dos personas dentro a la vez. |
| **Progreso** | Si nadie está en la sección crítica y alguien quiere entrar, debe poder hacerlo. Solo deciden quién entra los que están esperando. | Si el probador está vacío y hay alguien esperando, puede entrar. |
| **Espera limitada** | Ningún hilo puede esperar indefinidamente: tiene que haber un límite al número de veces que otros entran antes que él. | Nadie se queda en la cola para siempre porque otros se cuelen. Evita la **inanición**. |

Para implementar una sección crítica se necesita un **mecanismo de sincronización** que actúe **antes de entrar** y **después de salir**.

> **📂 Material de clase**
> - **Hoja 4, ejercicio 3 (máximo de un array):** diez hilos buscan el máximo, cada uno en su trozo del array. El enunciado indica que **no necesita sincronización**: cada hilo lee y escribe solo sus propios datos, así que se cumplen las condiciones de Bernstein. Es un buen contraejemplo para ver que no todo programa con hilos necesita sincronizar.

#### 📝 Actividades

> **Actividad 11. Condiciones de Bernstein**.  
> 
> Indica qué parejas de instrucciones pueden ejecutarse en paralelo según las condiciones de Bernstein. Para las que no, indica qué condición incumplen:
> ```java
> S1: precio = base * 1.21;
> S2: descuento = base * 0.10;
> S3: base = 50;
> S4: total = precio - descuento;
> ```
> Parejas: S1-S2, S1-S3, S1-S4, S2-S4.

> **Actividad 12. Encuentra la sección crítica**.  
> 
> Una aplicación de reservas de un restaurante permite que varios usuarios reserven mesa a la vez. Cada petición se atiende en un hilo que ejecuta este método. Señala qué líneas forman la sección crítica y explica qué podría pasar si dos hilos las ejecutan a la vez:
> ```java
> void reservar(String cliente) {
>     System.out.println("Atendiendo a " + cliente);
>     if (mesasLibres > 0) {
>         mesasLibres--;
>         System.out.println("Mesa reservada para " + cliente);
>     } else {
>         System.out.println("No quedan mesas");
>     }
>     enviarEmailConfirmacion(cliente);
> }
> ```

[Volver a Inicio](../README.md)

---

## 10. MECANISMOS DE SINCRONIZACIÓN

### 10.1. SEMÁFOROS

Un **semáforo** es un mecanismo de sincronización formado por:

- Una **variable entera** cuyo valor indica cuántas instancias del recurso compartido quedan **libres**.
- Una **cola** donde esperan los hilos o procesos bloqueados hasta que haya un recurso disponible.

Se utiliza mediante dos operaciones **atómicas**:

```text
wait(S) {                          signal(S) {
    S.valor--;                         S.valor++;
    if (S.valor < 0) {                 if (S.valor <= 0) {
        añadir el hilo a S.cola            sacar un hilo de S.cola
        bloquear el hilo                   despertarlo
    }                                  }
}                                  }
```

- **`wait`**: *"quiero usar el recurso"*. Si no quedan instancias libres, el hilo se bloquea en la cola.
- **`signal`**: *"he terminado con el recurso"*. Si había hilos esperando, se despierta a uno.
- Cuando el valor es **negativo**, indica cuántos hilos están esperando.

> **Ejemplo real:** un **parking con 3 plazas** y un cartel luminoso. Cada coche que entra resta una plaza (`wait`). Cuando el cartel marca 0, el siguiente coche espera en la barrera. Cuando un coche sale (`signal`), se libera una plaza y entra el primero que esperaba.

En Java, los semáforos se implementan con la clase `java.util.concurrent.Semaphore`:

| Teoría | Java |
|---|---|
| `wait(S)` | `semaforo.acquire()` |
| `signal(S)` | `semaforo.release()` |

```java
Semaphore plazas = new Semaphore(3);   // 3 plazas libres

plazas.acquire();   // entrar (espera si no hay plazas)
// ... coche aparcado ...
plazas.release();   // salir
```

> **No confundir:** el `wait(S)` de los semáforos es **pseudocódigo teórico**. No tiene nada que ver con el método `wait()` de Java del apartado 10.6.

#### La clase `Semaphore` en detalle

| Constructor o método | Qué hace |
|---|---|
| `new Semaphore(permisos)` | Crea el semáforo con un número inicial de permisos: cuántos hilos pueden acceder a la vez. |
| `new Semaphore(permisos, true)` | Semáforo **justo**: los permisos se conceden en el mismo orden en que se pidieron. Evita la **inanición**. |
| `acquire()` | Pide un permiso. Si no hay, el hilo se bloquea hasta que haya uno. |
| `acquire(n)` | Pide `n` permisos a la vez. |
| `release()` | Devuelve un permiso y despierta a un hilo que esté esperando. |
| `release(n)` | Devuelve `n` permisos a la vez. |
| `availablePermits()` | Indica cuántos permisos quedan libres. |

> **Importante:** un semáforo se puede inicializar a **0**. En ese caso, el primer `acquire()` siempre bloquea, y el hilo no pasa hasta que **otro hilo** haga `release()`. Es la forma de obligar a que un hilo espere a otro.

#### Usos de los semáforos

| Uso | Valor inicial | Para qué sirve | Ejemplo real |
|---|---|---|---|
| **1. Ordenar la ejecución de hilos** | 0 | Un hilo no empieza hasta que otro le avisa con `release()`. | Los alumnos no pueden saludar hasta que llega el profesor. |
| **2. Proteger una sección crítica** | 1 (mutex) | Solo un hilo a la vez dentro de la sección crítica. | La llave del baño. |
| **3. Limitar el número de accesos** | N | Como máximo N hilos a la vez usando el recurso. | Un parking con N plazas. |

> **📂 Material de clase**
> - **Ejemplo `9.SinSemaforos`:** cuatro hilos P1, P2, P3 y P4 se ejecutan en cualquier orden. Plantea el problema: se necesita que P1 y P3 terminen antes de que empiecen P2 y P4.
> - **Ejemplo `10.UsoSemaforos` (uso 1):** lo resuelve con dos semáforos inicializados a 0. P1 y P3 hacen `release(2)` al terminar, y P2 y P4 hacen `acquire()` sobre los dos antes de empezar. Las variantes `10.UsoSemaforos - modificación` resuelven el orden P1 → P4 → P2 → P3.
> - **Ejemplo `12.LectoresEscritores` (uso 3):** semáforo con 5 permisos. Cada lector pide 1, así que pueden leer hasta 5 a la vez; cada escritor pide los 5 con `acquire(5)`, así que escribe solo. Si siguen llegando lectores, un escritor puede esperar indefinidamente: es un caso de **inanición**, que se evita con un semáforo justo (`new Semaphore(5, true)`).
> - **Hoja 6, ejercicio 3 (garaje con 15 plazas):** uso 3. Es el mismo planteamiento que el [Ejemplo 7](#ejemplo-7-semáforo-el-parking) de estos apuntes.
> - **Hoja 6, ejercicio 5 (fichero con lectores y escritores):** uso 3, igual que `12.LectoresEscritores`.
> - **Hoja 6, ejercicio 6 (bienvenida al profesor):** uso 1. Los alumnos hacen `acquire()` sobre un semáforo a 0 y el profesor, al llegar, hace `release()` para todos.
> - **Hoja 6, tarea de los 7 hilos (P1 → P2, P3, P4 → P5 → P6, P7):** uso 1 con varios semáforos encadenados.
> - **Más ejercicios (robots de la cadena de montaje):** combina los usos 1, 2 y 3: un semáforo para las posiciones libres, uno por tipo de producto y un mutex para el contador de empaquetados.

### 10.2. MUTEX

Un **mutex** (*MUTual EXclusion*, exclusión mutua) es un **semáforo binario**: un semáforo inicializado a 1 que indica si un **único recurso** está libre u ocupado.

Con un mutex se resuelve directamente el problema de la sección crítica:

```text
Semáforo S = 1;     // compartido por todos los hilos

wait(S);
    SECCIÓN CRÍTICA
signal(S);
```

> **Ejemplo real:** la **llave del baño** de una cafetería. Solo hay una: quien la tiene entra y, al salir, la devuelve para que pueda entrar el siguiente.

> **📂 Material de clase**
> - **Ejemplo `11.AccesoServidor` (uso 2):** cuatro terminales acceden a un servidor web e incrementan un contador de accesos. Un semáforo con 1 permiso protege la sección crítica: es la versión con semáforos de lo que en el apartado 10.4 se hace con `synchronized`.
> - **Hoja 6, ejercicios 1 y 2:** los ejercicios 1 y 2 de la Hoja 4, resueltos con un mutex en lugar de `synchronized`.
> - **Hoja 6, ejercicio 4 (túnel de un solo carril):** solo un coche dentro del túnel a la vez.

### 10.3. MONITORES

Con los semáforos, es **el programador** quien tiene que escribir `wait` y `signal` en el orden correcto. Si olvida un `signal`, los demás hilos quedan bloqueados para siempre.

Un **monitor** es un mecanismo de más alto nivel que proporciona exclusión mutua de forma **automática**: cuando un hilo ejecuta uno de los métodos protegidos del monitor, ningún otro hilo puede ejecutar ningún método protegido de ese mismo monitor.

> **Ejemplo real:** el semáforo es una **llave** que tienes que acordarte de devolver. El monitor es una **puerta que se cierra sola al entrar y se abre sola al salir**: no te la puedes dejar abierta por error.

En Java, **cada objeto tiene un monitor**, que se utiliza mediante la palabra clave `synchronized`. Hay dos formas de usarla:

- **Métodos sincronizados.**
- **Sentencias (bloques) sincronizadas.**

### 10.4. MÉTODOS SINCRONIZADOS

Basta con añadir `synchronized` en la declaración del método:

```java
public synchronized void incrementar() {
    c++;
}
```

- Cuando un hilo llama a un método `synchronized` de un objeto, **adquiere automáticamente el monitor** de ese objeto.
- Mientras lo tiene, ningún otro hilo puede ejecutar **ningún método `synchronized` de ese mismo objeto**: tiene que esperar (estado `BLOCKED`).
- Al salir del método, el monitor se libera automáticamente, **incluso si se produce una excepción**.
- Si el método es `static synchronized`, el monitor que se usa es el de la clase.

> **Sobre los constructores:** no se pueden declarar `synchronized` (da error de compilación). Tampoco hace falta: mientras se construye un objeto, solo el hilo que lo está creando tiene acceso a él.

### 10.5. SENTENCIAS SINCRONIZADAS

Permiten sincronizar **solo un fragmento** de un método, indicando además **qué objeto** se usa como cerrojo:

```java
private final Object cerrojo = new Object();

public void incrementar() {
    // ... código que no toca datos compartidos ...
    synchronized (cerrojo) {
        c++;                 // solo esta parte es sección crítica
    }
    // ... más código que no toca datos compartidos ...
}
```

Es una **sincronización de grano fino**: si un método tiene 50 líneas y solo una accede a datos compartidos, no tiene sentido hacer esperar a los demás hilos durante las 50.

> **Ejemplo real:** en lugar de cerrar **toda la tienda** mientras alguien se prueba ropa, se cierra **solo el probador**.

**Sincronización reentrante:** un hilo puede volver a adquirir un monitor **que ya tiene**. Por ejemplo, si un método `synchronized` llama a otro método `synchronized` del mismo objeto, el hilo entra sin bloquearse a sí mismo.

> Si ya estás dentro del probador con la llave, no tienes que salir y hacer cola para volver a entrar.

#### ¿Método sincronizado o bloque sincronizado?

| Situación | Qué usar |
|---|---|
| Hay que proteger **un método** del recurso compartido que usan varios hilos. | Método sincronizado. |
| Hay que proteger **varias operaciones** sobre un mismo objeto, o solo una parte del código. | Bloque sincronizado sobre ese objeto. |
| No se puede modificar la clase del recurso compartido. | Bloque sincronizado en el código del hilo: `synchronized (recurso) { ... }`. |

> **📂 Material de clase**
> - **Ejemplo `7.EjemploSincronizado`:** el contador del apartado 8 con el método `incContador()` declarado `synchronized`. Ahora el contador avanza de 1 a 12 sin repetir valores.
> - **Ejemplo `7.EjemploSincronizadoObjeto`:** el mismo contador, pero sin tocar la clase `Contador`: es el hilo el que hace `synchronized (cont) { cont.incContador(1); }`.
> - **Ejemplos `7.2.ConSincronizar` (método) y `7.4.ConSincronizarObj` (bloque):** las versiones corregidas de `7.1` y `7.3`.
> - **Hoja 4, ejercicios 1, 4 y 6:** contadores compartidos (n hilos, accesos a un servidor web, incrementar y decrementar). Son variantes del [Ejemplo 6](#ejemplo-6-condición-de-carrera-con-un-contador-y-sus-soluciones).
> - **Hoja 4, ejercicios 5 y 7 (cuenta bancaria):** ingresos y retiradas sobre una cuenta compartida. El ejercicio 7 es el mismo problema que el [Ejemplo 5](#ejemplo-5-condición-de-carrera-la-última-entrada): comprobar el saldo y retirar deben estar en la misma sección crítica.
> - **Hoja 4, ejercicio 2 (Quijote y Hamlet):** dos hilos escriben palabra a palabra en el mismo fichero. Sin sincronizar, las frases se mezclan.

> **Ojo con `sleep()` dentro de `synchronized`:** mientras un hilo duerme dentro de un método o bloque sincronizado, **no suelta el monitor**, y los demás hilos tienen que esperar. En el ejemplo `7.EjemploSincronizado` se hace a propósito para que se note el efecto, pero en un programa real conviene dormir **fuera** de la sección crítica. Es una de las reglas del problema de los fumadores.

### 10.6. CONDICIONES: `wait()` Y `notify()`

A veces, un hilo que está dentro de una sección crítica **no puede continuar** hasta que se cumpla una condición, y esa condición **solo puede cambiarla otro hilo** desde su propia sección crítica.

Si el hilo se quedara esperando con el monitor ocupado, el otro hilo **nunca podría entrar** a cambiar la condición: sería un interbloqueo. La solución es que el hilo que no puede seguir **libere temporalmente el monitor** mientras espera.

| Método | Qué hace |
|---|---|
| `wait()` | El hilo **libera el monitor** y se queda bloqueado hasta que otro hilo le avise. |
| `notify()` | **Despierta a un hilo** que esté en `wait()` sobre el mismo objeto. |
| `notifyAll()` | Despierta a **todos** los hilos que estén en `wait()` sobre el mismo objeto. |

```java
public synchronized void esperarCondicion() throws InterruptedException {
    while (!condicion) {    // mientras no pueda continuar...
        wait();             // ...libero el monitor y espero
    }
    // aquí la condición ya se cumple: continúo con la sección crítica
}

public synchronized void cumplirCondicion() {
    condicion = true;
    notifyAll();            // aviso a los que esperaban
}
```

Tres reglas importantes:

1. **Se comprueba la condición con `while`, no con `if`.** Al despertar, el hilo debe volver a comprobarla, porque otro hilo puede haberse adelantado.
2. `wait()`, `notify()` y `notifyAll()` **solo pueden llamarse dentro de código `synchronized`** sobre ese objeto. Si no, se lanza `IllegalMonitorStateException`.
3. `wait()` puede lanzar `InterruptedException`, así que hay que capturarla o declararla.

> **Ejemplo real: una panadería.** Un cliente llega y el mostrador está vacío. En vez de quedarse plantado en la puerta impidiendo pasar al panadero, se aparta y espera (`wait()`). El panadero saca pan, lo coloca y avisa (`notifyAll()`). El cliente vuelve a mirar si hay pan (por si otro cliente se lo ha llevado) y compra. Es el problema clásico **productor-consumidor**, que puedes ver en el [Ejemplo 9](#ejemplo-9-productor-consumidor-la-panadería).

#### Diferencia entre `sleep()` y `wait()`

| | `sleep()` | `wait()` |
|---|---|---|
| **Quién lo llama** | Cualquier hilo, en cualquier sitio. | Solo dentro de código `synchronized`. |
| **¿Suelta el monitor?** | **No.** Los demás hilos siguen esperando. | **Sí.** Otros hilos pueden entrar mientras espera. |
| **¿Cuándo despierta?** | Al pasar el tiempo indicado. | Cuando otro hilo hace `notify()` o `notifyAll()` (o al pasar el tiempo, si se indicó). |
| **Para qué sirve** | Pausar o simular que una tarea tarda. | Esperar a que se cumpla una condición. |

> **📂 Material de clase**
> - **Ejemplo `8.ProductorConsumidor`:** dos productores y dos consumidores comparten un `Recipiente` que solo guarda un valor. `llenar()` espera con `wait()` mientras está lleno y `vaciar()` espera mientras está vacío. Los dos avisan con `notifyAll()`.
> - **Hoja 5, ejercicio 1 (buzón de correo):** es el mismo esquema que `8.ProductorConsumidor`, con mensajes de texto. La clase `BuzonCorreo` es el monitor.
> - **Hoja 5, ejercicio 2 (jardín con dos puertas):** un contador de personas que entran y salen.
> - **Hoja 5, ejercicio 3 (array con lector y escritor):** un monitor que alterna escrituras y lecturas del array de forma indefinida.
> - **Hoja 7 (búfer de 6 caracteres):** productor-consumidor con un búfer de varias posiciones, como el mostrador de la panadería.
> - **Hoja 8 (repaso):** productor-consumidor en el que el recurso compartido es un fichero.
> - **Problema de los fumadores:** un tabaquero (productor) y tres fumadores (consumidores) sincronizados con un monitor, `wait()` y `notifyAll()`. Las reglas del enunciado (`synchronized` solo en el monitor, nada de `sleep()` dentro) resumen las buenas prácticas de este apartado.

#### 📝 Actividades

> **Actividad 13. Semáforos en la vida real**.  
> 
> Indica con qué valor inicializarías un semáforo para controlar cada situación, y si sería un mutex:
> - Una sala de estudio de la biblioteca con 20 puestos.
> - El único baño de un tren.
> - Un centro de lavado con 4 boxes.
> - Una impresora compartida por toda la clase.

> **Actividad 14. Sigue el semáforo**.  
> 
> Un semáforo controla las 2 pistas de una pista de pádel y empieza con valor 2. Llegan cuatro parejas (A, B, C y D) en ese orden y luego la pareja A termina. Completa una tabla con el valor del semáforo y quién está jugando y quién esperando después de cada acción.

> **Actividad 15. Arregla la reserva**.  
> 
> Modifica el método `reservar()` de la Actividad 12 para que sea seguro cuando lo usan varios hilos a la vez. Hazlo de dos formas: con un **método sincronizado** y con un **bloque sincronizado**. ¿Cuál es mejor en este caso? ¿Por qué?

[Volver a Inicio](../README.md)

---

## 11. PROGRAMACIÓN MULTIHILO

La **programación multihilo** consiste en dividir una tarea entre varios hilos que se ejecutan a la vez y cooperan para resolverla.

- Puede haber **más hilos que núcleos**: en ese caso, se turnan (apartado 7).
- El número de núcleos limita cuántos hilos se ejecutan **realmente a la vez**.

### Fases de diseño

Son las mismas fases que en la programación multiproceso de la Unidad 1. Lo que cambia es el mecanismo de comunicación:

#### 1. Descomposición funcional

Identificar las tareas que debe realizar la aplicación y las relaciones entre ellas.

> **Ejemplo:** un videojuego necesita leer los controles, calcular las físicas, dibujar la pantalla, reproducir el sonido y comunicarse con el servidor.

#### 2. Partición

Repartir las tareas entre los hilos y decidir qué datos van a compartir.

- La comunicación entre hilos se hace **a través de memoria**, que es muy rápida.
- **Pero** cada dato compartido es una posible fuente de problemas de sincronización. Conviene compartir solo lo imprescindible.

#### 3. Implementación

Programar los hilos con `Thread` o `Runnable` y proteger los datos compartidos con mecanismos de sincronización: `synchronized`, semáforos, `wait()`/`notify()`, clases atómicas…

### Multiproceso y multihilo

| | Multiproceso (Unidad 1) | Multihilo (Unidad 2) |
|---|---|---|
| **Unidades que cooperan** | Procesos | Hilos de un mismo proceso |
| **Memoria** | Separada | Compartida |
| **Comunicación** | Streams, pipes, sockets, ficheros | Variables y objetos |
| **Velocidad de comunicación** | Más lenta | Muy rápida |
| **Riesgo principal** | Bloqueos en la comunicación | Condiciones de carrera |
| **Si una parte falla** | Las demás siguen | Puede caer todo el proceso |

> **📂 Material de clase**
> - **Examen de los globos:** aplica las tres fases de diseño. Hay dos tipos de hilo (los que hinchan y los que pinchan) y un recurso compartido, `Globos`, que actúa como monitor. Limita a 3 los globos que se hinchan a la vez y despierta con `notifyAll()` a los hilos dormidos.
> - **Ejercicios resumen del periodo extraordinario:** recopilan un ejercicio de cada bloque de la unidad (creación, `join()`, prioridades, sección crítica, semáforos y monitores). Sirven como repaso final.

#### 📝 Actividades

> **Actividad 16. Diseña una aplicación multihilo**.  
> 
> Una aplicación de **videollamadas** debe capturar la cámara, capturar el micrófono, enviar los datos por la red, recibir los datos del otro usuario y mostrarlos en pantalla, y permitir escribir en el chat. Aplica las tres fases de diseño:
> - Enumera las tareas (descomposición funcional).
> - Decide qué hilos crearías y qué datos compartirían (partición).
> - Indica qué datos compartidos necesitarían sincronización y por qué.

[Volver a Inicio](../README.md)

---

## 💻 Ejemplos

### Ejemplo 1: Tres formas de crear un hilo

```java
public class CrearHilos {

    static class Saludo implements Runnable {
        @Override
        public void run() {
            System.out.println("Hola desde " + Thread.currentThread().getName());
        }
    }

    static class SaludoThread extends Thread {
        @Override
        public void run() {
            System.out.println("Hola desde " + getName());
        }
    }

    public static void main(String[] args) {
        // 1. Con Runnable
        Thread h1 = new Thread(new Saludo(), "Hilo-Runnable");
        h1.start();

        // 2. Heredando de Thread
        SaludoThread h2 = new SaludoThread();
        h2.setName("Hilo-Thread");
        h2.start();

        // 3. Con una lambda
        Thread h3 = new Thread(
                () -> System.out.println("Hola desde " + Thread.currentThread().getName()),
                "Hilo-Lambda");
        h3.start();

        System.out.println("Hola desde " + Thread.currentThread().getName());
    }
}
```

Salida de una ejecución:

```text
Hola desde Hilo-Thread
Hola desde Hilo-Runnable
Hola desde main
Hola desde Hilo-Lambda
```

Hay **cuatro hilos**: el principal (`main`) y los tres creados. El orden de los mensajes **cambia de una ejecución a otra**, porque lo decide el planificador.

<br>

### Ejemplo 2: `start()` frente a `run()`

```java
public class StartRun {
    public static void main(String[] args) {
        Runnable tarea = () ->
                System.out.println("Me ejecuta: " + Thread.currentThread().getName());

        Thread hilo = new Thread(tarea);

        hilo.run();     // llamada a un método normal
        hilo.start();   // creación de un hilo nuevo
    }
}
```

Salida:

```text
Me ejecuta: main
Me ejecuta: Thread-0
```

- `hilo.run()` **no crea ningún hilo**: ejecuta el código de `run()` como un método normal, dentro del hilo `main`.
- `hilo.start()` crea un hilo nuevo (`Thread-0`) y es ese hilo el que ejecuta `run()`.

> **Error típico:** llamar a `run()` en lugar de `start()`. El programa compila y funciona, pero todo se ejecuta en un solo hilo.

<br>

### Ejemplo 3: Esperar a otros hilos con `join()`

Dos hilos preparan la cena a la vez y el hilo principal espera a que terminen los dos antes de anunciar que está lista.

```java
public class PrepararCena {
    public static void main(String[] args) throws InterruptedException {

        Thread ensalada = new Thread(() -> {
            try {
                Thread.sleep(1000);          // tarda 1 segundo
            } catch (InterruptedException e) {
                return;
            }
            System.out.println("Ensalada lista");
        });

        Thread carne = new Thread(() -> {
            try {
                Thread.sleep(2000);          // tarda 2 segundos
            } catch (InterruptedException e) {
                return;
            }
            System.out.println("Carne lista");
        });

        ensalada.start();
        carne.start();

        System.out.println("¿Carne en marcha? " + carne.isAlive());

        ensalada.join();   // espera a que termine la ensalada
        carne.join();      // espera a que termine la carne

        System.out.println("¿Carne en marcha? " + carne.isAlive());
        System.out.println("¡A cenar!");
    }
}
```

Salida:

```text
¿Carne en marcha? true
Ensalada lista
Carne lista
¿Carne en marcha? false
¡A cenar!
```

Los dos platos se preparan **a la vez**: el programa tarda unos 2 segundos, no 3. Sin los `join()`, el mensaje "¡A cenar!" aparecería antes de que los platos estuvieran listos.

<br>

### Ejemplo 4: Cancelar una descarga con `interrupt()`

```java
public class Descarga {
    public static void main(String[] args) throws InterruptedException {

        Thread descarga = new Thread(() -> {
            for (int i = 10; i <= 100; i += 10) {
                try {
                    Thread.sleep(500);       // simula la descarga de un trozo
                } catch (InterruptedException e) {
                    System.out.println("Descarga cancelada al " + (i - 10)
                            + "%. Borrando archivo parcial.");
                    return;                  // el hilo decide terminar
                }
                System.out.println("Descargado " + i + "%");
            }
            System.out.println("Descarga completada");
        });

        descarga.start();

        Thread.sleep(1800);                  // el usuario espera un poco...
        System.out.println("El usuario pulsa Cancelar");
        descarga.interrupt();                // ...y cancela

        descarga.join();
        System.out.println("Fin del programa");
    }
}
```

Salida:

```text
Descargado 10%
Descargado 20%
Descargado 30%
El usuario pulsa Cancelar
Descarga cancelada al 30%. Borrando archivo parcial.
Fin del programa
```

El hilo principal no "mata" la descarga: le **avisa** con `interrupt()`. El `sleep()` del hilo de descarga lanza `InterruptedException`, y es el propio hilo el que decide terminar de forma ordenada.

<br>

### Ejemplo 5: Condición de carrera: la última entrada

Queda una entrada y dos personas intentan comprarla a la vez. El `sleep()` simula el tiempo que tarda el pago.

```java
public class Entradas {
    static int entradasLibres = 1;

    static void comprar(String cliente) {
        if (entradasLibres > 0) {
            try {
                Thread.sleep(100);           // procesando el pago...
            } catch (InterruptedException e) {
                return;
            }
            entradasLibres--;
            System.out.println(cliente + " ha comprado una entrada. Quedan: " + entradasLibres);
        } else {
            System.out.println(cliente + ": entradas agotadas");
        }
    }

    public static void main(String[] args) throws InterruptedException {
        Thread ana  = new Thread(() -> comprar("Ana"));
        Thread luis = new Thread(() -> comprar("Luis"));
        ana.start();
        luis.start();
        ana.join();
        luis.join();
    }
}
```

Salida:

```text
Luis ha comprado una entrada. Quedan: -1
Ana ha comprado una entrada. Quedan: 0
```

Los dos hilos comprueban `entradasLibres > 0` **antes** de que ninguno la decremente, así que los dos compran. Se ha vendido una entrada que no existía.

**Solución:** convertir el método en sección crítica con `synchronized`:

```java
static synchronized void comprar(String cliente) {
    // mismo código
}
```

Salida:

```text
Ana ha comprado una entrada. Quedan: 0
Luis: entradas agotadas
```

Ahora solo un hilo puede estar dentro de `comprar()` a la vez: el segundo espera a que el primero termine y, cuando entra, ya no quedan entradas.

<br>

### Ejemplo 6: Condición de carrera con un contador y sus soluciones

Un hilo suma 1 cien mil veces y otro resta 1 cien mil veces. El resultado debería ser 0.

#### Versión 1: sin sincronizar

```java
public class Carrera {
    static int cuenta = 0;

    public static void main(String[] args) throws InterruptedException {
        Thread sumador  = new Thread(() -> { for (int i = 0; i < 100000; i++) cuenta++; });
        Thread restador = new Thread(() -> { for (int i = 0; i < 100000; i++) cuenta--; });

        sumador.start();
        restador.start();
        sumador.join();
        restador.join();

        System.out.println("Resultado: " + cuenta + " (debería ser 0)");
    }
}
```

Salida de dos ejecuciones:

```text
Resultado: -29386 (debería ser 0)
Resultado: 1246 (debería ser 0)
```

Cada ejecución da un valor distinto: es la condición de carrera del apartado 8.1, repetida miles de veces.

#### Versión 2: con `volatile` (no funciona)

```java
static volatile int cuenta = 0;
```

```text
Resultado: -10819 (debería ser 0)
```

`volatile` garantiza que los hilos **vean** el valor actualizado, pero `cuenta++` sigue siendo de tres pasos y no es atómico.

#### Versión 3: con métodos sincronizados

```java
static int cuenta = 0;

static synchronized void sumar()  { cuenta++; }
static synchronized void restar() { cuenta--; }

// los hilos llaman a sumar() y restar() en lugar de cuenta++ y cuenta--
Thread sumador  = new Thread(() -> { for (int i = 0; i < 100000; i++) sumar(); });
Thread restador = new Thread(() -> { for (int i = 0; i < 100000; i++) restar(); });
```

```text
Resultado: 0 (debería ser 0)
```

#### Versión 4: con `AtomicInteger`

```java
static AtomicInteger cuenta = new AtomicInteger(0);

Thread sumador  = new Thread(() -> { for (int i = 0; i < 100000; i++) cuenta.incrementAndGet(); });
Thread restador = new Thread(() -> { for (int i = 0; i < 100000; i++) cuenta.decrementAndGet(); });

System.out.println("Resultado: " + cuenta.get() + " (debería ser 0)");
```

```text
Resultado: 0 (debería ser 0)
```

| Versión | ¿Resultado correcto? | Motivo |
|---|---|---|
| Sin sincronizar | ❌ | `cuenta++` no es atómico. |
| `volatile` | ❌ | Solo garantiza visibilidad, no atomicidad. |
| `synchronized` | ✅ | Solo un hilo a la vez puede modificar `cuenta`. |
| `AtomicInteger` | ✅ | El incremento es atómico. |

<br>

### Ejemplo 7: Semáforo: el parking

Un parking tiene 3 plazas y llegan 5 coches. Cada coche está aparcado 1 segundo.

```java
import java.util.concurrent.Semaphore;

public class Parking {
    static Semaphore plazas = new Semaphore(3);

    static void aparcar(String coche) {
        try {
            System.out.println(coche + " llega al parking");
            plazas.acquire();                // wait: espera si no hay plazas
            System.out.println(coche + " ENTRA");
            Thread.sleep(1000);              // tiempo aparcado
            System.out.println(coche + " SALE");
            plazas.release();                // signal: libera la plaza
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }

    public static void main(String[] args) {
        for (int i = 1; i <= 5; i++) {
            String coche = "Coche " + i;
            new Thread(() -> aparcar(coche)).start();
        }
    }
}
```

Salida de una ejecución:

```text
Coche 2 llega al parking
Coche 1 llega al parking
Coche 3 llega al parking
Coche 5 llega al parking
Coche 4 llega al parking
Coche 2 ENTRA
Coche 3 ENTRA
Coche 1 ENTRA
Coche 2 SALE
Coche 3 SALE
Coche 4 ENTRA
Coche 1 SALE
Coche 5 ENTRA
Coche 4 SALE
Coche 5 SALE
```

Llegan los 5 coches, pero solo entran 3. Los otros dos esperan en `acquire()` y no entran hasta que algún coche sale y hace `release()`. Nunca hay más de 3 coches dentro a la vez.

<br>

### Ejemplo 8: Interbloqueo: el tenedor y el cuchillo

```java
public class Interbloqueo {
    static final Object tenedor  = new Object();
    static final Object cuchillo = new Object();

    public static void main(String[] args) {

        Thread ana = new Thread(() -> {
            synchronized (tenedor) {
                System.out.println("Ana coge el tenedor");
                try { Thread.sleep(100); } catch (InterruptedException e) { return; }
                System.out.println("Ana espera el cuchillo...");
                synchronized (cuchillo) {
                    System.out.println("Ana come");
                }
            }
        });

        Thread luis = new Thread(() -> {
            synchronized (cuchillo) {
                System.out.println("Luis coge el cuchillo");
                try { Thread.sleep(100); } catch (InterruptedException e) { return; }
                System.out.println("Luis espera el tenedor...");
                synchronized (tenedor) {
                    System.out.println("Luis come");
                }
            }
        });

        ana.start();
        luis.start();
    }
}
```

Salida:

```text
Ana coge el tenedor
Luis coge el cuchillo
Ana espera el cuchillo...
Luis espera el tenedor...
```

El programa **se queda colgado para siempre**, sin ningún mensaje de error. Hay que detenerlo a mano (en Eclipse, con el botón rojo *Terminate*).

- Ana tiene el tenedor y espera el cuchillo.
- Luis tiene el cuchillo y espera el tenedor.
- Ninguno suelta lo que tiene hasta comer, así que ninguno come.

**Solución:** que todos los hilos cojan los recursos **en el mismo orden**. Si Luis también cogiera primero el tenedor y después el cuchillo, el que no consiguiera el tenedor esperaría sin tener nada, y el otro podría comer.

<br>

### Ejemplo 9: Productor-consumidor: la panadería

Un panadero (productor) pone panes en un mostrador con capacidad para 3. Dos clientes (consumidores) compran.

- Si el mostrador está **lleno**, el panadero espera.
- Si el mostrador está **vacío**, los clientes esperan.

```java
public class Panaderia {

    static class Mostrador {
        private int panes = 0;
        private final int capacidad = 3;

        public synchronized void poner(int n) throws InterruptedException {
            while (panes == capacidad) {     // mostrador lleno
                wait();                      // el panadero espera
            }
            panes++;
            System.out.println("Panadero pone el pan " + n + ". En el mostrador: " + panes);
            notifyAll();                     // avisa a los clientes
        }

        public synchronized void comprar(String cliente) throws InterruptedException {
            while (panes == 0) {             // mostrador vacío
                System.out.println(cliente + " espera: no hay pan");
                wait();                      // el cliente espera
            }
            panes--;
            System.out.println(cliente + " compra un pan. Quedan: " + panes);
            notifyAll();                     // avisa al panadero
        }
    }

    public static void main(String[] args) {
        Mostrador mostrador = new Mostrador();

        Thread panadero = new Thread(() -> {
            try {
                for (int i = 1; i <= 6; i++) {
                    Thread.sleep(500);       // tarda en hacer cada pan
                    mostrador.poner(i);
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });

        Runnable cliente = () -> {
            try {
                for (int i = 0; i < 3; i++) {
                    mostrador.comprar(Thread.currentThread().getName());
                    Thread.sleep(300);
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        };

        panadero.start();
        new Thread(cliente, "Ana").start();
        new Thread(cliente, "Luis").start();
    }
}
```

Inicio de una ejecución:

```text
Ana espera: no hay pan
Luis espera: no hay pan
Panadero pone el pan 1. En el mostrador: 1
Ana compra un pan. Quedan: 0
Luis espera: no hay pan
Ana espera: no hay pan
Panadero pone el pan 2. En el mostrador: 1
Luis compra un pan. Quedan: 0
...
```

Fíjate en que **Luis espera dos veces seguidas**: cuando el panadero pone el pan 1, se despiertan Ana y Luis, pero Ana se lo lleva primero. Luis vuelve a comprobar la condición del `while`, ve que no hay pan y vuelve a esperar. Si se hubiera usado `if` en lugar de `while`, Luis habría intentado comprar un pan que ya no existía.

### Resumen

- Un hilo se crea con `Runnable` (recomendado) o heredando de `Thread`, y se arranca con `start()`.
- `run()` contiene el código del hilo; llamarlo directamente no crea ningún hilo.
- `join()` espera a que otro hilo termine, `sleep()` duerme el hilo actual e `interrupt()` le avisa de que debe parar.
- El orden de ejecución de los hilos no está garantizado.
- Cuando varios hilos modifican datos compartidos, se producen condiciones de carrera.
- `synchronized` convierte un método o un bloque en sección crítica.
- `volatile` garantiza visibilidad, pero no atomicidad; `AtomicInteger` ofrece operaciones atómicas.
- `Semaphore` limita el número de hilos que usan un recurso a la vez.
- `wait()` y `notifyAll()` permiten que un hilo espere una condición sin bloquear a los demás.

[Volver a Inicio](../README.md)

---

## 12. MAPA CONCEPTUAL

```text
PROGRAMACIÓN MULTIHILO
│
├── Hilo
│   ├── Secuencia de ejecución dentro de un proceso
│   ├── Hilo principal (main)
│   ├── Comparte: código, datos, recursos
│   └── Propio: contador de programa, registros, pila
│
├── Ventajas
│   ├── Capacidad de respuesta
│   ├── Compartición de recursos
│   ├── Menor coste que un proceso
│   └── Paralelismo real
│
├── Estados
│   ├── Nuevo (NEW)
│   ├── Listo / En ejecución (RUNNABLE)
│   ├── Bloqueado (BLOCKED, WAITING, TIMED_WAITING)
│   └── Terminado (TERMINATED)
│
├── Hilos en Java
│   ├── Creación
│   │   ├── implements Runnable
│   │   ├── extends Thread
│   │   └── Lambda
│   └── Gestión
│       ├── start()
│       ├── join()
│       ├── sleep()
│       ├── yield()
│       ├── interrupt()
│       └── isAlive()
│
├── Planificación
│   ├── Apropiativa
│   ├── Tiempo compartido
│   └── Prioridades (solo sugerencia)
│
├── Problemas de concurrencia
│   ├── Condición de carrera
│   ├── Inconsistencia de memoria
│   ├── Inanición
│   ├── Interbloqueo
│   └── Bloqueo activo
│
├── Sincronización
│   ├── Síncrona / asíncrona
│   ├── Condiciones de Bernstein
│   ├── Operación atómica
│   └── Sección crítica
│       ├── Exclusión mutua
│       ├── Progreso
│       └── Espera limitada
│
├── Mecanismos de sincronización
│   ├── Semáforos (Semaphore)
│   │   ├── Ordenar hilos (valor 0)
│   │   ├── Sección crítica (valor 1)
│   │   └── Limitar accesos (valor N)
│   ├── Mutex
│   └── Monitores (synchronized)
│       ├── Métodos sincronizados
│       ├── Sentencias sincronizadas
│       └── Condiciones: wait(), notify(), notifyAll()
│
└── Programación multihilo
    ├── Descomposición funcional
    ├── Partición
    └── Implementación
```

---

## 13. IDEAS CLAVE

- Un **hilo** es una secuencia de ejecución dentro de un proceso; un proceso puede tener varios hilos.
- Los hilos de un proceso **comparten** código, datos y recursos, pero cada uno tiene su **propia pila**, registros y contador de programa.
- Los procesos se comunican por streams; los hilos, a través de la **memoria compartida**.
- En Java, un hilo se crea con `Runnable` o `Thread` y se arranca con `start()`, nunca llamando a `run()`.
- `join()` espera a otro hilo, `sleep()` duerme el actual, `yield()` cede la CPU e `interrupt()` le pide a un hilo que pare.
- El **orden de ejecución** de los hilos lo decide el planificador y no está garantizado.
- Compartir datos entre hilos provoca **condiciones de carrera**, inconsistencias de memoria, inanición, interbloqueos y bloqueos activos.
- Una **sección crítica** es el código que accede a datos compartidos y debe ejecutarse de uno en uno.
- Los **semáforos**, los **mutex** y los **monitores** son mecanismos para proteger las secciones críticas.
- En Java, `synchronized` implementa monitores; `wait()` y `notifyAll()` permiten esperar a que se cumpla una condición.
- `volatile` garantiza **visibilidad**, no **atomicidad**.

---

<small>Material de estudio elaborado a partir del Capítulo 2 de Programación de Servicios y Procesos.</small>
