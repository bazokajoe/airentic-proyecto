# Arquitectura

Así está pensado el campo, con lo cerrado el 16/12/2026. Las piezas y los precios están en [hardware](hardware.md).

1. **Un nodo** en la parcela. Mide y se duerme.
2. **Radio LoRaWAN EU868** desde ese nodo hasta la pasarela. El WiFi del ESP32 llega dentro de la bodega, pero no entre las viñas. El enlace entre viñas no es WiFi.
3. **Una pasarela** con internet.
4. **El relé junto a la válvula.** En el prototipo el relé es de 5 V y no abre por sí solo una electroválvula de 24 V: hace falta el transformador de esa válvula. En la opción profesional, el relé junto a la válvula es el Dragino LT-22222-L.

La primera parcela lleva la pasarela y cuesta varios cientos de euros (precio público del 16/12/2026; cambia, y el IVA varía según la tienda). Cada parcela cercana que se añada solo necesita otro nodo de suelo.

Qué se mide en cada cultivo, cada cuánto despierta el nodo y quién pone el internet de la pasarela no está en esta nota. Está en [pendiente](pendiente.md).

La alimentación y la intemperie están desarrolladas en [hardware](hardware.md), como hipótesis de trabajo del 16/12/2026, no como requisito cerrado. El nodo de la parcela se dimensiona con panel, celda y cargador. La pasarela, si se queda en la bodega, usa la red o PoE. Una pasarela sin corriente cerca sigue sin kit solar con precio.
