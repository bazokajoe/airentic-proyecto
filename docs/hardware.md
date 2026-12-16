# Hardware

Nota del 16/12/2026, ampliada el mismo día con tienda y enlace. Cada precio de esta página es un precio público de ese día, leído en la ficha de la tienda. Cambian. Cuando la tienda separa el IVA, aquí se dice si el importe es con IVA o sin IVA. El total de cada opción solo suma precios verificados en una tienda que envía a España. Lo que no he podido comprobar queda en «pendiente» y no entra en la cifra.

## Libelium, descartado

Es equipo industrial. Waspmote y Plug & Sense ya no están en catálogo. Queda un nodo en liquidación por unos 682 € con IVA, sin sondas. Libelium One no publica precio en euros.

Esos unos 682 € con IVA son un precio público del 16/12/2026. Cambia, y el IVA varía según la tienda.

## Prototipo barato, para una parcela

La lista del mediodía (Heltec 23,30 €, SHT40 3,29 €, DS18B20 estanca 2,95 €, sensor de suelo 1,99 € y relé 1,95 €, unos 35 € de electrónica sin caja, sin mástil y sin placa solar) sigue siendo la nota de partida. Al volver a abrir las fichas, una parte se confirma, otra cambia de céntimos y dos piezas no entran en el total de Mallorca. El detalle está en [decisiones](decisiones.md).

Sirve para aprender en una parcela. El sensor de suelo barato, en viña, pierde precisión. El relé de 5 V no abre por sí solo una electroválvula de 24 V: hace falta el transformador de esa válvula.

