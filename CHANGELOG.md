# Panel de cocina: registro de cambios

Cada versión corresponde a un commit de este repositorio, identificado por el código de la columna Commit. Para volver a una versión, basta con decirle a Claude "vuelve el panel a la v2.2". También se puede hacer a mano, como se explica al final.

Las recetas semanales (`recetas.json`) no cuentan como versión del panel: cambian cada semana y van en su propio archivo, así que volver a una versión anterior del panel no toca las recetas.

## Versiones

| Versión | Fecha | Commit | Qué cambió |
| --- | --- | --- | --- |
| v2.6.1 | 2026-12-28 | `a090c06` | El panel se actualiza solo: cada 10 minutos revisa `version.txt` y, si hay una versión nueva y no hay temporizadores en marcha, se recarga sin usar la copia guardada de la tablet. |
| v2.6 | 2026-12-28 | `0e96eab` | Del 26 de diciembre al 6 de enero, fuegos artificiales pequeños junto al reloj en lugar de la guirnalda, y cuenta atrás para Año Nuevo (Nochevieja, "¡Feliz Año Nuevo!" y "¡Feliz 2027!" hasta el 6 de enero). La guirnalda queda del 1 al 25 de diciembre. |
| v2.5 | 2026-12-13 | `ec9b2fd` | Las animaciones del tiempo y las luces navideñas vuelven a verse en la tablet: el ajuste de Android que quita animaciones las estaba apagando. Fechas y horas más robustas en navegadores antiguos. Temporizador de Inicio más minimalista: una fila de +1, +5, +10 y botones de icono. |
| v2.4 | 2026-12-06 | `a825841` | Anillo de progreso en el temporizador de Inicio. Bombillas navideñas con casquillo y halo que se encienden y apagan. Arreglo: el modo cocina ya no se carga encogido. El modo cocina abre solo la receta del día. |
| v2.3.1 | 2026-12-05 | `39797f1` | El botón Compras ya no intenta abrir una ventana nueva, que Fully gratis bloquea. |
| v2.3 | 2026-12-05 | `c5f1dfe` | Compras abre la app de Keep con un enlace `intent:`, que no necesita Fully PLUS. |
| v2.2 | 2026-12-03 | `d998782` | Animaciones: el tiempo con vida (lluvia, nubes, sol, viento), nieve solo cuando nieva de verdad, guirnalda navideña del 1 de diciembre al 6 de enero con cuenta atrás, vapor en el botón Cocinar, anillos en los temporizadores de cocina y fondo que cambia de tono según la hora. Todo se pausa en modo noche. |
| v2.1 | 2026-11-30 | `54cf7dd` | Compras abre directamente la lista de Keep. |
| v2.0 | 2026-11-30 | `4540062` | Segunda pantalla, Modo cocina: varios temporizadores con nombre, recetas paso a paso con temporizador por paso, ingredientes para tachar, mini reproductor y alarma visible en las dos pantallas. Colores compatibles con el navegador de la tablet (antes no se veían las barras de lluvia ni las tarjetas). |
| v1.3 | 2026-11-29 | `4c0ca2f` | Spotify real: lo que suena, carátula, play/pausa, anterior/siguiente, volumen y cambio de altavoz, incluido el Echo. |
| v1.2 | 2026-11-29 | `c20c0bb` | Agenda conectada a Google Calendar y avisos de Met Éireann, ambos a través de un servicio privado en Apps Script. |
| v1.1 | 2026-11-29 | `94f59ee` | El panel cabe en una sola pantalla de la tablet, sin scroll. |
| v1.0 | 2026-11-28 | `3743e4f` | Primera versión: reloj, tiempo de D24, aviso de lluvia, temporizador, recordatorio de contenedores de Greyhound, acceso a Keep, reproductor de ejemplo y modo noche de 22:00 a 7:00. |

## Problemas conocidos por versión

- **v2.2 a v2.4:** en la tablet no se veían las animaciones del tiempo ni el parpadeo de las luces, porque Android tenía las animaciones desactivadas por ADB. Se arregló en la v2.5.
- **v2.2 a v2.3.1:** el modo cocina se cargaba encogido, con la letra muy pequeña. Se arregló en la v2.4. Si hay que volver a una de esas versiones, avísale a Claude para que aplique el arreglo encima.

## Configuración fuera del código

Estas piezas no viven en este repositorio y no cambian al volver a una versión anterior:

- **Fully Kiosk:** la Start URL lleva tres datos al final: `api` (el servicio de Apps Script), `k` (su clave) y `sp` (el Client ID de Spotify). Además están activadas la pantalla completa y "Open Other URL Schemes".
- **Apps Script "Panel cocina":** entrega el calendario y los avisos de Met Éireann. Si se cambia su código, hay que publicarlo con Implementar → Gestionar implementaciones → Nueva versión, para que la dirección no cambie.
- **App de Spotify "Panel cocina":** su Redirect URI es `https://romomanquemilla.github.io/panel-cocina/`.
- **Tablet SM-T290:** apps sobrantes quitadas por ADB (la lista está en `~/samsung-quitadas.txt` en el Mac), animaciones de Android desactivadas, pantalla siempre encendida mientras carga y Proteger batería activado.
- **Enchufe Tapo P100:** se enciende a las 7:00 y se apaga a las 22:00.

## Publicar una versión nueva

Al subir cambios del panel, actualiza también `version.txt` con el número de versión: así la tablet se recarga sola en unos 10 minutos.

## Volver a una versión a mano

En una terminal, dentro de una copia de este repositorio, usando el código de la columna Commit (en el ejemplo, la v2.2):

```
git checkout d998782 -- index.html
git commit -m "Volver a la v2.2"
git push
```

GitHub Pages publica el cambio en uno o dos minutos. Después, recarga el panel en la tablet.
