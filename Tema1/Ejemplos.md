---
unit_title: "Unidad 1. Programación multiproceso."
unidad: 1
seccion: ejemplos
---

Ejemplos completos y probados que explican paso a paso la [teoría](Apuntes.md) y sirven de ayuda para resolver las 💻 hojas de ejercicios, disponibles en Classroom. En cada ejemplo se indica el apartado de teoría que amplía y la hoja con la que ayuda.

## Índice

- [Ejemplo 1: Lanzar Paint y esperar a que termine](#ejemplo-1-lanzar-paint-y-esperar-a-que-termine)
- [Ejemplo 2: Mismo programa, pero crear un `ProcessBuilder` vacío y usar `command()`](#ejemplo-2-mismo-programa-pero-crear-un-processbuilder-vacío-y-usar-command)
- [Ejemplo 3: Esperar, destruir el proceso y obtener su estado](#ejemplo-3-esperar-destruir-el-proceso-y-obtener-su-estado)
- [Ejemplo 4: Leer texto con BufferedReader y aplicarlo a un proceso hijo](#ejemplo-4-leer-texto-con-bufferedreader-y-aplicarlo-a-un-proceso-hijo)
- [Ejemplo 5: Redirigir la salida del proceso hijo a un fichero](#ejemplo-5-redirigir-la-salida-del-proceso-hijo-a-un-fichero)
- [Ejemplo 6: Enviar datos a un proceso hijo](#ejemplo-6-enviar-datos-a-un-proceso-hijo)
- [Ejemplo 7: Comunicar el resultado con el código de retorno](#ejemplo-7-comunicar-el-resultado-con-el-código-de-retorno)
- [Ejemplo 8: Directorio de trabajo y variables de entorno](#ejemplo-8-directorio-de-trabajo-y-variables-de-entorno)

---

## Ejemplo 1: Lanzar Paint y esperar a que termine

Teoría relacionada: [9.1. ProcessBuilder](Apuntes.md#91-processbuilder) y [9.3. Esperar al proceso hijo](Apuntes.md#93-esperar-al-proceso-hijo)

💻 Te ayuda con: Hoja 1.1

Todas las versiones realizan la misma tarea: ejecutar Paint, esperar a que el usuario lo cierre y mostrar el código con el que ha terminado.

La diferencia entre ellas está en cómo se gestionan las excepciones y en cómo se obtiene el código de salida.

### Excepciones que pueden generarse

El método `start()` de `ProcessBuilder` puede lanzar una `IOException`. Esta excepción se produce, por ejemplo, cuando el sistema no puede encontrar o ejecutar el programa indicado.

El método `waitFor()` de `Process` puede lanzar una `InterruptedException`. Esta excepción se produce si el hilo que está esperando a que termine el proceso hijo es interrumpido.

### Versión 1: sin `try-catch`

En esta versión, el método `main` no captura las excepciones. En su lugar, las declara con `throws` para que las gestione quien llame al método.

```java
public static void main(String[] args) throws IOException, InterruptedException {
    ProcessBuilder pb = new ProcessBuilder("mspaint.exe");
    Process proceso = pb.start();

    System.out.println("Paint abierto. Esperando a que se cierre...");

    int codigo = proceso.waitFor();

    System.out.println("Terminó con código: " + codigo);
}
```

Si ocurre una `IOException` o una `InterruptedException`, el programa se detiene y muestra el error. Es la versión más sencilla, pero no permite controlar qué hacer cuando falla la ejecución o la espera.

### Versión 2: capturando solo `InterruptedException`

En esta versión se captura la excepción que puede lanzar `waitFor()`. La `IOException` sigue declarándose con `throws`.

```java
public static void main(String[] args) throws IOException {
    ProcessBuilder pb = new ProcessBuilder("mspaint.exe");
    Process proceso = pb.start();

    try {
        System.out.println("Paint abierto. Esperando a que se cierre...");

        int codigo = proceso.waitFor();

        System.out.println("Terminó con código: " + codigo);

    } catch (InterruptedException ex) {
        System.err.println("La espera del proceso fue interrumpida: " + ex.getMessage());
        Thread.currentThread().interrupt();
    }
}
```

Cuando se captura una `InterruptedException`, es buena práctica restaurar el estado de interrupción del hilo con `Thread.currentThread().interrupt()`. Así no se pierde la información de que otro hilo solicitó la interrupción.

### Versión 3: capturando `IOException` y `InterruptedException`

Esta versión captura las dos excepciones que pueden producirse: la que puede lanzar `start()` y la que puede lanzar `waitFor()`.

```java
public static void main(String[] args) {
    ProcessBuilder pb = new ProcessBuilder("mspaint.exe");
    Process proceso = null;

    try {
        proceso = pb.start();

        System.out.println("Paint abierto. Esperando a que se cierre...");

        int codigo = proceso.waitFor();

        System.out.println("Terminó con código: " + codigo);

    } catch (IOException ex) {
        System.err.println("Error al iniciar el proceso: " + ex.getMessage());

    } catch (InterruptedException ex) {
        System.err.println("La espera del proceso fue interrumpida: " + ex.getMessage());
        Thread.currentThread().interrupt();
    }
}
```

Esta es la versión más completa para un programa sencillo, porque distingue dos situaciones diferentes: un fallo al intentar ejecutar el proceso y una interrupción mientras se espera a que termine.

### Diferencia entre `waitFor()` y `exitValue()`

El método `waitFor()` bloquea el proceso padre hasta que el proceso hijo termina. Además, devuelve directamente el código de salida del hijo.

```java
int codigo = proceso.waitFor();

System.out.println("El proceso terminó con el código: " + codigo);
```

El método `exitValue()` también devuelve el código de salida, pero solo puede utilizarse cuando el proceso ya ha terminado. Si se llama mientras el proceso sigue en ejecución, lanza una `IllegalThreadStateException`.

```java
proceso.waitFor();

int codigo = proceso.exitValue();

System.out.println("El proceso terminó con el código: " + codigo);
```

Por tanto, la forma más directa es utilizar el valor devuelto por `waitFor()`. La forma con `exitValue()` también es correcta, pero solo después de haber llamado a `waitFor()` o cuando se sabe con seguridad que el proceso ya ha finalizado.

### Ejemplo comparativo

```java
public static void main(String[] args) {
    ProcessBuilder pb = new ProcessBuilder("mspaint.exe");
    Process proceso = null;

    try {
        proceso = pb.start();

        System.out.println("Esperando a que se cierre Paint...");

        int codigoConWaitFor = proceso.waitFor();

        int codigoConExitValue = proceso.exitValue();

        System.out.println("Código obtenido con waitFor(): " + codigoConWaitFor);
        System.out.println("Código obtenido con exitValue(): " + codigoConExitValue);

    } catch (IOException ex) {
        System.err.println("No se pudo iniciar el proceso: " + ex.getMessage());

    } catch (InterruptedException ex) {
        System.err.println("La espera fue interrumpida.");
        Thread.currentThread().interrupt();
    }
}
```

En este ejemplo, `waitFor()` espera a que Paint se cierre y devuelve su código de salida. Después, `exitValue()` consulta ese mismo código, ya que el proceso ha terminado.

<br>

---

## Ejemplo 2: Mismo programa, pero crear un `ProcessBuilder` vacío y usar `command()`

Teoría relacionada: [9.1. ProcessBuilder](Apuntes.md#91-processbuilder)

💻 Te ayuda con: Hoja 1.1

```java
public static void main(String[] args) {
    ProcessBuilder pb = new ProcessBuilder();
    pb.command("mspaint.exe");
    Process proceso = null;

    try {
        proceso = pb.start();

        System.out.println("Esperando a que se cierre Paint...");

        int codigo = proceso.waitFor();

        System.out.println("El proceso terminó con el código: " + codigo);

    } catch (IOException ex) {
        System.err.println("No se pudo iniciar el proceso: " + ex.getMessage());

    } catch (InterruptedException ex) {
        System.err.println("La espera fue interrumpida.");
        Thread.currentThread().interrupt();
    }
}
```

<br>

---

## Ejemplo 3: Esperar, destruir el proceso y obtener su estado

Teoría relacionada: [8.3. Terminación forzada](Apuntes.md#83-terminación-forzada)

💻 Te ayuda con: Hoja 1.1

```java
public static void main(String[] args) {
    ProcessBuilder pb = new ProcessBuilder();
    pb.command("mspaint.exe");
    Process proceso = null;

    try {
        proceso = pb.start();

        System.out.println("Esperando 2 segundos antes de cerrar Paint...");
        Thread.sleep(2000);

        System.out.println("Solicitando el cierre de Paint...");
        proceso.destroy();

        int codigo = proceso.waitFor();

        System.out.println("El proceso terminó con el código: " + codigo);

    } catch (IOException ex) {
        System.err.println("No se pudo iniciar el proceso: " + ex.getMessage());

    } catch (InterruptedException ex) {
        System.err.println("La espera fue interrumpida.");
        Thread.currentThread().interrupt();
    }
}
```

### Orden de ejecución: `sleep()` → `destroy()` → `waitFor()`

1. `Thread.sleep(2000)`: el hilo principal de Java espera aproximadamente 2 segundos, mientras Paint sigue ejecutándose.
2. `proceso.destroy()`: transcurrida la pausa, Java solicita la terminación de Paint.
3. `proceso.waitFor()`: Java espera a que Paint termine realmente y obtiene su código de salida. Esta espera es necesaria porque `destroy()` no garantiza que el proceso termine inmediatamente.

Los **2 segundos** son la espera antes de solicitar el cierre, no el tiempo máximo que puede durar el proceso. Si Paint no termina tras `destroy()`, `waitFor()` puede quedarse esperando indefinidamente.

<br>

---

## Ejemplo 4: Leer texto con BufferedReader y aplicarlo a un proceso hijo

Teoría relacionada: [10. Entrada, salida y streams](Apuntes.md#10-entrada-salida-y-streams)

💻 Te ayuda con: Hoja 1.2

### 1. Leer una línea del teclado

```java
public static void main(String[] args) {
    try (BufferedReader lector = new BufferedReader(
            new InputStreamReader(System.in))) {

        System.out.print("Escribe tu nombre: ");

        String nombre = lector.readLine();

        System.out.println("Hola, " + nombre);

    } catch (IOException ex) {
        System.err.println("Error al leer: " + ex.getMessage());
    }
}
```

El lector se construye combinando tres elementos:

- `System.in`: proporciona la entrada estándar, normalmente el teclado.
- `InputStreamReader`: convierte los bytes recibidos en caracteres.
- `BufferedReader`: permite leer el texto por líneas.

La instrucción `lector.readLine()` lee una línea y la guarda en `nombre`. Después, el programa muestra el saludo.

El `try` con recursos cierra automáticamente el lector al salir del bloque. En este caso, también cierra `System.in`, por lo que no debe utilizarse después para seguir leyendo del teclado.

### 2. Leer la salida estándar de un proceso hijo

```java
public static void main(String[] args) {
    ProcessBuilder pb = new ProcessBuilder();
    pb.command("cmd.exe", "/c", "dir");
    Process proceso = null;

    try {
        proceso = pb.start();

        try (BufferedReader lector = new BufferedReader(
                new InputStreamReader(proceso.getInputStream()))) {

            String linea;

            while ((linea = lector.readLine()) != null) {
                System.out.println(linea);
            }
        }

        int codigo = proceso.waitFor();

        System.out.println("El proceso terminó con el código: " + codigo);

    } catch (IOException ex) {
        System.err.println(
                "Error al iniciar el proceso o leer su salida: "
                + ex.getMessage());

    } catch (InterruptedException ex) {
        System.err.println("La espera fue interrumpida.");
        Thread.currentThread().interrupt();
    }
}
```

La estructura del lector es la misma que en el ejemplo anterior. Solo cambia el **origen** de los datos: en lugar de `System.in`, utilizamos `proceso.getInputStream()`.

Este método permite recibir la salida estándar del hijo. Aunque se llame `getInputStream()`, representa la salida del hijo porque es la información que el padre recibe como entrada.

El proceso puede generar varias líneas, por lo que utilizamos un bucle:

```java
while ((linea = lector.readLine()) != null) {
    System.out.println(linea);
}
```

En cada repetición se lee una línea, se guarda en `linea` y se muestra. El bucle termina cuando `readLine()` devuelve `null`, indicando que se ha alcanzado el final del flujo.

Después, `waitFor()` espera a que el proceso termine, si todavía no lo ha hecho, y obtiene su código de salida. Se lee antes la salida para evitar que el hijo se bloquee si se llena el espacio disponible para almacenarla.

<br>

---

## Ejemplo 5: Redirigir la salida del proceso hijo a un fichero

Teoría relacionada: [10.1. Redirecciones](Apuntes.md#101-redirecciones)

💻 Te ayuda con: Hojas 1.2 y 1.4

```java
import java.io.File;
import java.io.IOException;

public class RedirigirSalida {
    public static void main(String[] args) throws IOException {
        ProcessBuilder pb = new ProcessBuilder("cmd.exe", "/c", "dir");
        pb.redirectOutput(new File("salida.txt"));

        Process process = pb.start();

        try {
            int estado = process.waitFor();
            System.out.println("El proceso terminó con el código: " + estado);
        } catch (InterruptedException e) {
            System.err.println("Se interrumpió la espera del proceso.");
            Thread.currentThread().interrupt();
        }
    }
}
```

`redirectOutput()` redirige el `stdout` del proceso hijo al fichero `salida.txt`. De esta forma, la salida normal del comando no aparece en la consola, sino que se guarda en el fichero.

<br>

---

## Ejemplo 6: Enviar datos a un proceso hijo

Teoría relacionada: [10.2. Escribir en la entrada del proceso hijo](Apuntes.md#102-escribir-en-la-entrada-del-proceso-hijo)

💻 Te ayuda con: Hoja 1.2

En este ejemplo hay dos programas. El hijo, `ContarPalabras`, lee frases por su entrada estándar y escribe cuántas palabras tiene cada una. El padre, `EnviarFrases`, le envía dos frases y muestra sus respuestas.

### Proceso hijo

```java
package ejemplos;

import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;

public class ContarPalabras {
    public static void main(String[] args) throws IOException {
        BufferedReader lector = new BufferedReader(new InputStreamReader(System.in));
        String linea;
        while ((linea = lector.readLine()) != null) {
            int palabras = linea.isBlank() ? 0 : linea.trim().split("\\s+").length;
            System.out.println(palabras + " palabras");
        }
    }
}
```

El hijo lee hasta que `readLine()` devuelve `null`, es decir, hasta que el padre cierra su entrada.

### Proceso padre

```java
package ejemplos;

import java.io.BufferedReader;
import java.io.BufferedWriter;
import java.io.IOException;
import java.io.InputStreamReader;
import java.io.OutputStreamWriter;

public class EnviarFrases {
    public static void main(String[] args) {
        String[] frases = {"Hola mundo", "Programación de servicios y procesos"};

        try {
            Process proceso = new ProcessBuilder(
                    "java", "-cp", "bin", "ejemplos.ContarPalabras").start();

            try (BufferedWriter escritor = new BufferedWriter(
                         new OutputStreamWriter(proceso.getOutputStream()));
                 BufferedReader lector = new BufferedReader(
                         new InputStreamReader(proceso.getInputStream()))) {

                for (String frase : frases) {
                    escritor.write(frase);
                    escritor.newLine();
                    escritor.flush();
                    System.out.println("\"" + frase + "\": " + lector.readLine());
                }
            }   // al salir del try se cierra el escritor: el hijo recibe el fin de entrada

            int codigo = proceso.waitFor();
            System.out.println("El proceso hijo terminó con el código: " + codigo);

        } catch (IOException ex) {
            System.err.println("Error de comunicación con el proceso: " + ex.getMessage());
        } catch (InterruptedException ex) {
            System.err.println("La espera fue interrumpida.");
            Thread.currentThread().interrupt();
        }
    }
}
```

Salida:

```text
"Hola mundo": 2 palabras
"Programación de servicios y procesos": 5 palabras
El proceso hijo terminó con el código: 0
```

Por cada frase, el padre la escribe, hace `flush()` para que llegue al hijo y lee la respuesta. El `try` con recursos cierra el escritor antes de llamar a `waitFor()`; así el hijo termina su bucle y el padre no se queda esperando.

<br>

---

## Ejemplo 7: Comunicar el resultado con el código de retorno

Teoría relacionada: [9.3. Esperar al proceso hijo](Apuntes.md#93-esperar-al-proceso-hijo)

💻 Te ayuda con: Hoja 1.4

El hijo, `ValidarEdad`, recibe una edad como argumento y no escribe nada: comunica el resultado únicamente con su código de retorno. El padre, `ComprobarEdad`, interpreta ese código.

### Proceso hijo

```java
package ejemplos;

public class ValidarEdad {
    public static void main(String[] args) {
        if (args.length == 0) {
            System.exit(1);                 // no se ha indicado la edad
        }
        try {
            int edad = Integer.parseInt(args[0]);
            if (edad < 18) {
                System.exit(3);             // menor de edad
            }
        } catch (NumberFormatException ex) {
            System.exit(2);                 // no es un número
        }
        System.exit(0);                     // mayor de edad
    }
}
```

### Proceso padre

```java
package ejemplos;

import java.io.IOException;

public class ComprobarEdad {
    public static void main(String[] args) {
        String edad = "16";

        try {
            Process proceso = new ProcessBuilder(
                    "java", "-cp", "bin", "ejemplos.ValidarEdad", edad).start();
            int codigo = proceso.waitFor();

            switch (codigo) {
                case 0 -> System.out.println("Acceso permitido");
                case 1 -> System.out.println("No se ha indicado la edad");
                case 2 -> System.out.println("La edad no es un número");
                case 3 -> System.out.println("Acceso denegado: menor de edad");
                default -> System.out.println("Código desconocido: " + codigo);
            }
        } catch (IOException ex) {
            System.err.println("Error al iniciar el proceso: " + ex.getMessage());
        } catch (InterruptedException ex) {
            System.err.println("La espera fue interrumpida.");
            Thread.currentThread().interrupt();
        }
    }
}
```

Salida:

```text
Acceso denegado: menor de edad
```

Con la edad `"30"` se muestra *Acceso permitido*; con `"abc"`, *La edad no es un número*.

<br>

---

## Ejemplo 8: Directorio de trabajo y variables de entorno

Teoría relacionada: [9.4. Configurar el entorno del proceso hijo](Apuntes.md#94-configurar-el-entorno-del-proceso-hijo)

💻 Te ayuda con: Hoja 1.3

```java
import java.io.File;
import java.io.IOException;

public class EntornoHijo {
    public static void main(String[] args) {
        ProcessBuilder pb = new ProcessBuilder("cmd", "/c", "echo %SALUDO% & cd");

        pb.directory(new File("C:\\Windows"));                  // directorio de trabajo del hijo
        pb.environment().put("SALUDO", "Hola desde el padre");  // variable de entorno del hijo
        pb.inheritIO();                                         // la salida del hijo va a la consola

        try {
            int codigo = pb.start().waitFor();
            System.out.println("Código de retorno: " + codigo);
        } catch (IOException ex) {
            System.err.println("Error al iniciar el proceso: " + ex.getMessage());
        } catch (InterruptedException ex) {
            System.err.println("La espera fue interrumpida.");
            Thread.currentThread().interrupt();
        }
    }
}
```

Salida:

```text
Hola desde el padre
C:\Windows
Código de retorno: 0
```

El comando `echo %SALUDO%` muestra el valor de la variable de entorno que ha definido el padre, y `cd` muestra el directorio de trabajo del hijo. Ninguno de los dos cambios afecta al programa Java: su directorio de trabajo sigue siendo el del proyecto.
