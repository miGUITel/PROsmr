# Control 2 · Datos, cálculos y decisiones

Resuelve **tres problemas breves de Java**, con un programa independiente para cada uno. Puedes consultar tus apuntes, los cuadernos y los ejemplos de tu copia local del repositorio. Trabaja individualmente y sin Internet.

## Cómo trabajar

1. Actualiza tu copia cuando lo indique el profesor y abre el enunciado en VSCode.
2. Crea los programas en tu carpeta personal, **fuera del repositorio**. Utiliza los nombres indicados: el archivo y su clase pública deben tener el mismo nombre.
3. Empieza por leer y mostrar los datos. Después añade el cálculo o la decisión que corresponda. Compila y ejecuta tras cada cambio pequeño.
4. Comprueba el ejemplo de cada problema y las otras pruebas indicadas. Puedes utilizar Scanner y println desde el principio.

Los datos de entrada respetarán las condiciones del enunciado; no tienes que controlar entradas incorrectas. Los ejemplos usan punto decimal. Si tu Scanner espera coma, introduce los mismos valores con coma. Se aceptan resultados numéricamente equivalentes y pequeñas diferencias de redondeo. No se exige un número fijo de decimales ni mensajes idénticos a los del ejemplo, pero deben identificar claramente los resultados y sus unidades.

## 1. Duración de un vídeo

**Archivo:** `C02_01_DuracionVideo.java`

Pide el **título de un vídeo**, que puede contener espacios, sus **minutos completos**, un entero no negativo, y sus **segundos restantes**, un entero entre 0 y 59. Pide los datos en ese orden.

Cada minuto equivale a **60 segundos**. Guarda esa equivalencia como una constante. Calcula y muestra el título y la duración total del vídeo en segundos.

**Ejemplo de ejecución:**

```text
Titulo del video: Montaje del equipo
Minutos completos: 8
Segundos restantes: 35

Video: Montaje del equipo
Duracion total: 515 segundos
```

**Otras pruebas:** utiliza otro título con espacios. Con 0 minutos y 0 segundos, la duración debe ser **0 segundos**; con 1 minuto y 0 segundos, **60 segundos**.

## 2. Revisión de un equipo

**Archivo:** `C02_02_RevisionEquipo.java`

Para este problema, un equipo necesita una revisión cuando han transcurrido **90 días o más** desde la anterior.

Pide los **días transcurridos**, un entero no negativo. Guarda el límite de días como una constante. Si se alcanza o supera, muestra «Programar revisión»; en otro caso, muestra «No es necesaria todavía».

**Ejemplo de ejecución:**

```text
Dias desde la ultima revision: 120

Programar revision
```

**Otras pruebas:**

| Días transcurridos | Resultado esperado |
|---|---|
| 89 | No es necesaria todavía. |
| 90 | Programar revisión. |
| 91 | Programar revisión. |

## 3. Pedido de teclados

**Archivo:** `C02_03_PedidoTeclados.java`

Una tienda cobra **4,50 euros de envío** por un pedido de teclados cuando el importe de los teclados es **inferior a 50 euros**. A partir de **50 euros, incluidos**, el envío es gratuito.

Pide la **cantidad de teclados**, un entero positivo, y el **precio de cada teclado**, en euros y con posibilidad de decimales; será positivo. Todos los teclados del pedido tienen el mismo precio.

Calcula el importe de los teclados y decide cuánto cuesta el envío. **El límite de 50 euros se comprueba sobre el importe de los teclados, antes de añadir el envío.** Guarda el límite y el coste del envío como constantes. Para este problema no hay descuentos, impuestos ni otros cargos.

Muestra el importe de los teclados, los gastos de envío y el total que se debe pagar.

**Ejemplo de ejecución:**

```text
Cantidad de teclados: 4
Precio de cada teclado en euros: 12

Importe de los teclados: 48.0 euros
Gastos de envio: 4.5 euros
Total a pagar: 52.5 euros
```

**Otras pruebas:**

| Cantidad | Precio por teclado | Importe de los teclados | Envío | Total |
|---|---|---|---|---|
| 5 | 10 euros | 50 euros | 0 euros | 50 euros |
| 5 | 11 euros | 55 euros | 0 euros | 55 euros |
| 3 | 9,50 euros | 28,50 euros | 4,50 euros | 33 euros |

## Entrega y valoración

Sube a Aula Virtual **un máximo de tres archivos `.java`**, uno por problema, con los nombres indicados. No entregues capturas, PDF, memoria ni archivos adicionales. Las pruebas y los comentarios que quieras aportar irán dentro de esos mismos archivos.

**Para que un ejercicio se tenga en cuenta, su archivo debe compilar.** Si solo completas una parte, entrega una versión que compile con lo que hayas conseguido. Que un archivo no compile no invalida los otros ejercicios.

Se comprobará que los programas leen y utilizan los datos introducidos, realizan los cálculos pedidos y distinguen correctamente los casos de las decisiones. Mostrar los resultados del ejemplo sin calcularlos no resuelve el problema.

Se aplica la rúbrica general:

| Calificación | Criterio |
|---|---|
| 0 | **No entregado.** |
| 3 | **La mayoría de las respuestas son incorrectas.** La tarea presenta errores importantes que muestran una comprensión insuficiente de los contenidos o dificultades para aplicar los procedimientos trabajados. |
| 6 | **La mayoría de las respuestas son correctas.** Se demuestra una comprensión general de los contenidos y una aplicación adecuada de los procedimientos, aunque quedan errores u omisiones por corregir. |
| 9 | **Todo correcto.** La tarea responde de forma completa y correcta a lo solicitado, con explicaciones claras y procedimientos bien aplicados. |
| 10 | **Todo correcto y con una aportación extra.** Además de resolver correctamente la tarea, el alumno incorpora una aportación propia y pertinente que enriquece el trabajo, como un ejemplo, una comprobación adicional o una reflexión razonada. |

Una aportación extra puede ser una prueba adicional pertinente, comentada en el programa con su resultado esperado y obtenido. No es necesario añadir bucles ni excepciones.
