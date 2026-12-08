# Chamuscón

Juego de mesa cooperativo para el navegador: un dragón que quema aldeas. Funciona en el móvil y en línea con Supabase (proyecto `xogos`, tabla `cham_partidas`). Idiomas: gallego, castellano, catalán y euskera.

## Estructura

```
chamuscon/
├── index.html                  ← el juego (código, textos, reglas, música)
├── README.md
└── assets/
    ├── personaxes/
    │   ├── dragon/             quieto, andando-1, andando-2, lume, durmindo, golpe, rabia
    │   ├── aldean/             quieto, andando-1, andando-2, en-chamas, caido, asustado
    │   ├── cabaleiro/          quieto, andando-1, andando-2, ataque
    │   ├── martelon/           quieto, andando-1, andando-2, ataque
    │   └── arqueiros/          horizontal-quietos, horizontal-tensando, horizontal-disparo,
    │                           vertical-quietos, vertical-tensando, vertical-disparo,
    │                           andando-1, andando-2
    ├── casas/                  intacta, ardendo, queimada
    ├── casillas/               prado, flores, bosque, monte, lagoa, tunel
    │                           (cada una con su versión -queimado / -queimada)
    ├── efectos/
    │   ├── lume/               1 a 6  (llama en bucle)
    │   ├── explosion/          1 a 6
    │   ├── fume/               1 a 4  (humo)
    │   ├── po/                 1 a 4  (polvo)
    │   └── frecha.png
    ├── cartas/                 lume, faisca, bafarada, voo, barriga-baleira,
    │                           neboa, arqueiro-durmido, folga, martelon
    ├── gardians/               trasno, meiga, frade, larpeira, pastora, ferreira
    ├── obxectos/               fol, zocas, testo, chourizo, mapa, paraugas
    ├── iconas/                 pa, barriga, alen, monte, tunel, comer, seguinte
    └── interface/              marco-carta
```

Las imágenes están en WebP (pesan mucho menos que PNG) con fondo transparente. La portada del menú es `interface/portada.jpg`.

## Cómo cambiar una imagen

1. Haz la imagen nueva en PNG con fondo transparente.
2. Ponle **el mismo nombre** que la que sustituye, pero acabado en `.png` (por ejemplo `quieto.png`), guárdala en la misma carpeta y **borra el `.webp`** con ese nombre. El juego usa el WebP si existe y, si no, el PNG.
3. Dentro de cada carpeta de personaje, todas las poses deben tener **el mismo tamaño de imagen** y el personaje **con los pies abajo y en el centro**. Así no "salta" al cambiar de pose.
4. Los personajes miran hacia la derecha: el juego les da la vuelta (en espejo) solo cuando van hacia la izquierda, así que no hace falta dibujar la versión hacia la izquierda.
5. Si falta una imagen o no carga, el juego usa su dibujo de respaldo (el dragón verde dibujado con código), así que nunca se queda en blanco.

Tamaños que usa ahora (puedes usar otros, pero iguales dentro de la misma carpeta):

| Carpeta | Tamaño |
|---|---|
| personaxes/dragon | 500 × 300 (el cuerpo en el centro; en `lume` la llamarada sale hacia la derecha) |
| personaxes/aldean, arqueiros | 256 × 256 |
| personaxes/cabaleiro, martelon | 288 × 256 |
| casas | 320 × 300 |
| casillas | 300 × 300 |
| cartas | 480 × 255 |
| iconas | 160 × 160 |

## Subirlo a GitHub (paso a paso, desde el ordenador)

1. Descomprime `chamuscon.zip`. Te queda una carpeta `chamuscon` con `index.html`, `README.md` y `assets`.
2. Entra en github.com y abre tu repositorio `chamuscon` (o créalo con **New repository**, nombre `chamuscon`, **Create repository**).
3. Pulsa **Add file → Upload files**.
4. Abre la carpeta `chamuscon` en tu ordenador, selecciona **todo lo que hay dentro** (`index.html`, `README.md` y la carpeta `assets`) y arrástralo a la página de GitHub. GitHub respeta las carpetas.
5. Espera a que terminen de subir todos los archivos y pulsa **Commit changes**.

Si ya tenías el `index.html` antiguo, este lo sustituye.

## Instalar en el móvil como app

El juego se puede instalar en la pantalla de inicio y el modo local funciona sin internet (el modo en línea sí necesita conexión). Solo funciona desde la dirección de Vercel.

- **iPhone (Safari):** abre la dirección del juego, toca el botón **Compartir** (el cuadrado con la flecha hacia arriba) y elige **Añadir a pantalla de inicio**.
- **Android (Chrome):** abre la dirección del juego, toca los **tres puntos** de arriba a la derecha y elige **Instalar aplicación** (o **Añadir a pantalla de inicio**).

Archivos que lo hacen posible: `manifest.json`, `sw.js` y los iconos `assets/interface/icona-*.png`. Si añades imágenes nuevas, no hace falta tocar `sw.js`: las guarda la primera vez que se usan.

## Vercel

Si el repositorio ya está conectado a Vercel, se actualiza solo en un minuto después del commit. Si no:

1. En vercel.com pulsa **Add New… → Project**.
2. Busca `chamuscon` y pulsa **Import**.
3. No cambies nada y pulsa **Deploy**.

El modo en línea solo funciona desde la dirección de Vercel (dentro de Claude no puede conectarse a Supabase).