| Componente | Para qué sirve | Precio | Tienda o enlace | Fecha del precio |
| --- | --- | --- | --- | --- |
| Heltec WiFi LoRa 32 V3, 863–928 MHz | Placa del nodo: mide, duerme y habla LoRa | Pendiente para Mallorca. En [Mauser](https://mauser.es/095-9149/heltec-v3-868mhz-kit-de-desarrollo-wifi-lora-32-v3-868mhz-con-pantalla-oled-integrada) está a 23,30 € con IVA al 23 %, en stock, y el envío publicado es a España peninsular. [Tiendatec](https://www.tiendatec.es/electronica/comunicaciones/lora--lorawan/2518-heltec-wifi-lora-32-v3-esp32s3-sx1262-8472496030465.html) la lista a 28,95 € con IVA (23,93 € sin IVA) y hoy está sin stock; en otra ficha de la misma tienda el envío que publican es a península. | Mauser y Tiendatec, vistos hoy; ninguno con envío comprobado a Mallorca | 16/12/2026 |
| SHT40, módulo I2C | Temperatura y humedad del aire | 3,29 € IVA incluido | [Electrohobby](https://www.electrohobby.es/climaticos/879-sht40.html), Murcia. En stock. Dicen envíos a toda España y zona euro; el envío en el día (lunes a jueves) lo limitan a península. Pedido mínimo 10 € más el porte. | 16/12/2026 |
| DS18B20 estanca, cable de 91 cm, Adafruit 381 | Temperatura con la sonda sellada. El punto de medida sigue sin decidir | 7,87 € con IVA (6,50 € sin IVA) | [BricoGeek](https://tienda.bricogeek.com/sensores-temperatura/510-sensor-ds18b20-estanco.html), Carballo. En stock. Dicen que envían prácticamente a cualquier país y que el porte sale al poner la dirección; no publican una tarifa aparte de Mallorca. | 16/12/2026 |
| Sensor capacitivo de humedad del suelo | Aprender a leer el suelo. En viña pierde precisión | 1,90 € IVA incluido | [Electrohobby](https://www.electrohobby.es/climaticos/886-sensor-capacitivo-humedad.html). En stock. Mismo envío que el SHT40. | 16/12/2026 |
| Módulo de 1 relé, bobina de 5 V, optoacoplado | Conmutar junto a la válvula. No sustituye el transformador de una electroválvula de 24 V | 1,99 € IVA incluido | [Electrohobby](https://www.electrohobby.es/reles/146-modulo-1x-rele.html). En stock. La ficha dice bobina de 5 Vdc y mando de 3,3 o 5 V. Mismo envío que el SHT40. | 16/12/2026 |
| Panel solar 6 V, 3 W | Cargar la celda del nodo | 9,99 € IVA incluido | [Electrohobby](https://www.electrohobby.es/pilas-baterias/827-panel-solar-6v-3w.html). En stock. Unos 500 mA, unos 145 × 145 mm. El frontal es resina epoxi o vidrio, según el lote. Mismo envío que el SHT40. | 16/12/2026 |
| Panasonic NCR18650B | Batería del nodo, una celda de ion-litio | 9,90 € IVA incluido | [Electrohobby](https://www.electrohobby.es/pilas-baterias/812-panasonic-ncr18650b.html). En stock. 3,6–3,7 V, 3400 mAh típicos, carga hasta 4,2 V. La ficha dice que la celda estándar no lleva placa de protección, y no dice que traiga conector. Mismo envío que el SHT40. | 16/12/2026 |
| Módulo CN3791, entrada de panel de 6 V | Cargador con seguimiento del punto de máxima potencia, para esa celda de ion-litio | 3,65 € IVA incluido | [Electrohobby](https://www.electrohobby.es/pilas-baterias/820-cn3791.html). En stock. La ficha lo da para una celda de 3,7 V y corte a 4,2 V. Mismo envío que el SHT40. | 16/12/2026 |
| Celda LiFePO4 y su cargador | La otra química que cabría en el nodo | Pendiente | Hoy no he encontrado una celda LiFePO4 y un cargador que la ficha declare para esa química, en una tienda con envío a España. El CN3791 de arriba carga ion-litio a 4,2 V. | 16/12/2026 |
| Caja estanca, con grado IP publicado | Lluvia y polvo | Pendiente | No he dejado un precio de una caja que haya comprobado hoy con envío a Mallorca. | 16/12/2026 |
| Prensaestopas | Sacar el cable sin dejar un agujero | Pendiente | Igual que la caja. | 16/12/2026 |
| Membrana de ventilación | Que salga el vapor y no entren agua ni hormigas | Pendiente | Igual que la caja. | 16/12/2026 |
| Mástil y fijación | Sujetar nodo, antena y panel al viento | Pendiente | Igual que la caja. | 16/12/2026 |
| Pica de toma de tierra | El mástil en campo abierto | Pendiente | Igual que la caja. Una estaca corta de antena de radio no cuenta como toma de tierra. | 16/12/2026 |

Electrohobby, en las fichas de arriba, escribe que envía a toda España. Mallorca entra en esa frase. El «mañana» del envío en el día es solo península: a la isla hay que contar otro plazo, y el porte no está en estos precios.

**Total aproximado de esta estación, con lo verificado:** 38,59 € con IVA. Suma SHT40 (3,29), sensor de suelo (1,90), relé (1,99), DS18B20 estanca (7,87), panel (9,99), NCR18650B (9,90) y CN3791 (3,65). Todos esos importes llevan IVA, según la ficha.

Queda fuera de esos 38,59 €, sin cifra: la placa Heltec (en península, Mauser la tiene hoy a 23,30 € con IVA al 23 %), la LiFePO4, la caja, los prensaestopas, la membrana, el mástil y la pica. Tampoco entra el porte. Los unos 35 € del mediodía eran solo la electrónica, con la Heltec dentro y sin estos precios de solar. Hoy, para Mallorca, la electrónica verificada son 15,05 € con IVA (las cuatro piezas de sensor y relé, sin la placa) y el solar verificado añade 23,54 € con IVA.

## Opción profesional

Si el cliente paga la instalación. La primera parcela lleva la pasarela. Cada parcela cercana que se añada solo necesita otro nodo de suelo: otra SE01-LB, a 92,60 € sin IVA en la misma ficha.

El SenseCAP S2120 ya trae su panel de 0,5 W y, según la ficha de Molukas, poste y soporte. Las pilas AA no vienen. La SE01-LB trae su batería de litio-cloruro de tionilo y una caja IP66. La pasarela es de interior.

| Componente | Para qué sirve | Precio | Tienda o enlace | Fecha del precio |
| --- | --- | --- | --- | --- |
| SenseCAP S2120, 8 en 1, EU868 configurable en la aplicación | Aire: temperatura, humedad, viento, lluvia, luz, UV y presión | 299,00 € impuestos excluidos | [Molukas](https://shop.molukas.com/es/inicio/131-sensecap-s2120-8-in-1-lorawan-weather-sensor-101990961.html), Madrid. Últimas unidades. Envío en 2–7 días hábiles según la mensajería; no publican una exclusión de Baleares. La ficha incluye poste y soporte, panel de 0,5 W y dice que las pilas AA no están incluidas. | 16/12/2026 |
| Pilas AA del S2120 | Alimentar la estación de aire cuando no basta el panel de 0,5 W | Pendiente | La ficha no las incluye y hoy no he cerrado un modelo ni un precio. | 16/12/2026 |
| Dragino SE01-LB-EU868-8 | Suelo: humedad, temperatura y conductividad | 92,60 € sin IVA | [EXP Tech](https://exp-tech.de/en/products/dragino-se01-lb-eu868-8-lorawan-soil-moisture-ec-sensor), Mönchengladbach. En stock. En su [tabla de envío](https://exp-tech.de/en/policies/shipping-policy) España sale a 20 € por UPS. No hay una línea distinta para Mallorca. La ficha: IP66, batería de 8500 mAh, hasta 5 años según el uso. | 16/12/2026 |
| Dragino LT-22222-L-EU868 | Relé junto a la válvula | 40,00 € sin IVA | [EXP Tech](https://exp-tech.de/en/products/o-controller-868mhz). En stock. Mismo envío a España, 20 €. La ficha de producto que he leído no dice con qué tensión se alimenta ni qué caja trae. | 16/12/2026 |
| Pasarela RAK7268V2, interior, sin LTE (referencia de fabricante 715117) | Pasarela LoRaWAN EU868, con internet en la bodega | 129,00 € sin IVA | [EXP Tech](https://exp-tech.de/en/products/rak7268v2-wisgate-edge-lite-2-white). En stock. Mismo envío a España, 20 €. El número del mediodía no decía si llevaba IVA; en esta ficha es sin IVA. | 16/12/2026 |
| Panel, batería y regulador para la pasarela sin corriente cerca | Alimentarla en el campo | Pendiente | No he verificado un kit de ese tamaño con envío a Mallorca. El cálculo está más abajo. En la bodega, con red o PoE, este kit no hace falta. | 16/12/2026 |
| Caja de intemperie para el LT-22222-L | Dejar el relé junto a la válvula, a la lluvia | Pendiente | La ficha de EXP Tech no publica grado IP de este modelo. | 16/12/2026 |
| Caja de intemperie para la pasarela, si no puede vivir bajo techo | La RAK7268V2 es de interior | Pendiente | La [ficha de RAKwireless](https://docs.rakwireless.com/product-categories/wisgate/rak7268v2/datasheet/) le da IP30, plástico PC+ABS, humedad de trabajo sin condensación y de −10 °C a +55 °C. | 16/12/2026 |
| Pica de toma de tierra del mástil del S2120 | El poste que ya viene con la estación, si queda en campo abierto | Pendiente | Igual que en el prototipo. | 16/12/2026 |

Los 20 € de EXP Tech son el porte a España que publican, una vez por pedido, no un precio de pieza. No los he sumado abajo. Molukas no publica el porte.

**Total aproximado de la primera parcela (aire, suelo, relé y pasarela), con lo verificado:** 560,60 € sin IVA. Suma S2120 (299,00), SE01-LB (92,60), LT-22222-L (40,00) y RAK7268V2 (129,00). Son precios sin IVA de dos tiendas distintas: el IVA de la caja española y el de la caja alemana no es el mismo número, y no lo invento aquí. Sigue siendo varios cientos de euros, como ya estaba escrito.

Queda fuera de esos 560,60 €, sin cifra: las pilas AA del S2120, el kit solar de una pasarela sin corriente, la caja del relé, una caja de intemperie si la pasarela no cabe bajo techo, y la pica. Cada parcela cercana añade otra SE01-LB (92,60 € sin IVA), no otra pasarela.

## Energía solar

El intervalo de medida sigue abierto: está en [pendiente](pendiente.md). Para dimensionar uso una hipótesis y la dejo a la vista. Si más adelante el nodo despierta cada 5 minutos, o cada hora, se rehace la cuenta con la misma hoja. Esto no cierra el requisito.

### Qué consume el nodo, con la hipótesis a la vista

Hoja de la Heltec WiFi LoRa 32 V3.2, tabla 3.4, [PDF del fabricante](https://resource.heltec.cn/download/WiFi_LoRa_32_V3/HTIT-WB32LA_V3.2.pdf):

- Transmitiendo a 14 dBm, alimentada por USB, 868 MHz: 200 mA.
- Recibiendo, con la transmisión parada, por USB: 90 mA.
- Dormida, alimentada por la batería: 15 µA.
- La misma tabla, por USB y despierta en WiFi, está entre 115 y 150 mA. En la viña el WiFi va apagado. Esas filas no entran en la cuenta.

Las corrientes de transmisión y de recepción son con USB, así que meten el chip USB-serie. Las uso como techo, no como una medida hecha con la placa en la parcela.

Hipótesis de radio: EU868, factor de dispersión 7, ancho de banda 125 kHz, preámbulo de 8 símbolos, cabecera explícita, 20 bytes de carga, CRC, codificación 4/5. El símbolo dura 2^7 / 125000 = 1,024 ms. Con esa carga el paquete sale alrededor de 57 ms. El tamaño real del mensaje no está cerrado; 20 bytes es la hipótesis.

Hipótesis de ciclo: un despertar cada 15 minutos, 96 al día. En cada uno la placa está despierta 6 segundos, a 90 mA (la corriente de recepción de la tabla, como techo de «placa despierta»). Los 57 ms a 200 mA van dentro de esos 6 segundos y añaden poco.

- 6 s × 90 mA = 0,15 mAh por ciclo.
- El extra de transmitir: 0,057 s × (200 − 90) mA ≈ 0,002 mAh.
- 96 ciclos × 0,15 mAh ≈ 14 mAh al día.
- Dormida: 15 µA × 24 h = 0,36 mAh al día.
- Orden de magnitud, con los sensores apagados al dormir: unos 15 mAh al día.

El SHT40, en la ficha de Electrohobby, está en 80 nA en reposo y en 0,4 µA si mide una vez por segundo. Al lado de los 15 mAh, no mueve la cuenta.

El sensor capacitivo, en su ficha, anda por 5 mA mientras está encendido. Dejado todo el día son 5 mA × 24 h = 120 mAh al día, y se come el nodo. Se alimenta solo al medir, por el pin Vext de la Heltec (la tabla 3.3 de la misma hoja le da hasta 350 mA) y se corta al dormir.

Cinco días sin sol útil, como hipótesis de una racha nublada de invierno en Mallorca:

- Con el sensor de suelo apagado: 5 × 15 mAh = 75 mAh.
- Con el sensor dejado encendido: 5 × (15 + 120) mAh = 675 mAh.

La NCR18650B de la ficha es de 3400 mAh típicos. Con el sensor apagado, 3400 / 15 ≈ 220 días sin aporte del panel, dentro de este cálculo. Con el sensor dejado encendido, 3400 / 135 ≈ 25 días. El margen sale de apagar el sensor, y de que una celda de este tamaño es grande para un nodo que duerme. La ficha no publica la autodescarga, así que esos días son un techo optimista.

A 3,7 V, 15 mAh al día son unos 0,06 Wh al día.

El CN3791 no publica en la ficha la corriente que gasta de noche. Si fueran 1 mA todo el día, serían 24 mAh y superarían al nodo. No lo he medido: es un hueco, no un dato.

### Placa, celda y cargador

Sitio del sol: Mallorca central, 39,6 N y 3,1 E, cota 136 m, PVGIS-SARAH2, años 2005 a 2020, plano horizontal. Diciembre sale a 64,96 kWh/m² de media al mes. El diciembre más pobre de esa serie da 56,89. La media son unos 2,1 kWh/m² al día.

El mismo punto, panel fijo a 60° hacia el sur, herramienta PVcalc de PVGIS, pérdidas del 14 %: en diciembre el plano recibe 132,72 kWh/m² y 1 kWp entrega 110,5 kWh en el mes. Son unas 4,3 horas de sol pico en ese plano (132,72 / 31) y unos 3,6 kWh al día por cada kWp, ya restado ese 14 %.

El panel de 3 W de la tabla, en ese diciembre inclinado: 3 W × 4,3 h ≈ 13 Wh al día, antes de suciedad y del cargador. El nodo pide unos 0,06 Wh. Aunque el panel se quede en un 10 % (epoxi, polvo, mal orientado), sigue sobrando. Montado plano, con las 2,1 horas pico del horizontal, son unos 6 Wh al día, y también sobra. Va holgado a propósito: el lote puede traer frontal de epoxi, y los días cerrados se cubren con la celda, no apurando el vatio.

La celda de la tabla es la NCR18650B, ion-litio, una sola, carga a 4,2 V según la ficha. El CN3791 de la tabla es el cargador que esa misma tienda empareja con un panel de 6 V y una celda de 3,7 V. Hace falta protección: la ficha de la celda dice que no trae placa de protección. Un portapilas o un conector tampoco vienen dichos en la ficha; el precio es solo la celda.

La LiFePO4 queda pendiente, en la tabla. El cargador que sí tiene precio es el del ion-litio.

### La pasarela, si no hay corriente cerca

La RAK7268V2 es de interior. En la bodega come de la red o de PoE (802.3af, 36–57 V), según la ficha actual de RAKwireless. El consumo que publica esa ficha es 3 W típicos.

3 W × 24 h = 72 Wh al día. Con el diciembre inclinado de arriba (unos 3,6 kWh al día por kWp), el día medio pediría del orden de 20 W de panel. Cinco días a oscuras son 5 × 72 Wh = 360 Wh de batería, y el panel tiene que reponer eso después, así que en la práctica iría más grande que esos 20 W. Panel, batería y regulador de ese tamaño están en pendiente: no he comprobado un precio con envío a Mallorca. Si la pasarela se queda en la bodega, esta cuenta no se compra.

El S2120 ya trae su panel de 0,5 W. La SE01-LB trae su batería de primario y, en la ficha, hasta 5 años según cómo se configure. Esas dos no usan el panel de 3 W del prototipo.

## Intemperie

Mallorca en verano es sol directo y una caja cerrada. En invierno es lluvia y noches que enfrían una caja que de día estaba caliente. El viento, en una viña abierta, tira de cualquier mástil flojo. Esto es lo que hay que resolver antes de dejar un prototipo fuera. Los precios que faltan están en las tablas, como pendiente.

**Lluvia.** La caja del prototipo tiene que tener un grado IP publicado (IP65 aguanta chorros; IP67, una inmersión breve). El cable sale por un prensaestopas, apretado, del diámetro del cable. Un taladro tapado con cinta es un agujero. Hoy no tengo precio verificado de caja ni de prensaestopas.

**Calor y sol directo.** La Heltec, en su hoja, trabaja de −20 °C a 70 °C. Eso es la placa, no el aire de dentro de una caja negra. No he medido esa caja y no pongo una temperatura inventada: al sol se pone más caliente que el aire. La ficha de la NCR18650B en Electrohobby no publica la ventana de temperatura de carga. Hasta leer la hoja de Panasonic, la celda no se deja cargando dentro de una caja a pleno sol de agosto. Sombra, o cortar la carga cuando la caja quema al tacto. El panel de 3 W, en su ficha, trabaja de unos −20 °C a +60 °C. Eso es el panel.

**UV.** El ABS y la resina epoxi se cuartean. El panel de la tabla dice que el frontal es epoxi o vidrio según el lote, así que esta compra no garantiza un frontal estable al sol. Una caja con protección UV declarada sigue en pendiente.

**Humedad y condensación.** Una caja sellada suda cuando la noche enfría el aire de dentro. Una membrana (el tejido que deja pasar vapor y frena el agua) evita ese charco y, de paso, cierra el paso a los insectos. Sin membrana, un sobre de gel de sílice ayuda una temporada y luego se satura. La membrana está en pendiente. La pasarela, si es la RAK7268V2, no va en esa caja de campo: su ficha pide humedad sin condensación e IP30.

**Viento.** Mástil, abrazaderas y el panel atornillado, no colgando del cable. En el prototipo, mástil y fijación están en pendiente. En el S2120, la ficha de Molukas incluye poste y soporte.

**Rayos.** Un mástil en una viña es una punta en campo abierto. Hace falta una toma de tierra de verdad, y no mezclar esa bajada con la masa de la placa como si fuera lo mismo. La pica está en pendiente. Una estaca de unos palmos, de las que se venden para una antena de radio portátil, no es esa toma de tierra.

**Insectos y hormigas.** Entran por el agujero del cable y se quedan donde hay calor. Prensaestopas cerrado, membrana en el respiradero, y ningún desagüe abierto. En una caja que ya ha estado en el campo, mirar el fondo al abrirla.

El S2120, en la ficha de Molukas, está pensado para exterior y da de −20 °C a +60 °C con pilas alcalinas. La SE01-LB, en EXP Tech, es IP66. El LT-22222-L, en la ficha que he leído, no dice el grado de protección: su caja de intemperie queda pendiente. La pasarela, bajo techo en la bodega.
