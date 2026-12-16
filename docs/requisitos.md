# Requisitos

**Borrador del 16/12/2026.** Nada de esta página está cerrado. Es una lista para que David la complete. Donde dice «por escribir» no hay un requisito decidido: hay un hueco.

Lo que ya está elegido (Libelium fuera, prototipo para aprender, opción profesional si el cliente paga la instalación, LoRaWAN EU868, y que el relé de 5 V no sustituye el transformador de la electroválvula de 24 V) está en [decisiones](decisiones.md). No lo copies aquí como si el producto ya estuviera cerrado.

## Funcionales

- **Suelo.** Medir la parcela. Por escribir: qué magnitudes, cada cuánto y qué error se acepta.
- **Aire.** Medir el clima. Por escribir: qué variables y cada cuánto.
- **Riego.** Usar las medidas para regar. Por escribir: si el sistema solo avisa o también actúa sobre la válvula, y con qué regla.
- **Cultivos.** Viña, olivo y pistacho. Por escribir: si los tres van con el mismo esquema.
- **Nodo.** Medir y dormirse. Por escribir: cuánto duerme y qué envía al despertar.
- **Datos.** Poder ver las medidas. Por escribir: dónde se miran y quién entra.
- **Más de una parcela.** En hardware, una parcela cercana que se añade solo necesita otro nodo de suelo. Por escribir: a partir de qué distancia deja de cumplirse.

## No funcionales

- **Radio en el campo.** LoRaWAN EU868 ya está anotado en decisiones. Por escribir como requisito: alcance, consumo y ciclo de trabajo.
- **WiFi.** El del ESP32 llega dentro de la bodega y no entre las viñas. Por escribir: si hace falta para algo más.
- **Alimentación.** Por escribir: cómo se alimenta el nodo en la parcela y cómo se alimenta la válvula. En [hardware](hardware.md) hay un balance solar del nodo (hipótesis del 16/12/2026, con precios de panel, celda y cargador) y el caso de la pasarela sin corriente, que sigue sin kit. No está cerrado.
- **Caja, mástil y placa solar.** El prototipo del mediodía (unos 35 € de electrónica, precio público del 16/12/2026; cambia, y el IVA varía según la tienda) no los incluía. En [hardware](hardware.md) el panel, la celda y el cargador ya tienen precio verificado; la caja, el mástil y la toma de tierra siguen pendientes. Por escribir como requisito.
- **Electroválvula de 24 V.** El relé de 5 V no la abre solo; hace falta su transformador. Por escribir qué hay que dejar instalado.
- **Precisión del suelo en viña.** El sensor barato pierde precisión. Por escribir el mínimo que sí valdría en una instalación.
- **Coste.** Prototipo para aprender en una parcela; equipo profesional si el cliente paga la instalación. Por escribir si hay un tope.
- **Datos de clientes.** No se publican. Por escribir cómo se guardan y quién los ve.
- **Mantenimiento.** Por escribir.

Cuando cierres una línea, anótala en [decisiones](decisiones.md) con la fecha. Hasta entonces, no la tomes como decidida. Los huecos de la investigación del 16/12/2026 están en [pendiente](pendiente.md).
