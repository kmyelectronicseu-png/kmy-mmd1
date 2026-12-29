# Guía de usuario de KMY MMD-100

Esta guía describe la versión **1.4.1** de la aplicación KMY MMD-100 (diciembre de 2026).

KMY MMD-100 es un equipo de prueba para localizar averías en placas electrónicas. Sin alimentar la placa, aplica una pequeña señal de prueba al punto que usted toca con la sonda y dibuja la curva corriente-tensión de ese punto. Puede guardar las curvas de una placa en buen estado y compararlas con las de una placa averiada, o medir dos placas a la vez con dos sondas. El equipo incluye además un osciloscopio de dos canales y un multímetro.

## Parte A: Introducción

### 1. Para qué sirve el equipo

Puede usar el equipo para tres fines distintos.

**En la prueba de curva**, el equipo aplica una señal de prueba, que usted ajusta con precisión, a un punto de una placa sin alimentación y dibuja la curva característica corriente-tensión (V-I) de ese punto. Cada componente, como una resistencia, un condensador, una bobina o un diodo, da una curva propia. Así resulta más fácil distinguir la curva de un componente en buen estado de la de uno averiado.

**Con el registro de tarjeta y la prueba de tarjeta**, usted carga en la aplicación la foto de una placa en buen estado y mide y guarda sus puntos uno tras otro. Al probar otra placa averiada, la aplicación compara cada punto, en orden, con la placa de referencia guardada y señala sobre la foto de la placa los puntos cuya curva no coincide. También puede obtener los resultados como un informe de Excel y revisar con él, de forma conjunta, el componente o la zona averiada de la placa.

**El osciloscopio y el multímetro**, por su parte, sirven para observar señales y medir tensiones en circuitos en funcionamiento, es decir, alimentados. En estos dos modos el equipo no aplica ninguna señal: solo mide.

