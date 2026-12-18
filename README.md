# Dentro de la CPU · simulador del ciclo de instrucción

Simulador interactivo de los capítulos 1 y 2 de **InsideCPU**: una CPU de acumulador de 8 bits (4 bits de código de operación + 4 de dirección) conectada a una memoria de 16 celdas.

El ciclo de instrucción se presenta como en Stallings (*Organización y arquitectura de computadores*, cap. 12): **ciclo de búsqueda** (captación) y **ciclo de ejecución**. Interpretar (decodificar) el código de operación es el primer paso del ciclo de ejecución.

Abrilo en: https://ruiz-jose.github.io/insidecpu-simulador/

## Cómo se usa

- **Controles arriba.** La barra de arriba queda fija aunque bajes por la página. Tiene ⟲ (volver al principio), ◀ Paso, ▶ Reproducir, Paso ▶, la velocidad, las preguntas y la voz.
- **Línea de tiempo.** Está debajo de los controles y tiene un color por etapa: presentación, ciclo de búsqueda y ciclo de ejecución. Los puntos marcan las preguntas. Tocá un paso para saltar a él.
- **Esquema y narración.** El esquema de la CPU y la memoria va con la narración al costado (en el celular, abajo). Las pestañas **1 · Búsqueda** y **2 · Ejecución** se encienden según la etapa en curso, y los registros que intervienen se resaltan con el color de la etapa.
- **Microoperaciones.** Debajo de las pestañas aparece la lista de microoperaciones de la etapa en curso (por ejemplo, en la búsqueda: `MAR ← PC`, `MBR ← M[MAR]`, `PC ← PC + 1`, `IR ← MBR`). Las ya hechas llevan un punto lleno y la actual está resaltada; tocá una para ir a ese paso.
- **Atajos de teclado.** Barra espaciadora para reproducir o pausar, y flechas ← → para avanzar o retroceder un paso.
- **Laboratorio.** Más abajo podés elegir un ejemplo (sumar, restar, cuenta regresiva) o escribir tu propio programa celda por celda, y ejecutarlo.
- **Repertorio de instrucciones.** También más abajo están las instrucciones: HALT, LOAD, STORE, ADD, SUB, JMP y JZ.

## Capítulo 2: saltos y bucles

El ejemplo **Cuenta regresiva (bucle)** acompaña el capítulo 2. Abrilo directo en: https://ruiz-jose.github.io/insidecpu-simulador/?programa=bucle

El programa es `LOAD 15 · SUB 14 · STORE 15 · JZ 5 · JMP 1 · HALT`, con la celda 14 = 1 y la celda 15 = 3: resta 1 hasta llegar a 0 y da tres vueltas.

- **Flecha de salto.** Cuando JMP o JZ cambian el PC, una flecha curva sobre la memoria va de la celda del salto a la celda destino.
- **La bandera Z.** En JZ, el `Z=` del acumulador se resalta: en rojo si vale 0 (no salta) y en verde si vale 1 (salta).
- **Contador de vueltas.** Mientras el programa está dentro del bucle, la etiqueta del ciclo dice en qué vuelta va (por ejemplo, «Ciclo de instrucción n.º 5 · JMP 1 · vuelta 1»).
- El parámetro `?programa=` también acepta `suma` y `resta`.

## Capítulo 3: del ensamblador al código máquina

Abajo del laboratorio está la sección **Escribilo en ensamblador**. Abrila directo, con el programa del capítulo: https://ruiz-jose.github.io/insidecpu-simulador/?programa=bucle&vista=ensamblador

- **Editor de ensamblador.** Se escribe una instrucción por línea (`LOAD 15`), con etiquetas (`bucle:` … `JMP bucle`) y datos con su dirección (`15: 3`). Lo que sigue a `;` es un comentario.
- **Ensamblar.** Traduce cada línea a su byte y muestra el listado: dirección, ensamblador y código máquina, con el código de operación en ámbar y la dirección en celeste, como en el IR. Las etiquetas se reemplazan por su dirección (`JZ fin → JZ 5`) y aparece la tabla de símbolos. Si hay errores, los marca en su línea y no toca la memoria.
- **Desensamblar la tabla.** Hace el camino inverso: traduce el contenido de la memoria a ensamblador.

- En la tabla del laboratorio, la columna **En bits** también separa por colores el código de operación y la dirección.

## Capítulo 4: la ALU por dentro

Debajo del ensamblador está la sección **La ALU por dentro**. Abrila directo: https://ruiz-jose.github.io/insidecpu-simulador/?vista=alu

