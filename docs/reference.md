# Referencia de Whiteboard Bridge

Este es el texto del README anterior, con los enlaces ajustados a esta carpeta. La [página principal](../README.md) explica lo básico.


Pizarra web local y laboratorio de interoperabilidad, preparada para **GitHub Pages**. Interfaz en español, React + TypeScript, sin cuenta, backend, claves ni bibliotecas desde CDN. Los objetos se editan y conservan dentro de Bridge.

**El usuario confirmó el funcionamiento del pegado en Microsoft Whiteboard el 16-10-2026.** El modo se llama **Microsoft Whiteboard · editable**. Admite notas, texto y siete figuras básicas; el formato propio conserva también tinta, imágenes y conectores dentro de Bridge. PNG es una imagen aplanada. No se genera un archivo `.whiteboard`.

**Novedad de 0.6.0:** el sitio publica un agente de IA para Microsoft 365 Copilot que genera pizarras `.json` listas para importar y copiar completas a Microsoft Whiteboard. Ver [Crear pizarras con un agente de IA](#crear-pizarras-con-un-agente-de-ia).

## Espacio de trabajo y edición directa

La versión 0.5.0 conserva la reducción de la cabecera de 52 a 40 px y las barras inferiores de 56 a 40 px en escritorio, siguiendo la proporción de las capturas. Incluye lienzo blanco de puntos, herramientas flotantes en la parte inferior, paletas de notas/reacciones/figuras y zoom abajo a la derecha. El panel de propiedades se abre bajo petición. Una primera visita comienza con una pizarra vacía y las pizarras existentes se conservan.

- Un clic en una nota o figura permite escribir sobre ella. Arrastrar mueve el objeto. Enter o F2 edita la selección; Ctrl+Enter guarda, Escape cancela y Enter añade otra línea.
- El cambio de texto se deshace como una sesión completa. Se conserva la edición desde Propiedades como alternativa.
- **Configuración → Colores de las barras** permite cambiar por separado la barra superior y las inferiores/zoom. Son blancas por defecto, con contraste automático y colores guardados en este navegador. El tema no cambia esos colores.
- Configuración ofrece importación, exportación, formato del fondo, propiedades, tema y diagnóstico. Los nueve fondos y su color se guardan en `.wbridge`.
- El zoom va de 5 a **500 %**. Se retira el contador visible de objetos.
- Hay **12 plantillas editables**, con búsqueda, categorías y vistas previas reales: lluvia de ideas, plan de trabajo, mapa de ideas, DAFO, retrospectiva, prioridades, plan de proyecto, agenda, línea de tiempo, flujo, empatía y comparación. Al insertarlas se encuadra su contenido; un clic edita cada nota o figura.
- Las paletas de herramientas y la barra de selección comparten el fondo configurable de la barra inferior, blanco por defecto incluso con tema oscuro.
- Las reacciones, enlaces y el temporizador funcionan localmente. Compartir descarga una copia editable o una imagen; no crea una sesión colaborativa. Los comentarios son notas locales. No se implementan componentes Loop.

## Copiar hacia Microsoft Whiteboard

**Microsoft Whiteboard · editable** copia notas, texto y siete figuras básicas mediante un contenedor HTML de objetos. El usuario informó «Funciono el pegado» después de probar v0.4.0. Se registra como comprobación manual del usuario, sin atribuirle pruebas por navegador o tipo de objeto que no describió. Las pruebas automatizadas verifican el codec y el portapapeles de Chromium. El modo conserva su implementación; se retira el nombre y el aviso experimental. No incluye PNG; los tipos aún no admitidos muestran un mensaje antes de modificar el portapapeles.

Para diagnosticar la versión del destino, **Configuración → Diagnóstico de portapapeles → Capturar muestra Whiteboard** permite pegar un objeto de prueba copiado desde el original y descargar sus datos. Ver [WHITEBOARD_CLIPBOARD.md](WHITEBOARD_CLIPBOARD.md) para evidencia, alcance y pasos de captura.

## Crear pizarras con un agente de IA

**Configuración → Crear con un agente de IA** (o **Más herramientas → Crear con IA**) abre el paquete para crear un agente en Microsoft 365 Copilot. El agente lee el contexto que le entregues, hace preguntas cuando falta información, propone la estructura y entrega un `.json` que Bridge importa. La pizarra usa solo notas, texto y figuras básicas, así se copia completa a Microsoft Whiteboard.

| Archivo | Dónde va |
| --- | --- |
| [`instrucciones.txt`](../public/agente/instrucciones.txt) | Campo Instrucciones del agente, menos de 8.000 caracteres |
| [`conocimiento-pizarras-bridge.txt`](../public/agente/conocimiento-pizarras-bridge.txt) | Conocimiento del agente |
| [`configuracion.txt`](../public/agente/configuracion.txt) | Nombre, descripción, capacidad e iniciadores de conversación |
| [`ejemplo-pizarra.json`](../public/agente/ejemplo-pizarra.json) | Ejemplo válido para comparar o abrir en Bridge |

Los archivos se pueden copiar o descargar desde la página y funcionan sin conexión. El detalle está en [AGENTE_IA.md](AGENTE_IA.md).

## Importar y exportar una pizarra

El formato principal es **`.wbridge`**: un archivo JSON UTF-8 que conserva objetos editables, grupos, conectores, imágenes, posiciones, estilos y zoom.

- **Configuración → Importar**, **Más herramientas → Importar archivo** o **Ctrl+O**: abre `.wbridge` y JSON de Bridge como una nueva pizarra. También acepta PNG/JPEG/WebP/GIF como imágenes en el lienzo actual.
- **Configuración → Exportar → Pizarra editable · WBRIDGE** o **Ctrl+S**: descarga el proyecto completo.
- **Configuración → Exportar → Selección editable · WBRIDGE**: descarga solo la selección, incluyendo descendientes de grupos.
- **Configuración → Exportar → Formatos y ayuda**: muestra la tabla de compatibilidad y un archivo de ejemplo descargable.
- Se conservan exportaciones JSON, SVG y PNG. Las imágenes y el SVG son representaciones visuales.
- Importar valida el archivo antes de abrirlo y conserva la pizarra anterior. Si hay un error, el mensaje indica el objeto y el campo, por ejemplo `objeto 4 (id o4), campo label`. `.whiteboard` de Microsoft no tiene un importador validado.

La especificación, límites y comportamiento de grupos están en [FILE_FORMAT.md](FILE_FORMAT.md).

## Ejecutar en desarrollo

Se requiere Node.js 24 LTS (o una versión compatible >=22.12) y npm para compilar. Los visitantes del sitio publicado solo necesitan un navegador.

```powershell
cd whiteboard_bridge
npm ci
npm run dev
```

Abrir `http://127.0.0.1:5173/whiteboard_bridge/`. Usar localhost o HTTPS; abrir `index.html` con doble clic no ejecuta correctamente una aplicación de módulos.

```powershell
npm run check
npm run preview
```

Vista de producción: `http://127.0.0.1:4173/whiteboard_bridge/`. `npm run check` comprueba tipos, lint, 57 pruebas unitarias/integración y compilación, incluidas las rutas y recursos de Pages. Las pruebas adicionales se describen en [TESTING.md](TESTING.md).

## Publicar en GitHub Pages

1. Usar el repositorio existente [`SVN11X/whiteboard_bridge`](https://github.com/SVN11X/whiteboard_bridge), rama `main`.
2. Aplicar la corrección en una copia local del repositorio. Conservar `.github/workflows/deploy.yml` y `package-lock.json`. No subir `node_modules`.
3. Pages ya está habilitado. Para una instalación nueva, elegir **Settings → Pages → Build and deployment → Source: GitHub Actions**.
4. Hacer push a `main`. El workflow compila y publica exclusivamente `dist/` después de pasar las comprobaciones.
5. Abrir [`https://svn11x.github.io/whiteboard_bridge/`](https://svn11x.github.io/whiteboard_bridge/) cuando GitHub confirme el despliegue.

La versión 0.3.1 corrige la base a `/whiteboard_bridge/`. La configuración anterior usaba un guion y provocaba errores 404 al cargar JavaScript y CSS, aunque el despliegue terminara correctamente. `npm run build` comprueba las rutas generadas contra `GITHUB_REPOSITORY` en Actions. Ver [DEPLOYMENT.md](DEPLOYMENT.md) para aplicar el parche o cambiar el nombre.

## Uso

- Elegir una herramienta en la barra inferior y dibujar con el puntero. Mayús mantiene la proporción de una figura.
- **V** selecciona; Mayús + clic añade objetos; arrastrar un área o usar **L** permite seleccionar varios.
- **N** crea una nota; **T** un texto; **P/M/J** lápiz, rotulador y resaltador; **E** elimina objetos completos.
- Un clic edita texto; un arrastre mueve el objeto. El panel de propiedades opcional ofrece colores, tamaño, posición, rotación, opacidad, bloqueo, alineación y capas.
- Espacio + arrastrar desplaza. Ctrl + rueda amplía sobre el cursor. Dos dedos permiten desplazar y ampliar. El botón Ajustar centra el contenido.
- Los tiradores permiten redimensionar y rotar; el panel numérico ofrece una alternativa por teclado.
- Seleccionar **Conector**, pulsar un objeto de origen y otro de destino. El lado de unión queda fijo hasta que lo cambies. Los recorridos tienen codos de 90° y se ajustan con el cuadrado amarillo o arrastrando la línea. **Fijar conexión en el lienzo**, en la barra de selección, la mantiene completamente inmóvil aunque muevas sus figuras. El panel de propiedades permite volver al recorrido recto o automático. También se puede arrastrar desde un punto azul de la figura seleccionada, o dibujar una flecha entre dos figuras para conectarlas. Los extremos de una línea seleccionada se pueden arrastrar a otro objeto; Alt evita la unión automática.
- Ctrl + Z / Ctrl + Mayús + Z deshace/rehace; Ctrl + D duplica; Ctrl + G agrupa; Ctrl + Mayús + G desagrupa. En macOS se usa ⌘.
- Importar imágenes desde el botón o arrastrarlas al lienzo. Se aceptan PNG/JPEG/WebP/GIF y se normalizan a un fotograma PNG local.
- Pulsar el nombre de la pizarra para crear, abrir, duplicar, eliminar, respaldar o recuperar una versión. Para renombrar, abrir **Configuración → Ayuda → Nombre de esta pizarra**.
- **Configuración → Exportar → Pizarra editable · WBRIDGE** conserva objetos en Bridge; se mantiene JSON como alternativa. SVG y PNG son exportaciones visuales.

## Copiar y pegar

1. Seleccionar objetos y elegir un formato en el panel derecho.
2. Pulsar **Copiar selección** o Ctrl + C.
3. Pegar en Bridge con Ctrl + V para probar el formato propio; usar otro tablero o pestaña del mismo sitio para una prueba cruzada.
4. Para Microsoft, abrir Whiteboard Web con una cuenta compatible, pegar manualmente y verificar el tipo con sus herramientas normales.
5. Abrir **Configuración → Diagnóstico de portapapeles** para inspeccionar metadatos y registrar el resultado, navegador, cuenta, sesión y evidencia local.

Si el navegador rechaza un formato adicional, la interfaz informa el reintento y los MIME realmente escritos. No hay degradación silenciosa a imagen.

| Modo | Objetos editables en Bridge | Microsoft Whiteboard |
| --- | --- | --- |
| Microsoft Whiteboard · editable | Respaldo propio cuando el navegador lo permite | Pegado confirmado por el usuario; notas, texto y figuras básicas |
| Editable en Bridge | Sí, si el navegador admite `web application/x-whiteboard-bridge+json` | Sin verificar |
| HTML + texto | Pegado como texto si no hay formato propio | Interpretación del destino, sin validación externa |
| Texto plano | Texto | Sin validación externa |
| PNG | Imagen única | Visual; no demuestra natividad |
| Combinado | Formato propio si está disponible | El destino decide; sin validar |

## Datos y privacidad

Autoguardado con 650 ms de espera e IndexedDB; cinco versiones por pizarra, separadas al menos 15 segundos. No hay sincronización con otros dispositivos ni telemetría. Las cuotas y el borrado del almacenamiento dependen del navegador: descargar respaldos es la forma de conservar una copia independiente. Una segunda pestaña editando el mismo documento activa un aviso y pausa el autoguardado al detectar cambios.

La PWA funciona offline después de que se instale su caché. Las actualizaciones se activan con **Guardar y actualizar**. Todo el código distribuido se sirve desde el mismo origen. No se accede a una sesión de Microsoft desde el editor.

## Documentación

- [Portapapeles de Whiteboard, evidencia y captura](WHITEBOARD_CLIPBOARD.md)
- [Conexiones con puntos fijos y codos](CONNECTORS.md)
- [Formato editable e importación/exportación](FILE_FORMAT.md)
- [Agente de IA para generar pizarras](AGENTE_IA.md)
- [Auditoría del prototipo](AUDIT.md)
- [Arquitectura y elección del motor](ARCHITECTURE.md)
- [Investigación del portapapeles y Microsoft](CLIPBOARD_RESEARCH.md)
- [Matriz externa y procedimiento nativo](INTEROPERABILITY_MATRIX.md)
- [Pruebas y mediciones](TESTING.md)
- [Seguridad](SECURITY.md), [limitaciones](LIMITATIONS.md), [hoja de ruta](ROADMAP.md)
- [Informe de entrega](DELIVERY_REPORT.md)

`legacy/v0.1.0/` conserva el prototipo original para comparación; sus documentos son históricos. `windows/Inspect-Clipboard.ps1` conserva el diagnóstico opcional de Windows, separado del editor.