> **Advertencia:** Antes de empezar una prueba de curva, desconecte la alimentación de la placa y asegúrese de que sus condensadores se han descargado. Hacer una prueba de curva en una placa alimentada puede dañar el KMY MMD-100. En los modos osciloscopio y multímetro, no aplique más de ±50 V a las sondas. Las tensiones por encima de este límite también dañan el equipo. Para más información técnica, consulte la [hoja de datos](https://github.com/kmyelectronicseu-png/kmy-mmd1/blob/main/docs/pdf/kmy-mmd100-datasheet-tr.pdf) (en turco).

### 2. El equipo y sus conexiones

![Vista general del equipo](images/es/device-overview.jpg)

El panel frontal tiene cuatro bornes banana de 4 mm, compatibles con las puntas de prueba estándar de multímetro. Los dos bornes exteriores son **Sonda 1** y **Sonda 2**, y los dos centrales son masa (**GND**). Conecte un extremo de la placa o del componente que va a medir a la línea de señal y el otro a la línea GND; de lo contrario, no podrá medir la característica corriente-tensión. Al hacer una prueba de tarjeta o un registro de tarjeta, le recomendamos conectar de forma fija la sonda GND del equipo a la GND de la placa y desplazar la sonda de señal por los puntos de medición. Esto le facilita bastante el trabajo.

En el panel trasero están la entrada del adaptador de 12 V y el puerto USB-C. El puerto USB-C sirve tanto para la comunicación como para actualizar el software del equipo. El equipo se alimenta solo desde el adaptador de 12 V. El lado USB-C cuenta con aislamiento galvánico.

### 3. Qué necesita

Para que el equipo funcione basta con el adaptador de 12 V que enviamos con él. Si lo va a usar con un ordenador, necesita Windows 10 o Windows 11 de 64 bits y un cable USB.

La aplicación de ordenador puede conectarse al equipo tanto por cable USB como por Wi-Fi. Cuando la aplicación no está conectada al equipo por USB, el Wi-Fi del equipo se activa solo. Tal como sale de la caja, el equipo emite una red sin contraseña llamada **KMY MMD-100**. Puede conectar su teléfono u ordenador a esa red y conectarse al equipo desde la aplicación. Para cambiar los ajustes de Wi-Fi, consulte la sección 17.

Si lo va a usar con un teléfono o una tableta, necesita Android 7.0 o posterior y un procesador ARM de 64 bits. La aplicación móvil se conecta al equipo solo por Wi-Fi.

## Parte B: Instalación y primera conexión

### 4. Instalar la aplicación

#### Windows

1. Abra la [página de la última versión](https://github.com/kmyelectronicseu-png/kmy-mmd1/releases/latest).
2. Descargue y ejecute el archivo **KMY-MMD-100-Kurulum.exe**.
3. Elija el idioma de instalación. Esta elección solo afecta a las pantallas de instalación; el idioma de la aplicación puede cambiarlo después en **Ajustes**.
4. Complete los pasos. La aplicación se instala en la carpeta `%LocalAppData%\Programs\KMY MMD-100`.

#### Android

1. Descargue y abra el archivo **KMY-MMD-100-Mobil.apk** desde la misma página.
2. Si el teléfono pide permiso, active la opción «Permitir desde esta fuente» y complete la instalación.

La aplicación móvil se conecta al equipo solo por Wi-Fi. Las funciones de medición, comparación y prueba de tarjeta son las mismas que en el ordenador. No puede actualizar el software del equipo desde el teléfono; para ello necesita un ordenador y un cable USB.

### 5. Primera conexión con el equipo

Conecte el adaptador de 12 V al equipo. Conecte el equipo al ordenador con el cable USB y abra la aplicación **KMY MMD-100**. Elija el puerto COM del equipo en la lista superior y pulse **Conectar**.

Después de recibir alimentación, el equipo tarda unos 13-15 segundos en prepararse. Durante ese tiempo no se pueden usar la salida de prueba ni la selección de modo. Tenga en cuenta este tiempo al conectarse al equipo.

Si aparece un error de conexión justo después de enchufar el cable, espere unos segundos y vuelva a intentarlo. Si no se soluciona, desenchufe el adaptador y vuelva a enchufarlo. Si el problema continúa, escríbanos a [kmyelectronics.eu@gmail.com](mailto:kmyelectronics.eu@gmail.com). Todos nuestros datos de contacto están en la sección 22.

### 6. Primera medición

Para la primera prueba, tome una resistencia de valor conocido, entre 100 Ω y 10 kΩ.

1. Conecte un extremo de la resistencia a **Sonda 1** y el otro al borne **GND** de al lado.
2. Ponga **Voltaje** en **Bajo** y **Rango de Corriente** en **Medio**.
3. Pulse el botón **Salida** para activar la salida.
4. En el gráfico verá una línea inclinada que pasa por el centro. En la ficha de resultados, debajo del gráfico, aparece la impedancia de la resistencia, con un ángulo cercano a 0°.
5. Para terminar la medición, pulse de nuevo **Salida**.

Las curvas características de otros componentes electrónicos están en la sección 9.

## Parte C: Prueba de curva

### 7. Cómo funciona la prueba de curva

![Ventana principal](images/es/main-window.png)

A la izquierda de la ventana principal están los ajustes de medición; en el centro, el gráfico; y a la derecha, las pestañas **Comparación**, **Registro de Tarjeta** y **Prueba de Tarjeta**.

El equipo aplica una tensión senoidal entre los dos extremos a los que está conectada la sonda y, al mismo tiempo, mide la corriente que circula. El gráfico representa la corriente frente a la tensión. Una resistencia forma una línea inclinada; un condensador y una bobina, una elipse; y un diodo, una línea que se quiebra en un punto.

La curva muestra el comportamiento característico que forman juntos todos los componentes que haya entre los dos extremos. Puede medir solo con **Sonda 1** o solo con **Sonda 2**, o usar las dos sondas a la vez en modo **Sincro**.

### 8. Ajustes básicos

La vista **Simple** tiene tres ajustes: tensión, frecuencia y rango de corriente. Para la tensión y la frecuencia hay cuatro opciones.

| Opción | Tensión (pico) | Frecuencia |
| :--- | :---: | :---: |
| **Bajo** | 2,5 V | 10 Hz |
| **Medio-1** | 5 V | 50 Hz |
| **Medio-2** | 10 V | 100 Hz |
| **Alto** | 15 V | 1000 Hz |

La tensión es el valor de pico de la señal de prueba. Con un componente que no conoce, se recomienda empezar a medir con la tensión más baja. Componentes como los diodos no conducen hasta alcanzar cierta tensión; si no ve un quiebre en la curva, suba la tensión un nivel.

La frecuencia cambia la forma de la curva en componentes como condensadores y bobinas. La curva de una resistencia, en cambio, no varía con la frecuencia. Por ejemplo, un condensador de 100 nF se ve casi como una línea fina a 10 Hz y se convierte en una elipse clara a 1000 Hz.

El rango de corriente determina con qué sensibilidad mide el equipo la corriente.

| Rango | Cuándo usarlo |
| :--- | :--- |
| **Sensible** | Úselo para medir condensadores, resistencias de valor alto y componentes que consumen muy poca corriente |
| **Medio** | Puede usarlo como rango de partida estándar con componentes que no conoce |
| **Alto** | Puede usarlo para probar resistencias de valor bajo, diodos en conducción y componentes que consumen mucha corriente |

Si los picos de la curva aparecen cortados, o en pantalla sale un aviso de que la señal está al límite, baje la tensión o cambie el rango de corriente. Con un componente que consume poca corriente, el rango **Alto** puede mostrar una línea recta horizontal. Si ocurre, cambie a **Sensible** y vuelva a medir. Una línea horizontal no indica por sí sola que el componente esté averiado.

### 9. Ficha de resultados y ejemplos de curvas

La ficha de resultados, debajo del gráfico, muestra la impedancia del punto medido, por ejemplo **Impedancia 1.00 kΩ ∠0°**. El primer número es el módulo de la impedancia y el número que sigue al signo ∠ es el ángulo de fase. El ángulo le da una idea del componente: en una resistencia sale cerca de 0°, en un condensador cerca de -90° y en una bobina cerca de +90°. Los ángulos intermedios indican que hay una resistencia junto con un condensador o una bobina.

Si no hay conexión entre los extremos, la ficha muestra **CIRCUITO ABIERTO**; si los extremos están en cortocircuito entre sí, muestra **CORTOCIRCUITO**. En los componentes que empiezan a conducir a partir de cierta tensión, como los diodos, debajo de la ficha aparece también el umbral de conducción, por ejemplo **Umbral de conducción 0.62 V @ 1 mA**.

Si quiere ver el circuito equivalente para la señal de prueba que aplica, active en la pestaña **Visibilidad** la opción **Circuito Equivalente**, que todavía está en fase BETA (sección 10).

El KMY MMD-100 siempre mide entre dos extremos. En un componente de tres patas, como un transistor o un MOSFET, usted sabe qué dos patas está midiendo; el equipo no puede saberlo. El resultado solo muestra la curva característica entre esas dos patas. Por eso, contar con los conocimientos técnicos necesarios para interpretar las mediciones es responsabilidad del propio usuario.

Los ejemplos siguientes muestran las formas de curva que encontrará al examinar componentes electrónicos habituales.

#### Resistencia

Da una línea inclinada que pasa por el centro. Cuanto menor es la resistencia, más vertical es la línea; cuanto mayor, más se tumba. Cambiar la frecuencia no cambia la línea.

![Curva de una resistencia](images/es/curve-resistor.png)

#### Condensador

Dibuja una elipse. Al subir la frecuencia la elipse se ensancha, y al bajarla se estrecha.

![Curva de un condensador](images/es/curve-capacitor.png)

#### Bobina

La bobina también dibuja una elipse, pero al contrario que el condensador: al subir la frecuencia la elipse se estrecha, y al bajarla se ensancha. Las bobinas de valor bajo tienen una impedancia muy baja a las frecuencias de prueba. Por eso es normal ver en la mayoría de las bobinas una línea vertical, casi de cortocircuito. El KMY MMD-100 no es un medidor LCR. Una bobina abierta se reconoce enseguida por la curva, pero para comprobar el valor de la bobina necesita un medidor LCR.

![Curva de una bobina](images/es/curve-inductor.png)

#### Condensador y ESR

La resistencia interna del condensador (ESR) inclina la elipse hacia un lado. El ángulo de la ficha de resultados también se aleja de -90° y se acerca a 0°. Puede aprovechar esto al buscar condensadores averiados. En los condensadores electrolíticos secos o envejecidos, la ESR sube y la elipse se ve más inclinada que en un condensador en buen estado. Compare el condensador sospechoso con uno en buen estado del mismo valor o con la placa de referencia.

![Curva de un condensador con ESR](images/es/curve-capacitor-esr.png)

#### Diodo

En sentido inverso verá una línea recta horizontal, y en sentido directo un quiebre a partir de cierta tensión, tras el cual la curva sube rápidamente. En un diodo de silicio este umbral ronda los 0,6-0,7 V. En los diodos Schottky es menor y en los LED, mayor.

![Curva de un diodo](images/es/curve-diode.png)

#### Diodo zéner

En sentido directo conduce como un diodo normal, y en sentido inverso se quiebra al llegar a la tensión zéner. Como la tensión de prueba es de 15 V como máximo, si la tensión zéner es mayor no se verá el quiebre en sentido inverso.

![Curva de un diodo zéner](images/es/curve-zener.png)

#### Diodo TVS

Un TVS unidireccional da una curva parecida a la de un diodo zéner. En un TVS bidireccional verá una curva simétrica, que se quiebra a la misma tensión en los dos sentidos.

![Curva de un TVS bidireccional](images/es/curve-tvs-bidirectional.png)

#### MOSFET puerta-fuente

En los MOSFET la puerta está aislada, así que pasa muy poca corriente. En los MOSFET pequeños la capacidad de puerta es de unos pocos pF, demasiado pequeña para poder medirse, y la ficha puede mostrar **CIRCUITO ABIERTO**. En los MOSFET de potencia, en cambio, una capacidad de unos pocos nF dibuja una elipse fina. Aquí, ver un circuito abierto no significa por sí solo una avería.

![Curva puerta-fuente de un MOSFET](images/es/curve-mosfet-gs.png)

#### MOSFET drenador-fuente

Con la puerta sin conectar, o cortocircuitada a la fuente, verá entre drenador y fuente el diodo interno del MOSFET. Su umbral puede ser algo mayor que el de un diodo de señal corriente.

![Curva drenador-fuente de un MOSFET](images/es/curve-mosfet-ds.png)

#### Transistor base-emisor

Se comporta como un diodo. El umbral suele estar en 0,65-0,70 V.

![Curva base-emisor de un transistor](images/es/curve-transistor-be.png)

#### Transistor base-colector

También se comporta como un diodo. Su umbral puede ser algo menor que el de base-emisor.

![Curva base-colector de un transistor](images/es/curve-transistor-bc.png)

#### Transistor colector-emisor

Con la base sin conectar no pasa corriente entre colector y emisor, y la ficha puede mostrar **CIRCUITO ABIERTO**. Es normal, porque la base no está excitada; no significa una avería.

![Curva colector-emisor de un transistor](images/es/curve-transistor-ce.png)

Cuando mide sobre la placa, otros caminos conectados en paralelo con el componente también influyen en el resultado. Si no está seguro del resultado, puede que tenga que separar de la placa una pata del componente y volver a medir.

### 10. Ajustes avanzados

![Panel avanzado](images/es/advanced-panel.png)

En la vista **Avanzado** puede poner la tensión en cualquier valor entre 0,1 V y 15 V, y la frecuencia entre 1 Hz y 1000 Hz. El nuevo valor se aplica al momento mientras arrastra el control deslizante. Para llegar a un valor exacto use los botones **−** y **+**; la tensión cambia en pasos de 0,05 V y la frecuencia en pasos de 1 Hz. Poder trabajar a 1 Hz es algo que la mayoría de los equipos similares no ofrece.

En **Forma de Onda** puede elegir senoidal, triangular, cuadrada, diente de sierra y CC.

**Bias manual** desplaza el centro de la señal de prueba por encima o por debajo de cero. El valor cambia mientras mantiene pulsados los botones de flecha. Puede elegir el tamaño de cada paso: 10 mV, 100 mV o 1 V. **Restablecer** vuelve a poner el centro en cero. Este ajuste viene desactivado; si no está haciendo una prueba especial, déjelo desactivado.

En esta vista, el **Rango de Corriente** se elige para cada sonda por separado. Al comparar, use el mismo rango en las dos sondas; si no, las curvas no coincidirán y la comparación puede dar un resultado erróneo.

Si **Autodetectar** está activado, la aplicación elige por sí misma la tensión, la frecuencia y el rango de corriente según el componente que toca.

**AUTOOPTIMIZAR** busca una vez el ajuste adecuado para su punto de prueba y deja el equipo con los ajustes apropiados para medir ese punto.

En el modo **Barrido** se va variando uno de los tres ajustes (tensión, frecuencia o rango de corriente), los otros dos se mantienen fijos y los resultados se dibujan superpuestos. Por ejemplo, si en un barrido de frecuencia la curva cambia, el componente tiene efecto de condensador o de bobina. Si no cambia, el componente se comporta como una resistencia.

La pestaña **Visibilidad** tiene tres opciones. **Referencia** muestra la curva guardada junto con la medición en vivo. **Circuito Equivalente** dibuja un esquema de circuito sencillo deducido de la medición. Así puede ver cómo se comporta ese punto, como circuito, con los ajustes elegidos. Si cambia la tensión, la frecuencia o el rango de corriente, este esquema también puede cambiar. Como la función aún está en fase de pruebas, lleva la marca **BETA** y está desactivada la primera vez que se abre la aplicación. **Congelar**, por su parte, mantiene fija en pantalla la curva del punto medido. Una vez congelada, la curva sigue en pantalla aunque retire la sonda de ese punto.

### 11. Medición con dos sondas y modo Sincro

Cuando solo está seleccionada **Sonda 1** o **Sonda 2**, la señal de prueba se aplica únicamente a esa sonda. En modo **Sincro**, las dos sondas reciben la misma señal a la vez. Para comparar dos componentes uno al lado del otro, en vivo, debe usar este modo.

Si las cargas de las dos sondas son muy distintas, aparece un aviso amarillo en pantalla; en el teléfono, este aviso se ve en la barra de estado superior. Por ejemplo, si una de las sondas está al aire, la lectura de la otra puede desviarse alrededor de un 1 %. El aviso no invalida la medición; solo le indica que preste atención. Si quiere un resultado más preciso, cambie al modo **Sonda 1** o **Sonda 2** y mida con una sola sonda.

## Parte D: Comparación y prueba de tarjeta

### 12. Comparación

![Panel de comparación](images/es/compare-panel.png)

El panel **Comparación** tiene tres opciones.

Con **Apagado** seleccionado, no se hace ninguna comparación.

**En vivo ↔ Referencia** compara la curva actual con una curva que guardó antes. Al pulsar **Capturar Referencia**, la curva que está en pantalla pasa a ser la referencia. Puede guardar la referencia en un archivo y volver a cargarla más tarde.

**Sonda 1 ↔ Sonda 2** compara en vivo las curvas de las dos sondas. Coloque la placa en buen estado y la averiada una al lado de la otra, y toque con las sondas el mismo punto en las dos placas. Como las dos mediciones se hacen a la vez, las diferencias debidas al paso del tiempo o al entorno no afectan al resultado.

La aplicación calcula en porcentaje cuánto se parecen las dos curvas y lo compara con el umbral elegido. Si la similitud está por encima del umbral, aparece **COINCIDE**; si está por debajo, **NO COINCIDE**. El umbral inicial es del 90 %. **Sensibilidad de codo** (Apagado, Normal, Alto) da más peso a las diferencias en los puntos donde la curva se dobla, y le permite comparar con más precisión componentes como los diodos.

Si no hay una corriente medible, en lugar del resultado aparece **SIN LECTURA**. En ese caso, revise el contacto de las sondas y el rango de corriente.

Un resultado NO COINCIDE indica que ese punto es distinto de la referencia; no afirma con seguridad que el componente esté averiado. Para decidir, debe tener en cuenta también la estructura del circuito y las demás mediciones.

### 13. Registro de tarjeta y prueba de tarjeta

El registro de tarjeta agiliza el trabajo cuando trata con muchas placas del mismo modelo. Después de guardar una vez los puntos de una placa en buen estado, puede probar cada placa comparándola con ese registro.

#### Registrar la placa en buen estado

![Registro de tarjeta](images/es/board-record-interface.png)

1. Elija una carpeta de proyecto. La foto de la placa y los puntos de prueba se guardan en esa carpeta. Puede copiar la carpeta a otro ordenador y abrirla también allí.
2. Añada la foto de la placa. Una foto nítida, sin sombras y tomada justo desde arriba le facilitará el trabajo.
3. Active la salida y guarde los puntos de una de las dos formas siguientes.
4. Si quiere cambiar el orden de prueba, arrastre y suelte los puntos.

Para medir no hace falta tocar el ordenador, así que puede tener las dos manos en las sondas. Cuando la sonda toca un punto, la aplicación espera a que la curva se estabilice y mide sola. Al terminar la medición oirá un sonido y ya podrá levantar la sonda.

**Punto único:** Toque el punto y levante la sonda cuando oiga el sonido. La medición se conserva hasta que la guarde. Marque el punto en la foto, póngale un nombre como R14, C7 o U3-1 y pulse **GUARDAR PUNTO**. Si lo prefiere, puede marcar primero el punto y medir después.

**En secuencia:** Esta forma es más rápida cuando hay muchos puntos. Marque primero todos los puntos en la foto, en orden, y pulse **INICIAR REGISTRO**. La aplicación muestra en la foto el punto que toca. Al tocarlo con la sonda el punto se guarda, y al levantarla se pasa al siguiente. **Deshacer** borra el último registro y vuelve a ese punto, **Omitir** deja el punto para más tarde.

Si **Firma multietapa** está activada, cada punto se guarda con 3 o 4 tensiones y frecuencias distintas. El registro tarda más, pero durante la prueba el punto se compara también en condiciones distintas. En cada etapa oirá un clic corto y, al completarlas todas, el sonido de medición. Si levanta la sonda antes de ese sonido, la aplicación se lo indica. En ese caso vuelva a tocar el mismo punto.

#### Probar una placa

![Prueba de tarjeta](images/es/board-test-interface.png)

Pulse **Iniciar Prueba** y toque los puntos en orden con la sonda. Cada medición se compara automáticamente con la medición guardada de ese punto. Cuando la medición coincide con la guardada, el punto se marca como aprobado y la aplicación pasa sola al punto siguiente. Si no coincide, la aplicación espera en ese punto: asegúrese de que la sonda toca bien el punto y, si el resultado no cambia, pulse **Marcar no coincide**. El punto se marca como no coincidente con el porcentaje de similitud actual y la prueba pasa al punto siguiente. Los puntos que no coinciden aparecen con una marca roja sobre la foto. Al terminar la prueba, puede volver a medir esos puntos tocándolos en la lista o en la foto.

Puede pausar la prueba o, si lo desea, saltar un punto. Un punto saltado se marca como omitido, no en rojo. **Probar restantes** completa los puntos que aún no se han medido y los omitidos.

Con **Exportar Reporte Excel** puede pasar los resultados a un archivo de Excel. El informe tiene tres hojas: los resultados de cada punto, un resumen y el mapa de aprobados y fallidos de la placa.

## Parte E: Osciloscopio y multímetro

### 14. Osciloscopio

![Modo osciloscopio](images/es/oscilloscope-mode.png)

En modo osciloscopio el equipo no aplica ninguna señal; las sondas solo miden la señal que llega de fuera. Las entradas admiten tensiones de hasta ±50 V. El Canal 1 se dibuja en cian y el Canal 2 en amarillo. Son los mismos colores que Sonda 1 y Sonda 2 en la prueba de curva.

La base de tiempos se puede elegir entre 1 µs/div y 2 s/div. La aplicación ajusta por sí misma la velocidad de muestreo según la base de tiempos y la muestra en pantalla. Con bases de tiempos de 5 ms/div o más rápidas, el equipo captura la señal a alta velocidad, por tramos. Con un solo canal activo la velocidad llega a 857 kS/s, y con dos canales activos, a 428 kS/s por canal. Con bases de tiempos de 10 ms/div o más lentas, la señal llega de forma continua y se promedian varias muestras para reducir el ruido. En las bases de tiempos más rápidas el nivel de CC se lee con menos precisión; para medir con precisión una tensión de CC, use el modo multímetro.

#### Disparo y pantalla

El botón **AUTO** ajusta por sí solo la base de tiempos, la escala vertical, la posición y el nivel de disparo según la señal. Si no encuentra una señal útil, deja la escala en un rango amplio y seguro.

Entre los modos de disparo, **Auto** actualiza la pantalla aunque no haya disparo. **Normal** solo la actualiza cuando hay disparo. **Única** captura una sola imagen en el siguiente disparo y se detiene. El botón **50 %** pone el nivel de disparo justo en la mitad de la señal. Puede mover la línea base y la marca de disparo arrastrándolas con el ratón.

**Promedio** muestra, en una señal repetitiva, la media de las últimas 4, 16, 64 o 256 capturas, y reduce el ruido. En el promedio solo entran las capturas con disparo. Un indicador en pantalla como «Prom. 12/64» le dice cuántas capturas se han reunido. Viene desactivado.

**Interpolación** determina cómo se dibuja el trazo entre muestras en las bases de tiempos más rápidas. **Lineal** une las muestras con líneas rectas. **sin(x)/x** da un trazo más suave y más fiel a la señal. Viene seleccionada la opción lineal.

#### Herramientas extra

Con **CH1−CH2** activado, la tensión diferencial entre el Canal 1 y el Canal 2 se dibuja como un trazo aparte.

Con **Persistencia** activada, las últimas capturas quedan en pantalla como un trazo tenue. Así es más fácil ver las perturbaciones esporádicas y la inestabilidad de la señal.

Con **Forma de onda de referencia** puede guardar la onda de la pantalla y mostrarla sobre la señal en vivo. Guarde la onda de un punto de la placa en buen estado con **Guardar la actual** y después mire el mismo punto en la placa averiada. La onda guardada aparece en pantalla como **REF**. Con **Mostrar** la muestra u oculta, y con **Borrar referencia** la elimina.

Con **Estadísticas** activado, junto a cada valor de la barra de mediciones aparecen también el valor mínimo y el máximo vistos hasta ese momento.

#### Mediciones, grabación y exportación

La barra de mediciones muestra **Vpp**, **Media**, **Vrms** y **Frecuencia**. Usted elige cuáles de las 11 mediciones disponibles se muestran. Las tensiones se escriben en voltios, con hasta tres cifras después del punto decimal.

**INSPECCIONAR** detiene el flujo en vivo. Como la aplicación graba continuamente en segundo plano los últimos 20 segundos, puede retroceder en esa grabación y ampliar el momento que quiera. La rueda del ratón amplía la zona donde está el cursor, y arrastrar una zona vacía desplaza la grabación en el tiempo. Con los botones **Disparo anterior** y **Disparo siguiente** se mueve entre los puntos de disparo de la grabación. La grabación de 20 segundos se guarda con bases de tiempos de 10 ms/div o más lentas; con bases de tiempos más rápidas puede examinar el último tramo capturado.

En el ordenador también puede hacer algunas cosas con el teclado:

| Tecla | Función |
| :--- | :--- |
| Espacio | Detiene o reanuda el flujo |
| S | Captura única |
| ← / → | Retrocede y avanza en la grabación |
| Inicio / Fin | Va al principio y al final de la grabación |
| + / − | Acerca y aleja la imagen |

Puede guardar la imagen de la pantalla como archivo PNG, y los datos visibles en pantalla como archivo CSV. Los datos del archivo CSV se pueden examinar con programas de hojas de cálculo o con herramientas de inteligencia artificial.

### 15. Multímetro

![Modo multímetro](images/es/multimeter-mode.png)

Las dos sondas miden tensión a la vez y de forma independiente. El equipo decide por sí mismo si la tensión es CA o CC y elige el rango de medida. Los valores se muestran en voltios con tres decimales, por ejemplo **0.068 V**. El interruptor de la esquina superior derecha de la ficha de cada sonda activa o desactiva ese canal.

**REL** toma como cero el valor del momento en que lo pulsa y después muestra solo la diferencia. **MIN/MAX** guarda el valor más bajo y el más alto vistos durante la medición. **HOLD** congela el valor de la pantalla.

En este modo el equipo tampoco aplica ninguna señal. Asegúrese de que el canal que quiere medir está activado. Una sonda al aire puede captar interferencias del entorno y mostrar un valor distinto de cero; es normal.

## Parte F: Ajustes y conexión

### 16. Ajustes

![Ajustes](images/es/settings-device.png)

**Ajustes** se abre con el icono del engranaje de la barra superior. Aquí se elige el idioma de la aplicación: turco, inglés, alemán, español o francés.

En Ajustes también encontrará la versión del software y el número de serie del equipo, la configuración Wi-Fi y el enlace a esta guía. La versión de la aplicación se ve en el apartado **Acerca de**. La información sobre actualizaciones está en la sección 19.

### 17. Uso con Wi-Fi

![Configuración Wi-Fi](images/es/wifi-setup.png)

Puede conectarse al equipo por Wi-Fi de dos maneras.

Con **Conectarse a una red**, el equipo se une a la red Wi-Fi de su casa o de su lugar de trabajo. Si su ordenador o su teléfono están en la misma red, verán el equipo y podrá conectarse a él por Wi-Fi desde la aplicación.

Con **Transmitir red propia**, el equipo crea su propia red Wi-Fi y usted se conecta directamente a ella. Para que la aplicación vea el equipo, su teléfono u ordenador debe estar conectado a esa red. Esta red no tiene internet; mientras esté conectado a ella, su teléfono u ordenador no podrá salir a internet por Wi-Fi.

#### Configuración desde la aplicación

1. Conecte el equipo por USB y abra **Ajustes → Configuración Wi-Fi**.
2. Elija el modo de conexión y escriba el nombre y la contraseña de la red. En **Transmitir red propia**, la contraseña debe tener al menos 8 caracteres; si la deja vacía, la red no tendrá contraseña.
3. Si eligió **Conectarse a una red**, puede poner **Dirección IP** en **Automática** o en **Estática**. Para una configuración sencilla, déjela en **Automática**. Si quiere que el equipo tenga siempre la misma dirección, elija **Estática** e introduzca la dirección IP, la puerta de enlace y la máscara de subred. Para evitar conflictos de IP, ningún otro aparato de su red debe usar esa dirección.
4. Pulse **Enviar a Dispositivo** y después desconecte el cable USB.

Tras estos pasos, la aplicación espera a que el equipo se una a la red; puede tardar unos 15 segundos. Cuando el equipo aparezca en la lista Wi-Fi, pulse **Conectar** y la aplicación se conectará a él a través de la red.

Si no encuentra el equipo en la red, la aplicación le avisa. En ese caso, compruebe que el equipo está encendido, que el cable USB está desconectado y que el ordenador está en la misma red que el equipo.

#### Configuración desde el navegador

Un equipo sin configuración Wi-Fi, o con la configuración restablecida, emite una red sin contraseña llamada **KMY MMD-100**. Con el cable USB desconectado, conéctese a esa red con su teléfono u ordenador. La página de configuración se abre sola; si no se abre, escriba **192.168.4.1** en el navegador.

#### Si el equipo no aparece en la lista

Algunos módems no permiten que los aparatos de la red se vean entre sí. En ese caso puede escribir a mano la dirección IP del equipo. En el ordenador, use el icono **IP Manual**; en Android, este campo está en la parte inferior de la pantalla de conexión. Puede consultar la dirección en la lista de aparatos conectados de su módem. Si asignó una IP estática, escriba esa dirección.

El equipo admite una sola conexión a la vez. Si ya hay otro ordenador o teléfono conectado, aparece en la lista como **OCUPADO**.

Si se corta la conexión Wi-Fi, la aplicación vuelve a conectarse por sí sola. Si el corte duró menos de 30 segundos, la salida de prueba también se enciende de nuevo con los mismos ajustes y la pantalla se lo indica con un aviso. Tras un corte más largo la salida queda apagada; enciéndala usted para continuar.

**Restablecer Ajustes** borra los ajustes Wi-Fi guardados en el equipo. El equipo vuelve a emitir la red **KMY MMD-100**.

### 18. Uso en teléfono y tableta

La aplicación de Android incluye todas las funciones de medición, comparación y prueba de tarjeta de la aplicación de ordenador.

Si cambia a otra aplicación o se apaga la pantalla, la conexión con el equipo continúa y la salida de prueba sigue encendida si lo estaba. Apague la salida antes de tocar el componente. Al quitar la aplicación de la lista de aplicaciones recientes, la conexión también se cierra.

La barra de estado de la parte superior de la pantalla se abre al tocarla o al deslizarla hacia abajo. En ella ve el estado de la conexión, los avisos y, si un ajuste está bloqueado, el motivo. Aquí están también los accesos directos **Herramientas**, **Ajustes** y **Conectar / Desconectar**. Cuando llega un aviso importante, la barra se abre sola.

La barra de control de la parte inferior se abre al tocarla o al deslizarla hacia arriba, y se queda a la altura en que la suelte. En esta barra están los ajustes de medición, la selección de Prueba de Curva, Osciloscopio y Multímetro, y los accesos directos de tensión, frecuencia y rango de corriente.

![Interfaz móvil](images/es/mobile-interface.png)

**Comparación**, **Registro de Tarjeta** y **Prueba de Tarjeta** están en el menú **Herramientas**. Los ajustes generales están en **Ajustes**. Desde el panel de conexión puede buscar en la red, conectarse a la red propia del equipo o escribir a mano la dirección IP.

En el teléfono, los proyectos de placas, los informes de Excel y los archivos del osciloscopio se guardan en la carpeta propia de la aplicación (`Android/data/com.kmy.mmd100/files`). La foto de la placa se elige desde la galería. Cuando se crea un informe de Excel o un archivo del osciloscopio, puede enviarlo por correo electrónico, por una aplicación de mensajería o a Drive con el botón **Compartir** del aviso que aparece en la parte inferior de la pantalla. También puede acceder a estos archivos conectando el teléfono al ordenador con un cable USB.

El software del equipo no se puede actualizar desde el teléfono, pero la aplicación móvil sí. Cuando sale una versión nueva, el botón de actualización de **Ajustes** la descarga y usted la confirma en la pantalla de instalación que abre el teléfono.

### 19. Actualizaciones

El apartado de actualizaciones de **Ajustes** comprueba si hay una versión nueva de la aplicación o del software del equipo. Durante la actualización, la aplicación se cierra y vuelve a abrirse con la versión nueva; es normal.

Para actualizar la aplicación no hace falta que el equipo esté conectado. El software del equipo, en cambio, solo se actualiza desde el ordenador y con el cable USB conectado; no se puede actualizar por Wi-Fi ni desde el teléfono.

Para buscar actualizaciones se necesita conexión a internet. Si no hay internet, la aplicación le avisa y no se puede actualizar.

## Parte G: Datos técnicos y solución de problemas

### 20. Especificaciones técnicas

| Característica | Valor |
| :--- | :--- |
| Tensión de prueba | Máximo ±15 V (pico) |
| Corriente de prueba | Máximo ±15 mA |
| Frecuencia de prueba | 1 Hz – 1 kHz |
| Entradas de sonda | 2 activas + 2 de masa |
| Canales de osciloscopio y multímetro | 2 |
| Rango de tensión de entrada | ±50 V |
| Ancho de banda del osciloscopio | 50 kHz |
| Velocidad de muestreo | 857 kS/s con un canal; 428 kS/s por canal con dos canales |
| Base de tiempos | 1 µs/div – 2 s/div |
| Grabación continua | Últimos 20 segundos (con bases de tiempos de 10 ms/div o más lentas) |
| Conexión | USB-C, Wi-Fi |
| Alimentación | Adaptador de 12 V |

#### Seguridad

* Antes de la prueba de curva, desconecte la alimentación de la placa y espere a que se descarguen los condensadores grandes.
* La señal de prueba solo se aplica en la prueba de curva. En los modos osciloscopio y multímetro, el equipo no aplica ninguna señal.
* En los modos osciloscopio y multímetro, no aplique más de ±50 V a las sondas.
* El botón rojo y redondo de parada de emergencia, junto al botón de salida, corta de inmediato la salida de prueba.
* La salida de prueba no se activa hasta que el equipo termina su preparación de arranque. Puede activar la salida unos 15 segundos después de alimentar el equipo.
* El equipo no está diseñado para medir la tensión de red. No conecte las sondas a enchufes ni a líneas de alta tensión.

### 21. Solución de problemas

**El equipo no aparece en la lista.** Compruebe que el adaptador de 12 V está conectado, y revise el cable USB y el puerto USB del ordenador. Si usa Wi-Fi, asegúrese de que el ordenador y el equipo están en la misma red; si hace falta, introduzca a mano la dirección IP.

**Me he conectado, pero los ajustes están bloqueados.** Al arrancar, el equipo tarda 13-15 segundos en prepararse. Cuando pasa ese tiempo, el bloqueo desaparece.

**La salida de prueba no se activa.** Espere a que termine la preparación de arranque. Si sigue sin activarse, desenchufe el adaptador y vuelva a enchufarlo. Si el problema continúa, escríbanos.

**Aparece el aviso «El dispositivo apagó la salida por sí mismo».** Cuando la conexión se corta unos segundos, el equipo apaga la salida de prueba por seguridad. Vuelva a activar la salida y siga donde lo dejó.

**Aparece el aviso «Se perdió la conexión con el dispositivo».** Significa que la conexión ha estado cortada durante más tiempo. Pulse **Conectar** para volver a conectarse.

**La curva es una línea recta horizontal.** Revise el contacto de la sonda, la tensión de prueba y el rango de corriente. Suba la tensión un nivel o cambie al rango **Sensible**.

**Aparece SIN LECTURA.** Asegúrese de que la sonda hace contacto de verdad. En componentes que consumen muy poca corriente, pruebe el rango **Sensible**.

**Aparece OCUPADO.** Hay otro ordenador o teléfono conectado al equipo. Cierre esa conexión.

**Las mediciones se desvían.** Desenchufe el adaptador y vuelva a enchufarlo. Si la desviación continúa, escríbanos por correo electrónico para recibir asistencia técnica.

**La onda se ve deformada en el osciloscopio.** Elija una base de tiempos adecuada para la señal o pulse **AUTO**. Con bases de tiempos muy lentas, las señales que cambian rápido se promedian y se ven aplanadas.

**El teléfono no encuentra el equipo.** Asegúrese de que el teléfono y el equipo están en la misma red. Si el equipo emite su propia red, el teléfono debe estar conectado a esa red.

**La actualización de Android no se instala («No se ha instalado la aplicación»).** Desinstale la versión antigua e instale la nueva desde la página de versiones. Al desinstalarla se borran también los proyectos de placas y los informes guardados en el teléfono; si tiene archivos importantes, haga antes una copia de seguridad.

### 22. Contacto

Para preguntas y solicitudes de asistencia, puede ponerse en contacto con nosotros:

* Correo electrónico: [kmyelectronics.eu@gmail.com](mailto:kmyelectronics.eu@gmail.com)
* [Página del producto en GitHub](https://github.com/kmyelectronicseu-png/kmy-mmd1)
* YouTube: [KMY Electronics](https://www.youtube.com/@KMYELECTRONICS)
