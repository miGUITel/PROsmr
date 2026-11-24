# Cuaderno 2 de 5 · Decisiones y repetición

Seguimos practicando cómo **pedir datos, guardarlos en variables, calcular y mostrar resultados**. Primero resolverás problemas con las mismas herramientas del cuaderno 1. Después añadirás decisiones y aprenderás a repetir una operación.

## Cómo trabajar

Trabajaremos sin Internet, con los apuntes, los ejemplos locales y el apoyo del profesor.

1. Actualiza el repositorio cuando lo indique el profesor. Crea tus programas en una carpeta personal **fuera del repositorio**.
2. Guarda un programa independiente por propuesta, con el nombre indicado. El archivo y su clase pública deben tener el mismo nombre.
3. Antes de escribir, identifica los datos de entrada y calcula a mano qué debería salir con el ejemplo.
4. Construye por partes: consigue primero leer y mostrar un dato; después añade el cálculo y, cuando corresponda, la decisión o la repetición. **Compila y ejecuta después de cada cambio pequeño.**
5. Comprueba el ejemplo y las otras pruebas indicadas. Anota en un comentario de tu programa los datos de una prueba, el resultado esperado y el obtenido.

Los números de los ejemplos sirven para comprobar el programa. **Los resultados deben calcularse a partir de lo que se introduce por teclado**: el programa también tiene que funcionar cuando cambian esos datos.

### Materiales que puedes consultar

- [Cuaderno 1 · Datos, entradas y cálculos](../S07_RA1/S07_Cuaderno01_Datos_y_calculos.md).
- [Variables, operaciones y entrada/salida](../../guias/guia.md).
- [Apuntes sobre los elementos de un programa](../../apuntes/S03_RA1/S03_Apuntes_RA1.md).
- [Introducción a los condicionales](../../guias/condicional/condicional.md).
- [Bucles con while](../../guias/bucles/1while.md).
- [Apuntes de estructuras de control](../../apuntes/S05_RA3/S05_Apuntes_RA3.md).
- [Ejemplo local de excepciones para la ampliación guiada](../../ejemplos/S05_RA3/S05_Excepciones.java).

Puedes consultar y adaptar la estructura de un ejemplo local. Comprueba qué hace cada parte y utiliza los datos y las reglas del problema que estás resolviendo.

### Acuerdos para todos los problemas

- Puedes utilizar Scanner y println desde la primera propuesta.
- Los datos respetarán las condiciones del enunciado, salvo en los problemas que piden expresamente detectar una entrada incorrecta.
- Los ejemplos usan punto decimal. Si el Scanner de tu equipo espera coma, introduce los mismos valores con coma.
- No hace falta mostrar un número fijo de decimales. Se aceptan valores numéricamente equivalentes y pequeñas diferencias de redondeo.
- Los mensajes pueden variar si permiten reconocer los resultados y sus unidades.
- **El programa debe compilar y resolver el problema.** Comprueba ambas cosas.

### Recorrido

| Propuestas | Qué practicarás |
|---|---|
| 1–3 · Recuperar las bases | Lectura de textos y números, variables, constantes y operaciones. Programas secuenciales, como en el cuaderno 1. |
| 4–6 · Añadir una decisión | Mantener las bases anteriores y elegir entre dos respuestas con if/else. |
| 7–8 · Practicar la repetición | Repetir una comprobación o una pregunta con while, partiendo de programas pequeños. |
| 9–10 · Ampliación guiada | Controlar una entrada que no sea un número entero con try/catch y combinarlo con lo anterior. |

Las propuestas 1–6 forman el **recorrido esencial**. Las propuestas 7–8 se trabajan después, con apoyo cuando haga falta. Las propuestas 9–10 se realizan con el profesor a partir del ejemplo local.

Si te atascas, muestra qué parte compila, qué datos has probado y qué esperabas obtener. El control tendrá su propio enunciado.

---

## 1. Etiquetas para las cajas

**Archivo:** `C02_P01_EtiquetasCajas.java`

En un almacén se colocan **dos etiquetas en cada caja**. Pide el **nombre del lote**, que puede contener espacios, y el **número de cajas**, un entero no negativo. Muestra el nombre del lote, cuántas cajas tiene y cuántas etiquetas se necesitan. Guarda la cantidad de etiquetas por caja como una constante.

**Ejemplo de ejecución:**

```text
Nombre del lote: Material del taller
Numero de cajas: 7

Lote: Material del taller
Cajas: 7
Etiquetas necesarias: 14
```

**Otra prueba:** lote «Armario de repuestos» y cero cajas. Deben mostrarse el nombre completo, **0 cajas y 0 etiquetas**.

## 2. Dos descargas y una bolsa de datos

**Archivo:** `C02_P02_BolsaDatos.java`

