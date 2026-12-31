<p align="center">
  <img src="../assets/branding/app-icon-256.png" alt="WORSYRA Studio" width="84" height="84" />
</p>

# Guía de Usuario — WORSYRA Studio

<p align="center">
  <a href="./USER_GUIDE.md"><img src="https://img.shields.io/badge/Idioma-Espa%C3%B1ol%20(Activo)-0284c7?style=for-the-badge" alt="Español" /></a>
  <a href="./USER_GUIDE.en.md"><img src="https://img.shields.io/badge/Language-English-1e293b?style=for-the-badge" alt="Read in English" /></a>
  <a href="https://github.com/dkript-web/worsyra-studio/releases/download/v1.0.0/WORSYRA-Studio-Guia-de-Usuario-v1.0.0.pdf"><img src="https://img.shields.io/badge/Descargar-PDF%20Oficial-047857?style=for-the-badge" alt="Descargar PDF" /></a>
</p>

> **Versión documentada:** `v1.0.0` (Lanzamiento Público Oficial) · **© 2026 Dkript Inc. Todos los derechos reservados.**  
> **Descargar en PDF:** [`WORSYRA-Studio-Guia-de-Usuario-v1.0.0.pdf`](./WORSYRA-Studio-Guia-de-Usuario-v1.0.0.pdf) · **English:** [`USER_GUIDE.en.md`](./USER_GUIDE.en.md) / [`PDF (EN)`](./WORSYRA-Studio-User-Guide-v1.0.0-EN.pdf)  
> **Acceso de Lanzamiento:** Todas las funciones completas (incluyendo módulos Pro) están habilitadas gratuitamente por tiempo limitado de lanzamiento. Al abrir por primera vez, acepta el **Acuerdo Legal (EULA)** y configura tus Biblias/Cantos (o pulsa **`Continuar sin archivos`** para iniciar al instante sin errores).  
> Esta guía está pensada para **voluntarios de proyección, líderes de alabanza, pastores y equipos de transmisión**. Está redactada en lenguaje sencillo, paso a paso y con capturas reales de la aplicación.  
> **Interfaz limpia, tooltips inteligentes, Tema Claro/Oscuro, Idioma ES/EN y Créditos/Licencia:** los botones de acción usan el paquete de **83 íconos propios de WORSYRA Studio** con tooltips flotantes inteligentes (`0.4 s` de retardo) que nunca se recortan en bordes ni contenedores. Desde **Configuración (`⚙`)** en la barra superior puedes alternar entre **Tema Oscuro / Claro**, cambiar el idioma de la interfaz (**Español / English** o instalar paquetes `.worsyra-lang.json` por separado), bloquear el tamaño de paneles, gestionar la optimización automática de Media y consultar la sección **Licencia, Autoría y Créditos** (derechos propietarios de **Dkript Inc.** y atribución técnica de FFmpeg y librerías de terceros).

![Panel de Configuración: Tema Oscuro/Claro, Idioma ES/EN instalable y rendimiento](./images/14-configuracion-modal.png)

---

## Tabla de Contenido

