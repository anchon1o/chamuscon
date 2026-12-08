# Chamuscón

Juego de mesa cooperativo para el navegador: un dragón que quema aldeas. Funciona en el móvil y en línea con Supabase (proyecto `xogos`, tabla `cham_partidas`). Idiomas: gallego, castellano, catalán y euskera.

## Estructura

```
chamuscon/
├── index.html                  ← el juego (código, textos, reglas, música)
├── README.md
└── assets/
    ├── personaxes/
    │   ├── dragon/             quieto, andando-1, andando-2, lume, durmindo, golpe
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
    │                           neboa, arqueiro-durmido, folga
    ├── iconas/                 pa, barriga, alen, monte, tunel, comer, seguinte
    └── interface/              marco-carta
```

Todas las imágenes son PNG con fondo transparente.

## Cómo cambiar una imagen

1. Haz la imagen nueva en PNG con fondo transparente.
2. Ponle **exactamente el mismo nombre** que la que sustituye (por ejemplo `quieto.png`) y guárdala en la misma carpeta.
3. Dentro de cada carpeta de personaje, todas las poses deben tener **el mismo tamaño de imagen** y el personaje **con los pies abajo y en el centro**. Así no "salta" al cambiar de pose.
4. Los personajes miran hacia la derecha: el juego les da la vuelta solo cuando van hacia la izquierda.
5. Si falta una imagen o no carga, el juego usa su dibujo de respaldo (el dragón verde dibujado con código), así que nunca se queda en blanco.

Tamaños que usa ahora (puedes usar otros, pero iguales dentro de la misma carpeta):

| Carpeta | Tamaño |
|---|---|
| personaxes/dragon | 512 × 256 (el dragón a la izquierda del centro, deja hueco a la derecha para la llamarada) |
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

## Vercel

Si el repositorio ya está conectado a Vercel, se actualiza solo en un minuto después del commit. Si no:

1. En vercel.com pulsa **Add New… → Project**.
2. Busca `chamuscon` y pulsa **Import**.
3. No cambies nada y pulsa **Deploy**.

El modo en línea solo funciona desde la dirección de Vercel (dentro de Claude no puede conectarse a Supabase).
