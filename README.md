# Bomberman · Salas

Juego de Bomberman en un solo archivo (`index.html`), sin build ni dependencias locales.
Incluye bombas sólidas, mobs, eventos aleatorios, niveles infinitos y salas
multijugador P2P por código (WebRTC vía PeerJS).

## Jugar

- Producción: <https://bomberman-oppenlabs.vercel.app>
- Local: abre `index.html` en el navegador o sirve la carpeta:

```bash
python3 -m http.server 8080
```

## Controles

| Acción | Teclado | Táctil |
| --- | --- | --- |
| Mover | Flechas / WASD | D-pad |
| Poner bomba | Espacio / J | Botón BOMBA |
| Pausa | Esc / P | Botón PAUSA |
| Pantalla completa | F | — |

## Multijugador

1. **Crear sala** genera un código de 4 caracteres.
2. Comparte el código; los demás eligen **Unirse** e introducen el código.
3. El anfitrión es la autoridad del juego; se admiten hasta 4 jugadores.

El emparejamiento usa el broker público de PeerJS (`0.peerjs.com`), así que no
hace falta backend propio.

## Despliegue

El repositorio está pensado para Vercel como sitio estático:

- `index.html` en la raíz → entrada del sitio.
- `icon.svg` y `manifest.webmanifest` → icono y PWA instalable.
- `vercel.json` → redirección de `/Bomberman.html` a `/` y cabeceras de caché.

Cada push a `main` se despliega automáticamente si el proyecto de Vercel está
conectado al repositorio.