1. [Conoce tu Cabina de Producción](#1-conoce-tu-cabina-de-producción)
2. [Tu Primer Servicio en 5 Minutos](#2-tu-primer-servicio-en-5-minutos)
3. [Buscar Cantos y Biblias al Instante (sin cortar En Vivo)](#3-buscar-cantos-y-biblias-al-instante-sin-cortar-en-vivo)
4. [Pantalla Provisional para Fotos y Videos](#4-pantalla-provisional-para-fotos-y-videos)
5. [Pantallas Múltiples, Fondos y Cámara como Pantalla Principal](#5-pantallas-múltiples-fondos-y-cámara-como-pantalla-principal)
6. [Protección en Vivo: Candados Anti-Errores y Secciones Ajustables](#6-protección-en-vivo-candados-anti-errores-y-secciones-ajustables)
7. [Biblioteca `Media`: Canciones ES/EN, Biblias, Presentaciones y Fotos/Videos](#7-biblioteca-media-canciones-esen-biblias-presentaciones-y-fotosvideos)
8. [Estudio de `Transmisión` (4K y Multiplataforma)](#8-estudio-de-transmisión-4k-y-multiplataforma)
9. [Salidas Independientes, Pantalla de Escenario y Respaldos](#9-salidas-independientes-pantalla-de-escenario-y-respaldos)
10. [Atajos de Teclado y Preguntas Frecuentes](#10-atajos-de-teclado-y-preguntas-frecuentes)
11. [Planes y Funciones: Edición Gratuita vs. Edición Pro (De Pago)](#11-planes-y-funciones-edición-gratuita-vs-edición-pro-de-pago)

---

## 1. Conoce tu Cabina de Producción

Al abrir **WORSYRA Studio**, llegarás directamente a la pestaña **Producción**. Todo funciona **sin internet** (tus canciones, biblias, servicios y configuraciones se guardan automáticamente en tu equipo).

![Vista general de la cabina de Producción en WORSYRA Studio](./images/01-produccion-general.png)

### Las 5 zonas clave de la pantalla

| Zona | Ubicación | Para qué sirve |
| --- | --- | --- |
| **Barra superior** | Arriba | Cambiar entre **Producción**, **Media**, **Transmisión** y **Salidas**; elegir servicio o crear uno nuevo (`+`); abrir salida externa, reloj digital, **Configuración (`⚙`)** (Tema Claro/Oscuro, bloqueo de paneles y optimización automática de Media) y atajos (`?`). |
| **Servicio** | Izquierda arriba | Lista ordenada de todo lo que se presentará en el culto (anuncios, cantos, biblias, fotos, videos, audio). Arrastra para reordenar; termina limpiamente encima de **`Buscar`**. |
| **Escenario (Monitores)** | Centro arriba | **Previa (barra verde):** solo la ves tú para preparar lo siguiente. **Templo (barra roja):** lo que está viendo la congregación. Incluye enviar a vivo (`F5`), grabar transmisión (`.webm`), **`Stream`** y **`Foco`** a máxima amplitud. Si enciendes una cámara, aparece automáticamente un monitor compacto **`LIVE`** (`Cam 1`). |
| **Salidas** | Centro medio | Miniaturas reales en vivo de tus cámaras (`Cam 1`, `Cam 2`), pantallas asignadas (`Templo`, virtuales) y transmisión en una franja de altura proporcional fija. Desde aquí eliges prioridades (`1ª` / `2ª`), proyectas en pantallas físicas, cambias qué pantalla ves en **`Foco`**, configuras fondos con clic derecho y activas el candado `🔒`. |
| **Al Aire / Previa y Dock** | Derecha (altura completa) | Ocupa **toda la altura hasta abajo** para leer cómodamente las estrofas o versículos **Al Aire** (o la **Previsualización / Pantalla Provisional** sin cortar lo que está al aire). Al fondo derecho permanecen siempre fijos los controles de emergencia (`Anterior`, `Siguiente`, `Blackout [B]`, `Limpiar [C]`, `Logo`). |
| **Buscar (ancho ampliado)** | Abajo bajo Servicio y Escenario | Ocupa el ancho combinado de **`Servicio` + `Escenario` + `Salidas`** en una rejilla multi-columna muy fácil de leer. Incluye buscador instantáneo, filtros concisos (`Todo`, `Cantos`, `Biblia`, `Slides`, **`Media`** [fotos, videos y audio], `★`) y el selector desplegable **`🌐 ES · EN ▾`** (guardado solo para el servicio actual). |

![Cabina de Producción en Tema Claro balanceado (Estudio diurno)](./images/13-tema-claro-produccion.png)

> **Regla de oro para operar sin nervios:**  
> - **Verde (`PREVIA`)** = preparación privada del operador.  
> - **Rojo (`EN VIVO`)** = proyectándose ahora en las pantallas del servicio.  
> - **Aislamiento total:** Lo que mezclas en **Transmisión** (cámara + capa) **nunca sale** en las pantallas del templo; la congregación solo ve las pantallas asignadas al servicio.

---

## 2. Tu Primer Servicio en 5 Minutos

1. **Crea o elige un servicio:** Arriba a la izquierda usa el selector de servicio o pulsa **`+ Nuevo`**.
2. **Prepara el primer recurso:** Haz clic en cualquier elemento del panel **`Servicio`** (izquierda). Verás su diapositiva en **`Previa`** (barra verde).
3. **Sal En Vivo:** Pulsa el botón rojo **`Enviar a Vivo [F5]`** (envía lo que preparaste en `Previa` hacia `Templo`, o presiona la tecla **`F5`** o haz doble clic sobre el elemento).
4. **Graba tu transmisión sin salir de Producción:** Cuando necesites guardar un respaldo en video (`.webm`) de la transmisión, pulsa **`● Grabar`** directamente en la barra de **`Escenario`** (se pondrá en **`■ Grabando`**; vuelve a pulsarlo al terminar para guardar el archivo). Está 100% sincronizado con `Transmisión`.
5. **Avanza las letras o diapositivas:**
   - Usa **`Siguiente`** / **`Anterior`** abajo a la derecha (o las teclas **`→`**, **`Espacio`** y **`←`**), o haz clic directamente en cualquier estrofa en el **Seguidor En Vivo** (panel derecho).
   - **Cambio de idioma en vivo (`ES ⇄ EN`):** Si el canto tiene versión bilingüe vinculada (como *Sublime Gracia* / *Amazing Grace*), verás los botones **`ES`** / **`EN`** arriba en el Seguidor En Vivo para cambiar la letra al instante en 1 clic.
6. **Controles de seguridad siempre a mano (esquina inferior derecha):**
   - **`Blackout` (`B`):** pone la pantalla completamente en negro al instante.
   - **`Limpiar texto` (`C`):** quita la letra dejando solo el fondo limpio.
   - **`Logo` (`L`):** muestra la pantalla de espera **WORSYRA Studio** (o haz **clic derecho → `Configuración…`** sobre el botón para subir desde tu PC o elegir desde *Media* el logo/imagen de espera de tu iglesia y ajustar entre `Logo centrado` o `Completa 16:9`). Todas las pantallas de espera incluyen un discreto pie translúcido bilingüe (`Desarrollado por` / `Powered by` + logo **Dkript Inc.** · `dkript.com`).
7. **Insertar un aviso improvisado:** Pulsa **`Rápida`** en el encabezado de *Servicio* para escribir una diapositiva de texto rápida y enviarla en vivo en segundos.

> **Consejo:** Haz **clic derecho** sobre cualquier elemento del Orden del Servicio para duplicarlo, subirlo/bajarlo, enviarlo directo EN VIVO o quitarlo.

---

## 3. Buscar Cantos y Biblias al Instante (sin cortar En Vivo)

Si el pastor o líder de alabanza pide un canto o un versículo que no estaba en el orden, no necesitas salir de Producción ni interrumpir lo que está proyectándose:

![Búsqueda rápida de rango bíblico Génesis 1:1-12 abajo con previsualización agrupada y acciones de Servicio y Transmisión](./images/02-busqueda-biblia-previa.png)

1. Ve a la barra **`BUSCAR`** en la parte inferior central.
2. Escribe cualquier fragmento del título de un canto, una cita bíblica o una frase — **no necesitas escribirla exacta**:
   - **Cantos con búsqueda parcial y tolerante a errores:** aunque escribas solo una parte de una palabra (`blime`, `calvar`) o con errores de ortografía/acentos (`sublyme grasia`, `cuan grnade`, `haleluya`), el sistema encuentra la alabanza automáticamente.
   - **Biblias flexibles, rangos y listas:** acepta espacios o dos puntos (`Juan 3:16`, `Juan 3 16`, `Fil 4 13`, `Salmos 23:1-6`, `John 3:16`), rangos con pequeños errores tipográficos (`Geneis 1:1-12`, `Juna 3:16`, `Saloms 23`), listas separadas por coma (`Génesis 1:1-3, 5, 8-12`) y frases parciales sin acentos (`tal manera amo dios`).
   - **Agrupar varios versículos con `Ctrl + clic` o `Shift + clic`:** sobre los versículos encontrados abajo puedes usar **`Shift + clic`** para seleccionar un rango continuo o **`Ctrl + clic`** (`Cmd + clic` en macOS) para sumar o quitar versículos específicos (por ejemplo `1, 3 y 5`). Al instante se agrupan en una barra verde arriba de la lista y se previsualizan completos a la derecha.
   - Puedes filtrar por **`Todo`**, **`Cantos`**, **`Biblia`**, **`Slides`**, **`Fotos`**, **`Videos`** o **`★`** (favoritos).
   - **Selector de idiomas por servicio (`🌐 ES · EN ▾`):** por defecto están marcados **Español (`ES`)** e **English (`EN`)** y es compatible automáticamente con cualquier idioma que importes en el futuro. Haz clic en **`🌐 ES · EN ▾`** para activar o desactivar idiomas usando sus casillas: el ajuste se guarda **solo para el servicio/sesión actual** sin modificar el resto del sistema.
3. Los cantos, escrituras y slides aparecen en una **lista limpia solo con el título** para encontrarlos rapidísimo. Si un canto tiene varias interpretaciones por artista agrupadas, verás una insignia morada (por ejemplo **`4V`**); si buscas un rango bíblico (`Génesis 1:1-12`), aparece arriba la fila agrupada completa (`12v · RVR1960`) lista en 1 clic.
4. **Haz clic en un resultado (o arma un grupo con `Ctrl`/`Shift`):**
   - Su contenido completo se abre en el **panel derecho (`Previsualización`)** **sin cambiar ni interrumpir lo que está EN VIVO**.
   - Si es un **grupo de versículos**, puedes elegir **`Versículos por slide: 1 | 2 | 3`** directamente ahí antes de enviarlo.
   - Si la canción tiene múltiples interpretaciones agrupadas (`≥ 60%` misma melodía), verás el selector **`Versión / Artista`** para elegir la versión exacta (por ejemplo *Paul Baloche*, *Danilo Montero* o *Tradicional*) antes de proyectarla.
   - Revisa la letra o el pasaje y, cuando estés listo:
     - Pulsa **`Presentar EN VIVO`** (o haz doble clic en la estrofa/versículo deseado) para proyectarlo inmediatamente: **el panel derecho cambia automáticamente a la pestaña `Al Aire`** para que empieces a avanzar versículos o estrofas de inmediato sin hacer un clic extra.
     - Pulsa **`Agregar grupo a Transmisión`** para proyectar el pasaje agrupado activando automáticamente la capa de Biblia en la vista **`Templo + Stream`** y cambiando también a **`Al Aire`**.
     - O pulsa **`+ Al servicio`** para guardar el grupo en el Orden del Servicio y leerlo más adelante sin cambiar lo que está al aire.
   - Puedes volver en cualquier momento entre **`Al Aire`** y **`Previa`** en la cabecera derecha.

---

## 4. Pantalla Provisional para Fotos y Videos

Cuando necesitas mostrar una **fotografía** o reproducir un **video** espontáneo durante la predicación o anuncios sin alterar el Orden del Servicio:

![Búsqueda de fotos con miniaturas y Pantalla Provisional 16:9 en el panel derecho](./images/03-pantalla-provisional-foto.png)

1. En la barra **`BUSCAR`** de abajo, pulsa la pestaña **`Fotos`** o **`Videos`** (o escribe el nombre en **`Todo`**).
2. Verás cada foto y video **con su miniatura visual** junto al título para identificarlos al instante.
3. **Haz clic en la foto o video:**
   - Se genera automáticamente una **Pantalla Provisional 16:9** en el panel derecho **sin interrumpir la proyección actual**.
   - Si es un **video**, puedes reproducirlo, pausarlo y revisar el punto exacto localmente antes de sacarlo al aire, además de activar o desactivar **`Bucle`**.
   - Puedes alternar el encuadre entre **`Contener`** (sin recortes) y **`Cubrir`** (llenando toda la pantalla).
4. **Para proyectarlo:**
   - Pulsa el botón rojo **`Presentar EN VIVO (Provisional)`**. La foto o video sale inmediatamente en las pantallas del templo y en transmisión **sin ensuciar tu Orden del Servicio**.
   - Cuando termines, pulsa **`Quitar provisional`** y la pantalla volverá automáticamente al canto o diapositiva anterior.
   - Si prefieres dejar esa foto o video guardado dentro de la lista del culto, pulsa **`+ Al servicio`**.

---

## 5. Pantallas Múltiples, Fondos y Cámara como Pantalla Principal

En el centro de Producción tienes el panel **`Salidas y Cámaras Activas`** con miniaturas reales en vivo de tus cámaras, pantallas asignadas y la transmisión.

### A. Cómo usar tu Cámara Prendida como Pantalla Principal (`1ª Principal`)
- Cuando enciendes o conectas una cámara (incluso una cámara **4K UHD**), WORSYRA Studio la detecta automáticamente y muestra un monitor **`Cámara En Vivo`** con su resolución real (por ejemplo `4K · 3840×2160 · 30fps`) y selector rápido **`4K Auto | 1080p | 720p`**.
- Para poner la cámara como **Pantalla Principal de Transmisión**, simplemente pulsa **`1ª`** en la miniatura de **`1. Cámara Principal`** (o pulsa **`1ª Principal`** en el monitor automático de cámara).
- Luego elige qué fuente va encima como **`2ª Miniatura`** (por ejemplo **`2. Salida Templo`** para superponer las letras del templo en la transmisión).

![Vista Templo + Stream mostrando la salida limpia del templo junto a la transmisión compuesta](./images/05-templo-y-transmision.png)

- **Supervisar Templo y Transmisión juntos:** Haz clic en el botón **`Templo + Stream`** (o en la miniatura **`Salida Transmisión`**) para ver lado a lado lo que ve la congregación (limpio) y lo que sale por internet (cámara + capa). La miniatura y salida de Transmisión reproducen fielmente **el mismo fondo real que el Templo** (degradados, fotos de fondo, videos animados en bucle infinito, fotos/videos en primer plano y capas de presentación).
- **Colocar la capa `2ª` en cualquier posición:** Usa los botones rápidos de la cabecera (`↖ ▲ ↗ ◎ ↙ ▬ ↘ ⛶ ⊘`) para mover la miniatura a cualquiera de las **4 esquinas, Arriba, Abajo/Tercio Inferior, Centro, Pantalla Completa u Ocultar**, y `- / +` para escalar su tamaño. También puedes hacer **clic derecho** sobre el monitor de Transmisión.
- **Expandir la miniatura temporalmente al 100%:** Haz **doble clic** sobre la miniatura `2ª` (o sobre su tarjeta) para ampliarla al 100% momentáneamente **sin perder quién es `1ª Principal` ni `2ª Miniatura`**. Vuelve a hacer doble clic o presiona **`Esc`** para devolverla a su esquina.

### B. Cómo asignar varias pantallas físicas (y agregar nuevas vistas previas con clic derecho)
1. Pulsa **`+ Asignar pantalla`** en la cabecera de **`Salidas`** o haz **clic derecho en cualquier espacio vacío** dentro de **`Salidas`** para elegir directamente: **`+ Nueva Presentación (vista previa)`**, **`+ Nueva Cámara (vista previa)`**, **`+ Nueva Pantalla Física`** o **`+ Nueva Pantalla Virtual`**.
2. Pon un nombre claro (ej. *Proyector Central*, *Pantallas Laterales*, *TV Lobby* o *Vista Predicador*).
3. En **Pantalla física asignada**, elige el monitor externo detectado por Windows/macOS (o deja *Pantalla Virtual* si no tienes monitor extra).
4. En **Contenido (aislado de Transmisión)**, elige:
   - **`Servicio En Vivo (Cantos, Biblias, Fotos)`** — puedes asignarlo a cuantas pantallas quieras.
   - **`Presentación asignada (compartible)`** — puedes asignar la **misma presentación a 2 o más pantallas físicas a la vez**, o una presentación distinta a cada pantalla.
5. Pulsa **`Asignar salida`**. Cada pantalla aparecerá como miniatura en vivo con su botón propio **`Proy. / ON`** para encender o apagar ese monitor físico directamente.
6. **Atajo desde `Servicio`:** haz **clic derecho** sobre cualquier ítem del **Servicio** (Canto, Escritura, Presentación, Foto o Video) para **asignarlo directamente a una vista previa ya creada en `Salidas`** o elegir **`+ Nueva vista previa en Salidas`** en 1 clic.

### C. Configurar Fondos de Cantos, Escrituras y Diapositivas (Clic Derecho en `Servicio` o en `Salidas`)

![Ventana compacta de configuración de salida, pantalla física y fondo con vista previa](./images/04-configurar-salida-fondo.png)

1. **Por canto o escritura individual en `Servicio`:** haz **clic derecho** sobre cualquier **Canto** o **Escritura** dentro de la lista **`Servicio`** y selecciona **`Configurar fondo y estilo...`** para asignarle su propio **Tema visual**, **Color/Degradado**, **Foto de fondo** o **Video animado en bucle** (con vista previa en vivo de ese canto/versículo). Ese fondo se aplica automáticamente en *Previa*, *Templo*, *Salida Externa* y *Transmisión*.
2. **Por pantalla completa en `Salidas`:** haz **clic derecho** sobre cualquier miniatura de **`Salidas`** (por ejemplo *Salida Templo*) y elige **`Configurar salida, pantalla y fondo...`**.
3. En **Fondo y Estilo (Cantos, Escrituras y Diapositivas)** selecciona:
   - **Tema visual predefinido**
   - **Color o degradado personalizado** (con paleta rápida o selector de color)
   - **Foto de fondo** (elige cualquier imagen de tu biblioteca *Media*)
   - **Video en bucle** (elige un fondo animado ligero en streaming)
4. Ajusta el **color de texto**, **tamaño de letra** y **alineación** observando el resultado al instante en la vista previa superior.
5. Pulsa **`Guardar configuración`** (o **`Guardar fondo`**). El cambio se guarda en SQLite y se aplica inmediatamente.

### D. Modo Foco Ampliado (Supervisión Máxima + Cambio Manual de Salida)

![Modo Foco ampliado mostrando una salida elegida manualmente en Salidas y Cámaras Activas](./images/11-modo-foco-ampliado.png)

1. Pulsa **`Foco`** en la barra de **`Escenario`** para ampliar al máximo posible el monitor central manteniendo siempre proporción `16:9` limpia y sin recortes.
2. Al abrir **`Foco`**, siempre muestra automáticamente la salida marcada como **`1ª PRINCIPAL`** (por ejemplo tu cámara principal o la salida del templo si es principal).
3. Si deseas inspeccionar otra pantalla en grande sin cambiar prioridades `1ª` / `2ª`, simplemente **haz clic sobre cualquier miniatura** en **`Salidas`** (incluso *Salida Templo*, *Pantallas Laterales* o *Salida Transmisión*). El monitor central cambiará inmediatamente a esa salida y la tarjeta quedará resaltada en azul.
4. Para regresar a tu salida principal en 1 clic, pulsa el botón **`Volver a Principal`** junto al título de *En Foco*, o pulsa **`Estudio`** para volver a la vista de monitores múltiples.

---

## 6. Protección en Vivo: Candados Anti-Errores y Secciones Ajustables

WORSYRA Studio incluye dos candados pensados para que nadie mueva nada por accidente durante una reunión en vivo:

1. **Candado pequeño de `Salidas y Cámaras Activas` (`🔒`):**
   - Está en el extremo derecho de la cabecera de **`Salidas y Cámaras Activas`**.
   - Cuando está cerrado (**`🔒 Bloq.`**), **impide**:
     - Cambiar prioridades `1ª` / `2ª`.
     - Mover o redimensionar la capa miniatura.
     - Agregar pantallas o abrir la configuración por clic derecho.
   - Actívalo en cuanto quede lista tu configuración antes de comenzar la transmisión.
2. **Secciones ajustables en TODA la aplicación + Candado de diseño (`Bloquear`):**
   - Puedes arrastrar las líneas divisorias en **todas las vistas** — **Producción**, **Media** (menú lateral, Canciones, Biblias, Presentaciones, Media, Temas y MySQL), **Transmisión** y **Salidas** — con doble clic en cualquier divisor para restablecerlo y límites seguros sin cortes ni distorsiones.
   - Cuando llegues al ajuste ideal, activa el candado **`Bloquear`** en *Escenario* o en **Configuración (`⚙`)** para proteger tus anchos en todas las vistas.

---

## 7. Biblioteca `Media`: Canciones ES/EN, Biblias, Presentaciones y Fotos/Videos

Haz clic en **`Media`** en la barra superior para administrar todo tu material organizado en 5 apartados laterales:

### Canciones (Catálogo ES/EN + Agrupación por Artista + Acordes separados)
![Módulo Media - Canciones con catálogo bilingüe ES/EN, agrupación de versiones por artista y editor](./images/06-media-canciones.png)

- Usa las pestañas **`Todas`**, **`Español`** y **`English`** o escribe cualquier fragmento o texto aproximado en el buscador instantáneo (soporta **búsqueda parcial** como `blime` y **tolerancia a errores** como `sublyme grasia`, sin importar tildes ni mayúsculas).
- **Agrupación automática por melodía y artista (`≥ 60%`):** Las alabanzas que corresponden a la misma melodía con pequeñas diferencias de letra o interpretadas por distintos artistas (`≥ 60%` de coincidencia) se agrupan automáticamente bajo una sola canción maestra con la insignia **`N ver.`** en lugar de aparecer duplicadas en la base de datos. Al abrirla, la barra **`Versiones / Artistas`** te permite cambiar entre interpretaciones en 1 clic sin perder ninguna letra. Las canciones con melodías distintas (`< 60%`) permanecen siempre independientes.
- Por defecto usa tu base local **`SQLite Local`** (funciona 100% sin internet). Si tu iglesia conecta un servidor central, puedes alternar al instante a **`MySQL`**.
- Los cantos bilingües muestran la insignia **`ES⇄EN`** y el botón **`Ver en English` / `Ver en Español`** para saltar entre idiomas.
- **Acordes separados para músicos:** Los acordes escritos entre corchetes (`[G]`, `[Dm]`, `[Solm]`) se limpian automáticamente en la pantalla de la congregación y se muestran aparte en la Pantalla de Escenario (Stage Display) para los músicos.
- Si haces cambios sin guardar, verás la etiqueta **`Sin guardar`** y el sistema te avisará antes de salir para que nunca pierdas tu trabajo.

### Biblias (`RVR1960` Español y `KJV` English + Grupos de Versículos + Importación)
![Módulo Media - Biblias con selección múltiple agrupada de Génesis 1:1-12 y envío a Servicio o Transmisión](./images/07-media-biblias.png)

- Busca por cita o rango (`Génesis 1:1-12`, `Geneis 1:1-12`, `Génesis 1:1-3, 5, 8-12`, `Juan 3:16`, `Salmos 23:1-6`, `John 3:16`) o por texto libre. Al escribir un rango como **`Génesis 1:1-12`**, todos los versículos del rango se seleccionan y agrupan automáticamente.
- También puedes armar tu propio grupo personalizado haciendo **`Shift + clic`** (rango continuo), **`Ctrl + clic`** / **`Cmd + clic`** (versículos específicos no continuos, por ejemplo `1, 3 y 5`) o pulsando **`Todo`**.
- Elige la plantilla visual y cuántos versículos mostrar por diapositiva (`1`, `2` o `3`), y pulsa **`Enviar EN VIVO`**, **`Agregar grupo a Transmisión`** (activa automáticamente la capa de Biblia en Transmisión) o **`+ Al servicio`** para leerlos durante el culto. También puedes usar **clic derecho** sobre el grupo seleccionado.
- Puedes definir una **Biblia predeterminada independiente para Español y otra para Inglés** pulsando la estrella **`★`**, e importar traducciones adicionales autorizadas en **7 formatos** (`XML <bible>`, `.xmm`, `Zefania`, `OSIS`, `USFX`, `JSON` y `CSV`).

### Presentaciones Avanzadas estilo Word, Estilos Diferenciados, Listas, Columnas e Imágenes Interactivas
![Editor de Presentaciones estilo Word con selector de tipografías, listas multinivel, columnas, resaltado e inserción de imágenes](./images/12-editor-capas-presentaciones.png)

- **Presentaciones con Pestañas estilo Word (`Texto`, `Fondo y Estilo`, `Capas`) y Mini Editor Enriquecido Avanzado:**
  - **`Texto`:** amplia zona de escritura con **7 familias tipográficas** (incluyendo *Geométrica Futurista*, *Moderna Limpia*, *Editorial Clásica*, *Impacto Display*, *Minimalista Ligera*, *Elegante Caligráfica* y *Estudio Técnico*), tamaño sobre texto seleccionado o diapositiva, negrita, cursiva, subrayado, tachado, mayúsculas (`AA`), color de texto, **resaltador/marcador (highlighting)**, deshacer/rehacer y limpiar formato.
  - **Listas, Multinivel, Citas y Columnas:** inserta **listas con viñetas (Bullet list)**, **listas numeradas (Numbering)** y **listas multinivel** usando los botones de sangría o directamente las teclas `Tab` / `Shift+Tab`, bloques de cita destacada, **división en 1, 2 o 3 columnas (`1C` / `2C` / `3C`)** e interlineado (`1.15×`, `1.32×`, `1.55×`).
  - **Imágenes estilo Word / PowerPoint + Importar desde PC y Galería Completa (`Imagen`):** agrega imágenes desde la **galería completa de Media** (filtrable por búsqueda y por **carpeta**) o pulsa **`Importar desde PC`** para subir una foto nueva al instante. Sobre la vista previa `16:9` puedes arrastrar, redimensionar desde sus **8 puntos (4 esquinas + 4 lados)** y elegir todos los ajustes de Word/PowerPoint: **`Detrás texto`**, **`Delante texto`**, **`Cuad. Izq.`** (texto fluye a la derecha sin encimarse), **`Cuad. Der.`** (texto fluye a la izquierda), **`Arriba/Abajo`** y **`Fondo 100%`**, además de **Orden Z** (`Al frente`, `+Z`, `−Z`, `Al fondo`), **Alineación** (`Izq`, `Centro`, `Der`, `Medio`), **Rotación ±90°**, **Voltear ↔ / ↕**, **Encuadre** (`Completa`, `Cubrir`, `Estirar`), **Sombra** y **Opacidad**.
  - **Protección anti-desbordamiento y Auto-distribución:** el encabezado es principal en la Diapositiva 1 y **opcional** en las demás (al dejarlo vacío ganas más espacio vertical). El medidor inferior muestra el uso real del espacio y el **tope máximo seguro de letra** (el texto siempre respeta los márgenes elegantes sin tocar los bordes, mientras que las imágenes sí pueden cubrir el 100% del fondo). Con **`Auto-dividir`** activo, el texto excedente se distribuye automáticamente en nuevas diapositivas.
  - **`Fondo y Estilo`:** elige un **`Estilo`** visual claramente diferenciado (cada estilo combina tipografía, color de acento, alineación y fondo propios), selecciona cualquiera de los **Fondos Animados (Loop infinito)** (`Aurora`, `Pergamino`, `Santuario`, `Serenidad` o cualquier video de tu biblioteca, con botón **`Aplicar a todas`** para asignarlo a toda la presentación en 1 clic) o un **Fondo estático** pasando el mouse sobre las miniaturas para previsualizar en vivo. Los videos integrados usan formato **MP4 H.264 Main `720p@30fps` ultra-ligero** (decodificados por hardware con 1%–3% CPU) y se pausan automáticamente en *Blackout*, *Logo Hold* o ventana oculta.
  - **`Capas`:** editor visual de capas arrastrables y redimensionables (`+ Texto`, `+ Forma`, `+ Imagen`) y plantillas de 1 clic.
- **Temas Visuales Reutilizables (`Media → Temas`):** crea, duplica y edita temas propios (tipografía, tamaño, colores, alineación y fondos degradados/sólidos) reutilizables en canciones, biblias y presentaciones.
- **Papelera Temporal de Sesión (`Media → Papelera`):** si eliminas por error una canción, presentación, archivo o carpeta de Media durante tu trabajo, pasa temporalmente a la Papelera para **restaurarlo en 1 clic mientras la aplicación siga abierta**. **Al cerrar WORSYRA Studio la Papelera se vacía automáticamente de forma permanente** y ya no se podrá recuperar (evitando ocupar espacio muerto en disco).

![Módulo Media - Fotos, Video, Audio y Fondos Integrados protegidos](./images/08-media-fotos-videos.png)

- **Carpetas estilo Explorador de Windows con minicapturas `2×2`, carpeta `Fondos del Sistema` y filtrado inteligente (`+ Carpeta`):** tus carpetas aparecen directamente **dentro de la cuadrícula de Media** junto con los archivos sueltos (sin saturar la barra superior), mostrando minicapturas de su contenido al estilo de Windows. Los fondos predeterminados viven en la carpeta protegida **`Fondos del Sistema`** (no se puede renombrar ni borrar). Al filtrar por **`Fotos`**, **`Videos`** o **`Audio`**, verás los archivos sueltos de ese tipo **junto con las carpetas que contengan ese tipo de archivo**. Haz **clic derecho en el espacio vacío** para *Crear nueva carpeta* (fecha actual `AAAA-MM-DD`, sin nombres repetidos), *Importar Media* u *Ordenar*; haz **clic derecho sobre una carpeta** para abrirla, importar adentro, renombrarla o eliminarla con confirmación previa; y **arrastra y suelta** archivos sobre una carpeta (o sobre `← Media` para devolverlos a la raíz).
- **Pop-up de advertencia irreversible al eliminar cualquier elemento:** al eliminar canciones, presentaciones, diapositivas, capas, biblias, archivos, carpetas, temas, salidas, destinos RTMP o elementos de la Papelera, WORSYRA Studio muestra siempre una ventana de advertencia clara indicando que la acción es **irreversible** antes de confirmar.
- **Botón unificado `+ Media` con optimizador integrado (sin apps de terceros):** un solo botón importa fotos (`PNG, JPG, WebP, GIF, BMP, TIFF, AVIF`), videos (`MP4, MKV, MOV, AVI, WMV, WebM, FLV, M4V`) y audio (`MP3, WAV, FLAC, M4A, AAC, OGG, WMA, OPUS`). Los formatos pesados o no universales se convierten automáticamente al subirlos a `.webp`, `.mp4 (H.264/AAC +faststart)` o `.m4a (AAC 192 kbps)` para reproducción ligera en Windows, macOS, Web, iOS y Android sin saturar la RAM.
- **8 Fondos Integrados protegidos contra borrado (`Fondos del Sistema`):** incluye **4 fondos artísticos estáticos** (2 para Música y 2 para Escrituras) y **4 fondos animados en bucle infinito** (*Aurora*, *Pergamino*, *Santuario* y *Serenidad*, apenas `4.6 MB` en total en MP4 H.264 Main `720p@30fps` con miniaturas `.webp` para `0%` CPU en reposo), listos para usar en **Presentaciones**, **Salidas** o como **`Fondo en Bucle`** detrás de las letras.
- Desde el inspector derecho puedes enviar cualquier foto, video o audio directo **`EN VIVO`**, agregarlo al servicio, asignarlo como **`Logo / Fondo de Espera`** o activar un video como **`Fondo en Bucle`** detrás de las letras.

---

## 8. Estudio de `Transmisión` (4K, Multiplataforma, Multi-Idioma y Filtros Nativos)

![Estudio de Transmisión multiplataforma con calidad 4K, cámaras, micrófonos y destinos RTMP](./images/09-transmision-estudio.png)

1. **Cámaras y Filtros de Video / Quitar Fondo (izquierda arriba):**
   - Pulsa **`Detectar`** si conectas una nueva cámara o consola de audio. Cada cámara se registra de forma limpia como **`Cam 1`**, **`Cam 2`**… con estado **`LIVE`** / **`Lista`** (el nombre completo del dispositivo se muestra al pasar el mouse).
   - Selecciona la calidad deseada en la cabecera: **`Cámara: Máx. 4K`**, **`1080p HD`** o **`720p Eco`**, y alterna **`30 FPS`** / **`Eco 24 FPS`** si usas una PC de bajos recursos.
   - Haz **clic derecho sobre cualquier cámara** (o pulsa el botón `⋮`, tanto en *Transmisión* como en *Producción → Salidas*) para activar la cámara, activar **Modo Espejo**, renombrarla, eliminarla o abrir **`Configuración…`** (video y fondo en tiempo real, 0% consumo si no se activan filtros):
     - **3 motores configurables:** **IA Local (sin pantalla verde, 100% offline)**, **Chroma Key (pantalla verde/azul)** y **Fondo Estático (ultra ligero)** con captura de fondo vacío.
     - **5 fondos virtuales detrás de la persona:** **Video Animado en loop infinito** (*Aurora*, *Pergamino*, *Santuario*, *Serenidad* o cualquier video de Media), **Foto Estática**, **Desenfoque (Blur)**, **Color / Verde Chroma (`#00b140`)** o **Transparente** (la persona recortada flota directamente sobre la diapositiva), con vista previa `16:9` en tiempo real y botón **`Ver original`** para comparar.
2. **Micrófonos y Configuración de Audio (izquierda abajo):**
   - Cada micrófono aparece como **`Mic 1`**, **`Mic 2`**… con control de ganancia, botón de silencio, indicador de filtros (`2F`) y medidor visual `VU`.
   - Haz **clic derecho sobre cualquier micrófono** (o pulsa `⋮`) para renombrar, restablecer ganancia o abrir **`Configuración…`**, donde encontrarás los **Filtros de audio** nativos de WORSYRA Studio: **Supresión de Ruido**, **Puerta de Ruido**, **Compresor**, **Ecualizador 3 Bandas**, **Limitador** y **Ganancia Extra**.
3. **Formatos Simultáneos (centro):**
   - Previsualiza al mismo tiempo **`16:9 Horizontal`** (YouTube, Facebook, Twitch), **`9:16 Vertical`** (TikTok, Instagram, Shorts) y **`1:1 Cuadrado`**, ajustando la posición de la capa de letras con 1 clic o clic derecho.
4. **Transmisión Multi-Idioma Simultánea (`ES + EN` y más idiomas) y Conectar Redes (derecha):**
   - En la tarjeta **`Transmisión Multi-Idioma`** (apagada por defecto para ahorrar recursos), pulsa **`Activar`** cuando necesites transmitir el mismo servicio simultáneamente en **Español + Inglés** (o agregar otros idiomas como *Portugués*, *Francés*, etc.):
     - **Canciones y presentaciones** conservan siempre la diapositiva/letra exacta elegida por el operador.
     - **Textos bíblicos** se traducen y proyectan automáticamente en la Biblia configurada para cada idioma (por ejemplo, `Juan 3:16` RVR1960 en la transmisión `ES` y `John 3:16` KJV en la transmisión `EN` al mismo tiempo).
     - **2 Canales de Audio con Auto-Ducking:** cada transmisión traducida combina el **Audio Original** + el **Micrófono del Traductor** (con sus propios filtros de audio opcionales). Cuando el traductor habla, el audio original baja suavemente al porcentaje elegido (por defecto `30%`) para que ambos se escuchen claros y vuelve al `100%` al hacer pausa.
     - **Ventana Monitor Extra (`Monitor EN`):** se abre automáticamente al iniciar la transmisión (o manualmente con 1 clic) para que el operador verifique en vivo que los versículos traducidos salen correctamente.
   - Agrega varias plataformas a la vez con su URL RTMP, idioma de transmisión (`ES`, `EN`, etc.) y clave (**todas las claves se guardan cifradas** en el equipo).
   - Pulsa **`Transmitir`** para enviar en simultáneo a todas las redes activas, o **`Grabar .webm`** para guardar una grabación local.
   - **Sin cortes:** Puedes regresar a la pestaña **Producción** o **Media** mientras transmites o grabas; las cámaras, el audio y la transmisión nunca se interrumpen.

---

## 9. Salidas Independientes, Pantalla de Escenario y Respaldos

![Módulo Salidas y Multiviewer con pantallas detectadas, Templo, Escenario y Broadcast Overlay](./images/10-salidas-multiviewer.png)

Desde la pestaña **`Salidas`** supervisas todas tus pantallas en un solo lugar:

- **Pantallas Detectadas:** Lista todos los monitores y proyectores conectados con su resolución y posición.
- **3 Salidas Especializadas:**
  1. **Salida Templo (`Abrir Templo`):** Proyección limpia para la congregación, con soporte para **Cintillo de Alertas para Congregación** (ej. avisos de estacionamiento o guardería sin cortar la letra) y **cuenta regresiva opcional** antes del inicio del culto.
  2. **Pantalla de Escenario / Stage Display (`Abrir Escenario`):** Diseñada para el monitor de piso de los cantantes y músicos — muestra reloj, **temporizador/cuenta regresiva en vivo** (con aviso ámbar ≤ 60 s y rojo ≤ 15 s), diapositiva actual (con opción de ver **acordes**), texto de la **siguiente diapositiva** y una caja de **alerta privada** (ej. *"5 min restantes"*).
  3. **Broadcast Overlay (`Abrir Overlay OBS`):** Ventana dedicada `1920×1080` con opción de **Chroma Key verde** para integrarse con OBS u otro mezclador externo si lo prefieres.
- **Control Remoto Colaborativo en Red Local (Servidor Privado LAN — 100% sin internet):**
  WORSYRA Studio incluye un **micro-servidor privado integrado** que corre directamente dentro de tu computadora de cabina (no requiere internet, hosting ni cuenta en la nube):
  1. Asegúrate de que tu computadora y los teléfonos/tablets estén conectados a la **misma red Wi-Fi local** de la iglesia o auditorio.
  2. En WORSYRA Studio ve a **`Salidas → Control Remoto Colaborativo (LAN)`** y pulsa **`Iniciar servidor`**.
  3. Verás en pantalla la dirección local (por ejemplo `http://192.168.1.50:4321`) y un **PIN de seguridad de 6 dígitos** (puedes regenerarlo cuando quieras).
  4. Desde cualquier **iPhone (Safari)** o **Android (Chrome)** en esa misma red Wi-Fi, abre esa dirección, escribe el **PIN de 6 dígitos** y elige tu rol:
     - **Operador Remoto:** avanzar/retroceder diapositivas, enviar En Vivo, activar `Blackout`, `Limpiar texto` o `Logo`.
     - **Escenario (solo lectura):** ver la letra actual, siguiente diapositiva, reloj y temporizador en vivo desde el púlpito o tarima.
     - **Alertas:** enviar avisos privados al escenario o cintillos a la congregación.
  > **Nota:** Esta función es distinta de la futura edición web en la nube (`appworsyra.dkript.com`); el Control Remoto LAN funciona **hoy mismo** de forma 100% privada y local mientras tu PC/Mac de cabina esté ejecutando WORSYRA Studio.
- **Audio Auxiliar de Cabina (`setSinkId`):** Elige auriculares o un monitor auxiliar para la preescucha local de videos/audios sin que suenen en los parlantes del auditorio.
- **Exportar e Importar Proyecto:** Abajo a la izquierda puedes respaldar todo tu servicio y biblioteca en un archivo `.worsyra.json` (`Exportar .worsyra.json`) o abrir un respaldo en otra computadora (`Importar proyecto`).

---

## 10. Atajos de Teclado y Preguntas Frecuentes

### Atajos de teclado en Producción

| Tecla | Acción |
| --- | --- |
| `F5` | Enviar la diapositiva de **Vista Previa** a **EN VIVO** |
| `→` / `↓` / `Espacio` | Avanzar a la **siguiente diapositiva** en vivo |
| `←` / `↑` | Retroceder a la **diapositiva anterior** en vivo |
| `Inicio` / `Fin` | Ir a la primera o última diapositiva del recurso en vivo |
| `RePág` / `AvPág` | Cambiar al elemento anterior o siguiente del Orden del Servicio |
| `B` | Activar / desactivar **Blackout** (pantalla 100% negra sobre todo contenido) |
| `C` | Activar / desactivar **Limpiar texto** (solo fondo) |
| `L` | Activar / desactivar **Pantalla de espera** *(clic derecho en el botón para elegir logo de tu iglesia o subir desde PC)* |
| `Esc` | Salir de **Miniatura 100%** (o cerrar una pantalla externa activa) |
| `?` | Abrir la ventana de ayuda rápida de atajos |

### Preguntas frecuentes

- **¿Por qué no puedo cambiar prioridades ni abrir la configuración con clic derecho en `Salidas y Cámaras Activas`?**  
  Revisa el candado pequeño **`🔒`** en la esquina derecha de esa sección. Cuando está bloqueado protege la transmisión contra clics accidentales; haz clic en **`🔒 Bloq.`** para desbloquearlo.
- **¿Lo que pongo en Transmisión (cámaras, tercio inferior) se ve en el proyector de la iglesia?**  
  No. Las pantallas físicas del servicio están completamente aisladas y solo proyectan los cantos, biblias, fotos o presentaciones asignadas al servicio.
- **¿Puedo mostrar la misma presentación en dos proyectores o TVs distintos?**  
  Sí. En **`Salidas y Cámaras Activas`** pulsa **`+ Asignar pantalla`**, selecciona el segundo monitor físico y elige la misma presentación (o *Servicio En Vivo*).
- **¿Se corta la transmisión o la cámara si cambio a buscar una canción en `Media`?**  
  No. El motor de cámaras, mezcla de micrófonos, grabación y transmisión RTMP corre de forma persistente mientras navegas por cualquier pestaña.
- **¿Qué significa la insignia `3V` o `4 ver.` junto a una canción?**  
  Indica que WORSYRA Studio agrupó automáticamente varias interpretaciones o versiones de la **misma melodía (`≥ 60%` de coincidencia)** por artista dentro de una sola canción limpia. Al seleccionarla, podrás elegir la versión exacta del artista desde **`Versión / Artista`** (tanto en la previsualización de Producción como en *Media → Canciones*).
- **¿Qué pasa si escribo mal el nombre de una alabanza o de un libro bíblico durante el culto?**  
  No hay problema: el buscador reconoce coincidencias parciales (`blime`, `calvar`) y errores tipográficos o de acentos (`sublyme grasia`, `cuan grnade`, `Juna 3 16`, `Fil 4 13`) para que siempre encuentres el recurso en segundos.
- **Cómo agregar otro idioma a WORSYRA Studio (Paso a Paso):**  
  De fábrica, la aplicación incluye **Español** e **Inglés** (se elige automáticamente según el idioma de tu Windows/Mac; si tu equipo usa otro idioma aún no instalado, inicia en Inglés). Para añadir **Portugués (`pt`)**, **Francés (`fr`)**, **Alemán (`de`)**, **Italiano (`it`)** o **Coreano (`ko`)** sin engordar el instalador base:
  1. **Instalación en 1 clic (con internet):** abre **Configuración (`⚙`)** → sección **`Idioma de la Interfaz`** → en **`Idiomas oficiales descargables`** haz clic en **`Instalar`** junto al idioma deseado. La app descarga el archivo `.worsyra-lang.json` (~5 KB) desde GitHub Releases, lo guarda en tu carpeta local y cambia toda la interfaz al instante. A partir de ese momento funciona **100% offline**.
  2. **Instalación 100% Offline (sin internet en la PC de la iglesia):** descarga el archivo `.worsyra-lang.json` (por ejemplo `pt.worsyra-lang.json`) desde el [Release oficial en GitHub](https://github.com/dkript-web/worsyra-studio/releases/latest) en cualquier teléfono o PC, cópialo a una USB, abre **Configuración (`⚙`) → `Idioma de la Interfaz`**, pulsa **`+ Importar archivo`** y selecciónalo.
  3. **Desinstalar un idioma extra:** pulsa el ícono de papelera junto al idioma instalado en Configuración.
- **Tamaño global de texto en proyección externa (`70%` – `150%`):** En **Configuración (`⚙`) → `Espacio y Rendimiento` → `Tamaño de texto en proyección externa`** puedes ajustar la escala de letra (`85%`, `100%`, `120%`, `140%` o deslizador fino) para adaptarla al tamaño físico de la pantalla o proyector de tu iglesia sin editar canción por canción.
- **Actualizaciones integradas (`v1.1.1+`) e Instalador FFmpeg en 1 clic:** Arriba de **Configuración (`⚙`)** verás el botón **`Buscar actualizaciones`** / **`Actualizar ahora`** (verificado criptográficamente con **SHA-512**, 100% silencioso sin internet). Si actualizas desde una versión anterior (`v1.0.0`) descargando el nuevo instalador de Windows, este detecta y actualiza automáticamente tu instalación previa **sin desinstalar manualmente, sin duplicar el programa y conservando intactas tus Biblias, Cantos y Servicios**. Si tu PC aún no tiene **FFmpeg** para RTMP, pulsa **`Instalar FFmpeg (1 clic)`** en *Transmisión* o *Configuración* sin permisos de administrador ni reinicio.
- **¿Qué pasa si se cierra el programa o se va la luz?**  
  Cada cambio se guarda automáticamente en la base local SQLite. Al volver a abrir WORSYRA Studio recuperas tu servicio, pantallas, bloqueos y posición exacta al instante.

---

## 11. Planes y Funciones: Edición Gratuita vs. Edición Pro (De Pago)

> **Aviso de Lanzamiento `v1.0.0` (Tiempo Limitado):** Durante el periodo promocional de lanzamiento de la versión **`v1.0.0`**, **todas las funciones de la tabla inferior (Gratuita + Pro) se encuentran 100% desbloqueadas sin costo**. En versiones posteriores se activará la validación oficial de licencias emitidas exclusivamente por **Dkript Inc.** para delimitar el plan **Gratuito** y los planes **Pro / Institucional**.

| Función / Módulo | Edición Gratuita (`Free`) | Edición Pro / De Pago (`Pro`) |
| :--- | :---: | :---: |
| **Cabina de Producción en Vivo** (`Servicio`, `Previa`, `Al Aire`, `Blackout [B]`, `Limpiar [C]`, `Logo [L]` configurable) | ✅ Incluido | ✅ Incluido |
| **Catálogo de Canciones Offline (SQLite FTS5)** — búsqueda rápida, acordes ocultos para congregación, `ES ⇄ EN`, importación multi-formato | ✅ Incluido | ✅ Incluido |
| **Biblias Locales e Importación** (`XML`, `.xmm`, `Zefania`, `OSIS`, `USFX`, `JSON`, `CSV`), citas con rangos y selección múltiple | ✅ Incluido | ✅ Incluido |
| **Presentaciones Base y Temas Visuales Base** + Diapositiva Rápida | ✅ Incluido | ✅ Incluido |
| **Biblioteca `Media` con Carpetas estilo Windows (`2×2`)**, Fondos del Sistema y Papelera temporal de sesión | ✅ Incluido | ✅ Incluido |
| **Salida Principal Limpia para Congregación (Templo)** en 1 proyector/pantalla externa | ✅ Incluido | ✅ Incluido |
| **Tema Claro / Oscuro, Idioma `ES ↔ EN` automático** y respaldo local `.worsyra.json` | ✅ Incluido | ✅ Incluido |
| **Editor Avanzado estilo Word / PowerPoint** (8 estilos, 7 tipografías, listas multinivel, 1–3 columnas, 8 manejadores de imagen y capas libres) | — | ⭐ Pro *(Gratis en v1.0.0)* |
| **Fondos Animados en bucle y Fondos personalizados por ítem** en el Orden del Servicio | — | ⭐ Pro *(Gratis en v1.0.0)* |
| **Salidas Independientes y Multipantalla Aislada** (varios proyectores/pantallas virtuales con contenido independiente y prioridad `1ª`/`2ª`) | — | ⭐ Pro *(Gratis en v1.0.0)* |
| **Pantalla de Escenario (`Stage Display`)** con acordes para músicos, siguiente diapositiva, alertas privadas, temporizador y Audio Auxiliar | — | ⭐ Pro *(Gratis en v1.0.0)* |
| **Estudio de Transmisión 4K UHD y Formatos Simultáneos** (`16:9`, `9:16`, `1:1`) + Grabación Local | — | ⭐ Pro *(Gratis en v1.0.0)* |
| **Transmisión RTMP Multiplataforma y Multi-Idioma (`ES + EN`)** con traducción bíblica offline, ventana monitor y **Auto-Ducking** | — | ⭐ Pro *(Gratis en v1.0.0)* |
| **Filtros Nativos de Micrófono** (Ruido, Gate, Compresor, EQ 3 Bandas, Limitador) y **Recorte de Fondo IA Offline** en cámara | — | ⭐ Pro *(Gratis en v1.0.0)* |
| **Control Remoto Colaborativo en Red Local (Servidor Privado Wi-Fi LAN)** con PIN de 6 dígitos y 3 roles | — | ⭐ Pro *(Gratis en v1.0.0)* |
| **Sincronización con Servidor Central MySQL** para catálogos compartidos en varias sedes | — | ⭐ Pro *(Gratis en v1.0.0)* |

> **Licenciamiento y Contacto Oficial:** Para información sobre futuras licencias institucionales o soporte comercial, escribe a **`contacto@dkript.com`** o visita **https://dkript.com**.

---

<p align="center">
  <img src="../assets/branding/dkript/logo-dkript.png" alt="Dkript Inc." width="150" /><br />
  <strong>WORSYRA Studio v1.2.1</strong> · Sitio Oficial (próximamente): <code>worsyra.dkript.com</code> · Web App (próximamente): <code>appworsyra.dkript.com</code><br />
  Desarrollado por <strong>Dkript Inc.</strong> (Joel Jonathan Perez Delgado) · <a href="https://dkript.com">dkript.com</a> · © 2026 Todos los derechos reservados.
</p>