Dispones de una bolsa de **1.000 MB** para descargar dos actualizaciones. Pide el **tamaño de la primera** y el **tamaño de la segunda**, en MB y con posibilidad de decimales. Muestra cuántos MB se consumen en total y cuántos quedan. Los tamaños serán no negativos y su suma no superará los 1.000 MB. Guarda el tamaño de la bolsa como una constante.

**Ejemplo de ejecución:**

```text
Primera actualizacion en MB: 175.5
Segunda actualizacion en MB: 224.5

Datos consumidos: 400.0 MB
Datos restantes: 600.0 MB
```

**Otra prueba:** dos actualizaciones de 450 y 550 MB. Se consumen **1.000 MB** y quedan **0 MB**.

## 3. Una licencia compartida

**Archivo:** `C02_P03_LicenciaCompartida.java`

Varias personas van a compartir a partes iguales el coste de una licencia. Pide el **precio total en euros**, que será no negativo y puede tener decimales, y el **número de personas**, un entero positivo. Muestra cuánto debe pagar cada persona, conservando los decimales que correspondan.

**Ejemplo de ejecución:**

```text
Precio total en euros: 45
Numero de personas: 6

Importe por persona: 7.5 euros
```

**Otra prueba:** una licencia de 10 euros compartida por cuatro personas. Cada una debe pagar **2,50 euros**. Prueba también con una sola persona.

## 4. ¿Puedo iniciar la actualización?

**Archivo:** `C02_P04_BateriaActualizacion.java`

Para este problema, una actualización necesita una batería con **al menos un 30 % de carga**. Pide el **porcentaje de batería**, un entero entre cero y cien. Cuando alcance el mínimo, muestra que se puede iniciar la actualización. En el otro caso, indica que hay que cargar la batería antes de actualizar.

**Ejemplo de ejecución:**

```text
Bateria en porcentaje: 22

Carga la bateria antes de actualizar.
```

**Otras pruebas:**

| Batería | Resultado esperado |
|---|---|
| 29 % | Hay que cargar antes de actualizar. |
| 30 % | Se puede iniciar la actualización. |
| 31 % | Se puede iniciar la actualización. |

## 5. ¿Cabe la copia?

**Archivo:** `C02_P05_CopiaCarpeta.java`

Pide el **espacio libre de una memoria en GB** y el **tamaño de una carpeta que quieres copiar en GB**. Ambos valores serán no negativos y pueden tener decimales.

Si hay espacio suficiente, muestra que la copia cabe y cuántos GB quedarán libres después. Si falta espacio, indica que la copia no cabe y cuántos GB faltan. Cuando el espacio libre y el tamaño de la carpeta sean iguales, la copia cabe y quedan cero GB libres.

**Ejemplo de ejecución:**

```text
Espacio libre en GB: 12.5
Tamano de la carpeta en GB: 18

La copia no cabe.
Espacio que falta: 5.5 GB
```

**Otras pruebas:**

| Espacio libre | Tamaño de la carpeta | Resultado esperado |
|---|---|---|
| 18 GB | 18 GB | La copia cabe; quedan 0 GB. |
| 20 GB | 7,5 GB | La copia cabe; quedan 12,5 GB. |

## 6. Clasificar un paquete

**Archivo:** `C02_P06_PesoPaquete.java`

Un taller envía varias piezas iguales. Pide el **número de piezas**, un entero positivo, y el **peso de una pieza en gramos**, un número positivo que puede tener decimales. Calcula y muestra el peso total de las piezas. Para este problema no se cuenta el peso de la caja.

La empresa de transporte considera ligero un envío de **hasta 1.000 gramos, incluidos**. Muestra «Envío ligero» cuando se cumpla esa condición y «Envío estándar» cuando se supere ese peso. Guarda el límite como una constante.

**Ejemplo de ejecución:**

```text
Numero de piezas: 8
Peso de una pieza en gramos: 125

Peso total: 1000.0 g
Envio ligero
```

**Otras pruebas:** nueve piezas de 125 gramos pesan **1.125 gramos** y requieren envío estándar. Ocho piezas de 100 gramos pesan **800 gramos** y corresponden a un envío ligero.

## 7. Comprobar varias baterías

**Archivo:** `C02_P07_BateriasRepetidas.java`

Un técnico quiere comprobar varias baterías con la misma regla de la propuesta 4: con **al menos un 30 %** se puede iniciar una actualización; con menos, hay que cargar antes.

El programa pedirá un **porcentaje de batería** y mostrará el aviso correspondiente. Después volverá a pedir otro porcentaje. Al introducir **−1**, terminará mostrando «Fin de las comprobaciones», sin emitir un diagnóstico para ese valor. Las entradas serán enteros entre cero y cien, o el −1 que indica el final.

