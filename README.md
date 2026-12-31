[Read this page in English](README.en.md)

# Whiteboard Bridge

Una pizarra en una página web. Dibujas en ella y copias tus notas y figuras a Microsoft Whiteboard.

**[Abrir Whiteboard Bridge](https://svn11x.github.io/whiteboard_bridge/)**

![Una pizarra de Whiteboard Bridge con un diagrama de un proceso: inicio, definir tarea, una decisión y sus dos caminos.](docs/images/capture-board.es.svg)

## La idea en un minuto

Preparas las ideas de una reunión. Quieres que terminen en Microsoft Whiteboard como objetos que tu equipo pueda mover y corregir, no como una foto.

Con Bridge:

1. **✏️ Dibuja.** Pon notas, textos y figuras, o parte de una de las 12 plantillas.
2. **📋 Copia.** Elige los objetos y cópialos con el modo **Microsoft Whiteboard · editable**.
3. **📌 Pega.** En Microsoft Whiteboard, pega y sigue editando.
4. **💾 Guarda.** Descarga un respaldo de tu pizarra.

No pide cuenta y tus pizarras quedan en tu navegador.

**Límites:** se copian notas, texto y siete figuras básicas. La tinta, las imágenes y las líneas que unen figuras se quedan en Bridge. El pegado fue comprobado a mano el 16-10-2026, no en cada navegador.

## Palabras que vas a encontrar

| Palabra | Qué significa |
| --- | --- |
| Portapapeles | El lugar donde queda lo que copias antes de pegarlo. |
| Plantilla | Una pizarra ya armada que completas. |
| Respaldo | Un archivo con tu pizarra, para no perderla. |
| Agente de IA | Un asistente al que le das instrucciones y prepara un resultado. |

## Inicio rápido

Para usarla basta con [abrir la página](https://svn11x.github.io/whiteboard_bridge/). Para probar cambios en tu equipo necesitas [Git](https://git-scm.com/downloads) y [Node.js](https://nodejs.org/) 22.12 o superior, el programa que ejecuta el proyecto. Escribe esto en una terminal, la ventana donde se dan órdenes con texto:

```powershell
git clone https://github.com/SVN11X/whiteboard_bridge
cd whiteboard_bridge
npm ci
npm run dev
```

La terminal muestra una dirección. Abre `http://127.0.0.1:5173/whiteboard_bridge/` y aparece una pizarra vacía.

## Un paso más: qué pasa por dentro

![Dibujas en la página, copias los objetos y los pegas a mano en Microsoft Whiteboard.](docs/images/copy-flow.es.svg)

Al copiar, Bridge deja en el portapapeles una descripción de cada objeto. Microsoft Whiteboard la lee cuando pegas a mano. La página no entra en tu cuenta de Microsoft.

La pizarra se guarda sola en el navegador y no se sincroniza con otros equipos. Si borras los datos del navegador, se pierde. El respaldo es un archivo `.wbridge`, que puedes volver a abrir.

También puedes crear una pizarra con un agente de IA en Microsoft 365 Copilot. La página entrega sus instrucciones, y el resultado se importa a Bridge.

## Para profundizar

| Si quieres | Lee |
| --- | --- |
| Ver todas las funciones, atajos y formatos | [Referencia](docs/reference.md) |
| Saber qué puede fallar | [Limitaciones](docs/LIMITATIONS.md) |
| Crear el agente de IA | [Agente de IA](docs/AGENTE_IA.md) |
| Saber cómo se copia a Microsoft | [Portapapeles](docs/WHITEBOARD_CLIPBOARD.md) |
| Entender el código | [Arquitectura](docs/ARCHITECTURE.md) |

## Contribuir

Propón un cambio con una solicitud en GitHub. Antes, ejecuta `npm run check`.

## Licencia

El código usa la licencia [MIT](LICENSE), que permite usarlo y modificarlo. Las bibliotecas de terceros conservan las [suyas](licenses/README.md).
