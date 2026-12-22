# GRPG

Juego de gimnasio para uso personal y familiar. Las repeticiones (contadas con la cámara o a mano) golpean a criaturas del folclore del mundo; los pasos compran materiales para forjar equipo.

- `index.html`: versión actual (conteo de repeticiones con la cámara vía MediaPipe).
- Pasos: el juego los cuenta con el sensor de movimiento del móvil mientras la página está abierta, o se apunta el total del reloj o la app de salud.
- Historia por capítulos (la Modorra), técnicas en el Dojo (versiones más difíciles de cada ejercicio), hechizos en la Torre de magia, herrería con curls y mercado con monedas y trofeos.
- Combates en pixel art de lado, dibujados con código: cada figura se modela con piezas en 3D, se ilumina con la luz del lugar y se reduce a píxeles (bloque `ART` de `index.html`). No se carga ninguna imagen.
- `estilo.html`: propuesta de estilos gráficos para los combates.
- `v1-espana.html`: primera versión, solo folclore español.

Para usar la cámara hay que abrir el juego por https (GitHub Pages) o en local en Chrome.

## Guardado

El progreso se guarda en el navegador (localStorage), una clave por jugador (`syl-v1`, `syl-v1-1`…). Las partidas antiguas se cargan y se reparan solas; si una está dañada, se guarda una copia aparte antes de empezar de cero. En el Diario hay una copia de seguridad (copiar y restaurar un código).