Puedes partir de tu programa de la propuesta 4 y guardarlo con el nuevo nombre. Aquí se añade la repetición de una comprobación que ya conoces.

**Ejemplo de ejecución:**

```text
Bateria en porcentaje (-1 para terminar): 20
Carga la bateria antes de actualizar.
Bateria en porcentaje (-1 para terminar): 60
Puedes iniciar la actualizacion.
Bateria en porcentaje (-1 para terminar): -1
Fin de las comprobaciones.
```

**Otras pruebas:** introduce −1 como primer dato: debe aparecer únicamente la pregunta y el mensaje final. Prueba también la secuencia **0, 30 y −1**: la primera batería necesita carga y la segunda permite actualizar.

## 8. Elegir un puerto válido

**Archivo:** `C02_P08_PuertoValido.java`

Un equipo tiene **ocho puertos, numerados del 1 al 8**. Pide qué puerto se quiere utilizar. Si el número no corresponde a un puerto del equipo, muestra un aviso y vuelve a preguntar. Cuando se introduzca un puerto válido, muestra cuál se ha seleccionado y termina. En esta propuesta todas las entradas serán números enteros.

**Ejemplo de ejecución:**

```text
Puerto (1 a 8): 0
Ese puerto no existe. Vuelve a intentarlo.
Puerto (1 a 8): 10
Ese puerto no existe. Vuelve a intentarlo.
Puerto (1 a 8): 3
Puerto seleccionado: 3
```

**Otras pruebas:** introduce **8** como primer dato y comprueba que se acepta sin volver a preguntar. Haz lo mismo con **1**.

## 9. Una lectura que puede fallar · Ampliación guiada

**Archivo:** `C02_P09_LecturaPuerto.java`

Pide **una sola vez** el número de un puerto de un equipo con puertos del 1 al 8.

- Si se introduce un entero entre 1 y 8, muestra el puerto seleccionado.
- Si se introduce un entero fuera de ese intervalo, indica que ese puerto no existe.
- Si se introduce un dato que no se puede leer como entero, muestra «Escribe un número entero».

En los tres casos, termina mostrando «Fin de la comprobación». La entrada incorrecta debe quedar controlada, sin que aparezca una traza de error. Trabaja esta propuesta con el profesor y el ejemplo local de excepciones.

**Ejemplo de ejecución:**

```text
Puerto (1 a 8): tres
Escribe un numero entero.
Fin de la comprobacion.
```

**Otras pruebas:** comprueba por separado **3**, **0** y **8**. El cero debe producir el aviso de puerto inexistente; los otros dos valores son puertos válidos. Una entrada como **2.5** debe tratarse como un dato que no se puede leer como entero.

## 10. Seguir preguntando después de un error · Ampliación guiada

**Archivo:** `C02_P10_PuertoConReintento.java`

Amplía la selección de puerto para que el programa siga preguntando hasta recibir un **número entero entre 1 y 8**.

Si el dato no se puede leer como entero, muestra el aviso correspondiente y permite introducir otro dato. Si es un entero fuera del intervalo, indica que ese puerto no existe y vuelve a preguntar. Cuando el puerto sea válido, muestra el puerto seleccionado y «Fin de la comprobación».

La entrada errónea debe quedar consumida: el programa tiene que esperar un dato nuevo, en lugar de repetir el mismo error indefinidamente. Resuelve esta integración con apoyo del profesor.

**Ejemplo de ejecución:**

```text
Puerto (1 a 8): hola
Escribe un numero entero.
Puerto (1 a 8): 0
Ese puerto no existe. Vuelve a intentarlo.
Puerto (1 a 8): 5
Puerto seleccionado: 5
Fin de la comprobacion.
```

**Otras pruebas:** introduce **1** como primer dato. Después comprueba, en otra ejecución, la secuencia **2.5, −2 y 8**: debe avisar de los dos errores y aceptar finalmente el puerto 8.

---

## Antes de dar un programa por terminado

- [ ] El archivo y su clase pública tienen el mismo nombre.
- [ ] El programa compila y se ejecuta.
- [ ] Utiliza los datos introducidos por teclado y calcula los resultados.
- [ ] Muestra todas las respuestas que pide el problema, con sus unidades.
- [ ] He probado el ejemplo y otros datos.
- [ ] En las decisiones, he comprobado ambos casos y el valor del límite.
- [ ] En los bucles, he comprobado que puede terminar.
- [ ] Puedo explicar el cálculo, la decisión o la repetición que he utilizado.

Conserva un máximo de **diez archivos Java, uno por propuesta**. Las comprobaciones se anotan como comentarios en esos archivos; no hace falta un PDF ni una memoria adicional. El control individual se entregará según las instrucciones de su propio enunciado.