- **La suma en columnas.** Se eligen dos números (0 a 255) y la operación, y la ALU suma bit a bit como en la escuela, pero en binario. Cada columna es un sumador completo: la fila de arriba muestra el acarreo que pasa a la columna de la izquierda.
- **Paso ▶ / Todo.** Resuelve un bit por vez, con el mensaje de cada columna («Bit 2: 1 + 0 + 1 = 10 → escribo 0 y me llevo 1»), o los ocho de una vez.
- **255 + 1 = 0.** El acarreo que sale del bit 7 se marca en rojo y se pierde: los números dan la vuelta, como un cuentakilómetros (módulo 256).
- **La resta.** Para SUB, el segundo número pasa por NOT y el acarreo inicial es 1 (complemento a dos): 3 − 1 = 3 + 1111 1110 + 1 = 2.
- **La bandera Z.** Si el resultado es 0, la compuerta NOR de los 8 bits enciende Z, la que usa JZ.
- **Conectada al programa.** Cuando la animación de arriba ejecuta ADD o SUB, la cuenta aparece sola en la ALU.

## Capítulo 5: la Unidad de Control por dentro

Debajo de la ALU está la sección **La Unidad de Control por dentro**. Abrila directo: https://ruiz-jose.github.io/insidecpu-simulador/?vista=uc

- **Señales de control.** Diez lámparas (cargar MAR, LEER, ESCRIBIR, PC + 1, cargar IR, cargar MBR, cargar ACC, cargar PC, SUMAR, RESTAR) muestran qué órdenes da la Unidad de Control en el paso actual.
- **El reloj.** Un pulso por paso: el recuadro marca en qué paso (T0, T1, …) está la instrucción, junto con su código de operación.
- **La tabla de microinstrucciones.** Cada fila es un paso de la instrucción actual con sus unos y ceros; la fila en curso se resalta. ADD 15 tarda 9 pasos (T0–T8) y enciende LEER dos veces: en T1 trae la instrucción y en T6 el dato.
- **Conectada al programa.** Se actualiza sola al avanzar la animación de arriba, con cualquier programa del laboratorio.

## Capítulo 6: la memoria por dentro

Debajo de la Unidad de Control está la sección **La memoria por dentro**. Abrila directo: https://ruiz-jose.github.io/insidecpu-simulador/?vista=memoria

- **El latch.** Dos compuertas NOR en lazo con los botones SET y RESET. Encendé SET y apagalo: Q sigue en 1, porque el bit quedó trabado en el lazo. Con los dos encendidos aparece el estado prohibido.
- **El decodificador 4 → 16.** Los 4 bits del MAR encienden una sola de las 16 salidas, y se resalta esa fila de 8 bits de la memoria.
- **Leer y escribir.** Cuando el paso enciende LEER o ESCRIBIR, la fila elegida se ilumina con sus bits y la flecha hacia o desde el MBR. Con el programa de la suma, STORE 13 escribe 0000 1000 solo en la fila 13; las otras 15 no cambian.
- **Conectada al programa.** Se actualiza sola al avanzar la animación de arriba, con cualquier programa del laboratorio.

## Registros

El tamaño de cada registro sigue a su cantidad de bits: ACC, IR y MBR (8 bits) son iguales entre sí, y PC y MAR (4 bits) son más chicos. Arriba del bus interno están el IR, a la izquierda, y el MBR; debajo, el PC, a la izquierda, y el MAR.

- **ACC, IR y MBR** guardan palabras de 8 bits.
- **El ancho de cada bus muestra cuántos bits lleva**: el bus de datos y el bus interno (8 bits) se dibujan anchos, y el bus de direcciones y las conexiones del PC y del MAR (4 bits), angostos; cada uno tiene su marca «/8» o «/4». El dato que viaja también cambia de tamaño: una píldora grande para 8 bits y una chica para 4.
- **El IR muestra sus dos campos**: el código de operación (4 bits de mayor peso, en ámbar) y la dirección (4 bits de menor peso, en celeste). Al empezar la ejecución, el código de operación viaja por un cable directo a la Unidad de Control (es su única entrada; la Unidad de Control no toma datos del bus interno, solo manda señales por el bus de control), que lo decodifica; en el paso siguiente la dirección sale por el bus interno hacia el MAR (o hacia el PC, en JMP y JZ).
- **PC y MAR** guardan direcciones, de 4 bits, porque la memoria tiene 16 celdas.

Es un solo archivo, `index.html`, sin dependencias aparte de las fuentes de Google Fonts.
