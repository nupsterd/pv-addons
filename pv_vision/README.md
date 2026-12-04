# Visión (Portería Virtual)

Detector de personas con conteo de línea de una cámara RTSP, en vivo 24/7 o sobre archivos. Manda al backend de Portería Virtual solo los cruces y un latido (sin imágenes); `backend_url`, `backend_secret` y `device_serial` vienen vacíos. Grabador opcional sin recodificar (`grabador`: `apagado`, `ventanas` o `por_cruce`; apagado por defecto), con retención máxima de 30 días. El video no sale de la Pi. Imagen privada en GHCR (solo `aarch64`).

Desde 0.5.1, el `vivo` guarda también el brillo del recorte que analiza (`luz_min`, `luz_max` y `luz_salto_max` en cada `estado`; `luz` y `luz_rango_2s` en cada `cruce`), sin cambiar el conteo ni la configuración, y nada de eso sale de la Pi. El clip del acompañamiento lleva la etiqueta `hvc1` solo si el video es HEVC, así que también funciona con una cámara en H.264.

Desde 0.5.0, con `clips_acompanamiento` prendida (apagada por defecto; `clips_sondeo_s`, 10 s, es cada cuánto le pregunta al backend), corta sin recodificar, de los segmentos guardados, el video de cada alerta de acompañamiento del detector (de 10 s antes a 10 s después de su ventana) y lo sube al backend, solo para nuestro panel: es la única excepción a que el video no sale de la Pi, y nada va a la central. Apagada, se comporta como la 0.4.0.
