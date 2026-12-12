# ICONS Engine

Herramienta web para crear, editar y jugar personajes de **ICONS** (*Assembled Edition*), usando los poderes del suplemento **Great Power**. Es una sola página HTML: no necesita servidor, ni instalar nada, ni conexión a internet.

Con ella podés:

- generar un héroe al azar con un clic, o crearlo paso a paso con dados físicos;
- editar la ficha completa y guardarla como `.json`;
- jugar en una mesa con varias fichas a la vez: tiradas, Determination, daño, condiciones con duración, iniciativa y ataques automáticos.

---

## Instalación

1. **Cloná el repositorio** (o bajalo como ZIP desde GitHub: *Code → Download ZIP*):

   ```bash
   git clone https://github.com/satepin/CLU-ICONS-Engine.git
   cd CLU-ICONS-Engine
   ```

2. **Abrí `index.html` en Chrome o Edge.** Doble clic alcanza. Si armaste la versión local con las descripciones, abrí `index.local.html`.

   > Para guardar las fichas en una carpeta se usa una función que hoy sólo tienen los navegadores basados en Chromium (Chrome, Edge, Brave, Opera). En Firefox o Safari la app funciona, pero las fichas quedan sólo en el navegador. En ese caso, usá **JSON** para exportarlas e importarlas.

3. **Elegí la carpeta de fichas.** En el panel *Héroes guardados*, tocá **📁 Elegir carpeta de fichas** y seleccioná la carpeta `heroes` del repositorio. El navegador pide permiso una vez; la app recuerda la carpeta para la próxima.

### Las carpetas de fichas

```
heroes/
├── global/   ← fichas compartidas: se suben al repositorio
└── local/    ← fichas privadas: git las ignora (sólo quedan en tu máquina)
```

- Las fichas **nuevas** se guardan en `heroes/local/`, así nada se sube por accidente.
- Para compartir una ficha, **arrastrala** en la lista de *Héroes guardados* hasta la carpeta `global`, o a una subcarpeta suya, por ejemplo `global/Jugadores`.
- Podés crear subcarpetas desde la app. Se muestran como grupos que se pueden colapsar.

---

## Uso rápido

### Crear un personaje

| Botón | Qué hace |
|---|---|
| **🎲 Generar héroe** | Tira todo al azar según las reglas del panel *Reglas*. |
| **🧭 Paso a paso** | Asistente a pantalla completa. Te muestra cada dado, qué significa cada resultado, y te deja elegir o tirar. Admite dados físicos y ↶ deshacer (Ctrl+Z). |

En el panel **Reglas** se configuran estas opciones:

- **Reglas balanceadas (FASERIP):**
  - abilities en pares verde y rojo, con 8 d6 o 8 d100 con tabla;
  - 8 puntos para poderes;
  - los poderes empiezan en 3;
  - una tienda donde se tira en la tabla d100, se suben poderes, se suman extras o limits, y se puede sacrificar un poder.
- **Límite de creación:** máximo para abilities, poderes y specialties. Por defecto, 7 / 7 / +3.
- **⏸ Decidir al final:** en el paso a paso, las decisiones que tocan estadísticas (qué par descartar, bonos de origen…) se pueden dejar para el final.

Todo se puede editar después en la ficha: abilities, poderes con sus extras y limits, specialties, qualities, equipo, vehículos y notas.

### Logros y mejoras

En la sección **🏆 Logros** de la ficha se registran los logros que va ganando el héroe: menores, moderados y mayores, con el evento que los otorgó y la fecha. Tiene tres pestañas:
- **Logros:** todos los logros y su estado (disponible, gastado o convertido).
- **Por evento:** cuántos logros de cada tipo dio cada evento.
- **Mejoras aplicadas:** el historial de mejoras, las proezas dominadas y los aportes al escenario.

**🛒 Gastar logros** abre una tienda paso a paso, como la de creación, con las mejoras de la Edición Recopilada:
- se elige qué logro gastar y qué mejora aplicar;
- convierte 4 menores en 1 moderado y 2 moderados en 1 mayor;
- ajusta la Determination (puede bajar hasta 0);
- se puede deshacer (Ctrl+Z) o cancelar sin tocar la ficha.

### Guardar y compartir

- **💾 Guardar** escribe `nombre-del-heroe.json` en la carpeta elegida. Si renombrás al personaje, el archivo se renombra solo.
- **📋 Ficha en texto** copia la ficha en texto plano. **⇄ JSON** exporta o importa una ficha suelta.
- Para compartir con el grupo: mové la ficha a `heroes/global/` y subila con git (ver más abajo).

### Fichas vinculadas

Los poderes **Alter Ego**, **Servant**, **Gestalt** y los **vehículos** crean fichas propias, vinculadas entre sí con botones de acceso directo:

- en la mesa, un botón cambia entre las formas de un Alter Ego;
- otro junta los componentes en la forma Gestalt o los separa;
- los grupos de servants genéricos se manejan desde una sola ficha.
- en un servant, los extras de un mismo poder cuestan 1, 2, 3… puntos del pool (regla de la mesa, como la tienda de las reglas balanceadas).

### Jugar

**🎭 Modo jugar** abre la ficha en formato compacto:

- tocá una ability o un poder y luego **Tirar**;
- elegí el modo de la tirada: contra oposición, contra dificultad fija, o **sólo dado + modificador**;
- Determination Points normales y temporales, esfuerzo determinado, qualities;
- Stamina, daño con Resistance, condiciones con duración en páginas;
- **Wizardry, Magic, Gadgets, Nemesis y las Mimicry** pueden volverse otro poder un rato, al nivel del poder o a uno menor (Nemesis además anota contra qué oponente). Sin *Instant* ni *Mastery*, el cambio tarda una página. En el modo edición se guardan **copias**: qué poder, con qué extras y limits, y si queda copiada **a largo plazo**, en cuyo caso arranca activa. Regla de la mesa: una copia no cambia el costo de Determination, así que **cada extra se compensa con un limit**; una copia descompensada no se puede usar. Una copia de Servant, Alter Ego o Gestalt puede crear su ficha vinculada, y el vínculo queda aunque se deje de copiar.
- Un **ítem misceláneo** puede **conferir un poder** mientras está equipado. Se equipa o se quita desde el modo jugar o desde la mesa.

Arriba se elige el **dado de juego** (d8 por defecto, o d6) y si usás **dados físicos**: en ese caso la app te pide cada resultado.

### La mesa

La pestaña **🗂 Mesa** muestra todas las fichas abiertas como tarjetas. Se pueden ampliar, minimizar y reordenar arrastrándolas.

- **Tirada grupal:** la misma tirada para las fichas seleccionadas (o todas). Incluye abilities, poderes, rasgos de vehículos e iniciativa.
- **Acciones:** daño, curación, PD, condiciones y **Siguiente página ▶**, que descuenta las duraciones en toda la mesa.
- **⏱ Iniciativa:**
  - Tira Coordination o Super-Speed, el más alto; los vehículos tiran Speed.
  - Si hay fichas seleccionadas, sólo entran ellas. Para sumar a alguien después, usá ➕, el desplegable, o arrastrá su tarjeta a la lista.
  - La lista se reordena arrastrando. La tarjeta de quien le toca se resalta. Al terminar la ronda, la página avanza sola.
- **🔊 Soundboard:** reproduce audios (mp3, ogg, wav, m4a, flac…) de una carpeta de tu compu.
  - Las subcarpetas (por ejemplo `música/`, `efectos/`) se ven como grupos.
  - Cada sonido suena **1×**, como efecto (se puede superponer), o en **🔁 bucle**, para música y ambiente (tocalo de nuevo para pararlo).
  - **Barras de favoritos:** armá varias (por ejemplo Circo, Teatro, Combate) con **+ barra** y cambiá entre ellas con un clic o con **Shift+1–9**. El ★ suma o quita un sonido de la barra activa, y los primeros 9 de esa barra se disparan con las teclas **1–9**. Arrastrá para ordenarlos y hacé doble clic en una barra para renombrarla.
  - Tiene volumen general, buscador y **⏹ Parar todo**, que corta con un fundido.
  - **✂ Recortar:** abrí una canción (botón ✂ de un sonido o **✂ Recortar…**), escuchala y apretá **A** al empezar la frase y **B** al terminar. Afiná arrastrando sobre la onda y guardá: el recorte se graba como `.wav` en una subcarpeta de tus sonidos (por defecto `recortes/`). Si abriste un sonido de la carpeta con su ✂, **✏ Reemplazar original** lo cambia por el recorte (pide confirmación; el original se borra y queda como `.wav`, conservando su barra y su bucle).
  - La app recuerda la carpeta; el navegador vuelve a pedir permiso en cada sesión. En navegadores sin acceso a carpetas, como el celular, se eligen los audios a mano y quedan cargados hasta cerrar la página.
- **⚔ Ataque automático:**
  - Elegí al atacante con el ⚔ de su tarjeta y seleccioná los blancos.
  - La app tira la reacción de cada blanco (esquivar, bloquear…) y aplica la tabla de resultados: daño, derribo, aturdimiento, condiciones y anulación de poderes.
  - Admite esfuerzos combinados y tiene ↶ deshacer.

---

## Ahorrar espacio

- **📚 Lista** (arriba a la izquierda) muestra u oculta la lista de héroes. En pantallas medianas arranca oculta.
- Cada panel se pliega con su **▾**. La app recuerda qué dejaste plegado.

## En el celular

En pantallas chicas la app cambia sola a la **vista móvil**. También se puede forzar con el botón **📱 Vista móvil** de arriba, que alterna con la de escritorio. La vista móvil tiene una barra abajo con cinco pestañas: 🎲 Crear · 📝 Ficha · 🎭 Jugar · 🗂 Mesa · 📚 Héroes.

- En la **Mesa**, las fichas van en **un solo carril horizontal**: se deslizan de costado, y los botones con sus nombres saltan a cada una. Las herramientas (tirada grupal, acciones, iniciativa y ataque) quedan plegadas en **🧰 Herramientas de mesa**. Cuando hay iniciativa, el desplegable muestra a quién le toca.
- **☰** muestra u oculta los botones de arriba.
- Los navegadores del celular no dejan elegir una carpeta. Las fichas se guardan en el navegador, **con la misma estructura de carpetas** (`global/…` y `local/`). **⬇ Traer globales** baja las del repositorio cada una a su carpeta. Para moverlas, usá el botón **📂** de cada ficha o arrastralas; se pueden crear carpetas con **+ carpeta**. **⬆ Subir globales** sube todo lo que esté dentro de `global/`.

## Sincronizar fichas con GitHub (botones ⬇ Traer / ⬆ Subir)

En **Héroes guardados** hay una caja de sincronización. Funciona de dos maneras, según cómo abras la app.

### En la compu: `serve.py` (git de verdad)

```bash
cd CLU-ICONS-Engine
python3 serve.py
```

Se abre el navegador en `http://localhost:8765`. Elegí la carpeta `heroes` como siempre, y en la caja **⇅ Git** vas a ver:
- cuántas fichas globales cambiaste y si hay novedades en GitHub;
- **⬇ Traer (pull):** corre `git pull --rebase --autostash` y vuelve a armar la app;
- **⬆ Subir globales:** corre `git add heroes/global`, hace el commit con tu mensaje, `git pull --rebase` y `git push`.

Usa tu propio git, con tu usuario y tus credenciales, así que no hace falta ningún token. El servidor sólo escucha en tu máquina.

### En el celular o abriendo el archivo directo: token de GitHub

Sin `serve.py`, la caja dice **☁ GitHub**:
- **⬇ Traer globales** funciona sin token, porque el repositorio es público.
- Para **⬆ Subir** hace falta un token *fine-grained*: GitHub → Settings → Developer settings → Personal access tokens → *Generate new token*. Elegí sólo este repositorio y el permiso **Contents: Read and write**. Pegalo en ⚙. Queda guardado sólo en ese navegador.
- Desde el celular elegís qué fichas subir. Las nuevas van a la carpeta configurada, por defecto `Jugadores`.

> Si en la compu usás git, preferí `serve.py`. Si subís desde el celular, hacé **⬇ Traer** (o `git pull`) en la compu antes de seguir editando.

### A mano

```bash
git pull
git add heroes/global
git commit -m "Fichas: agrego a Imparable"
git push
```

Lo que está en `heroes/local/` nunca se sube.

## Instalarla como app (celular o escritorio)

La app es instalable como PWA: tiene ícono propio, se abre sin barra del navegador y funciona sin conexión. Hace falta abrirla desde una dirección web, como GitHub Pages (`https://satepin.github.io/CLU-ICONS-Engine/`) o `serve.py`. Después:
- **Android (Chrome):** menú ⋮ → *Instalar app* o *Agregar a la pantalla principal*.
- **iPhone (Safari):** Compartir → *Agregar a inicio*.
- **Escritorio (Chrome o Edge):** el ícono de instalar en la barra de direcciones.

Para tener un **.apk**, se puede generar uno desde la dirección de GitHub Pages con [PWABuilder](https://www.pwabuilder.com/): pegás la URL, elegís *Android* y te da el `.apk` firmado para instalar.

## Para desarrollar

El código fuente está en `src/`:

- `src/template.html` — la app: HTML, CSS y JavaScript en un solo archivo, con el marcador `/*DATA*/`.
- `src/powers_data.js` — la lista de poderes de Great Power: nombres, tipos, páginas y nombres de extras y limits. **No incluye el texto del libro**: la app muestra “ver Great Power, p. X”.
- `build.py` — arma `index.html` reemplazando el marcador por los datos.

### Versión local con las descripciones completas

Si tenés el libro, podés guardar una versión de los datos con las descripciones en `fuentes/powers_data_full.js`, con el mismo formato que `src/powers_data.js`. Al correr `build.py` se arma además **`index.local.html`**, con el texto completo en la referencia y en el paso a paso. Tanto `fuentes/` como `index.local.html` están en `.gitignore`: nunca se suben.

Después de editar algo en `src/`:

```bash
python3 build.py
```

y recargá `index.html` en el navegador.

---

## Aviso

ICONS es un juego de Ad Infinitum Adventures (Steve Kenson). Este proyecto es una herramienta de fans, sin fines de lucro, y no incluye los manuales: para jugar necesitás tus propios libros. La carpeta `fuentes/` y cualquier `.pdf` están excluidos del repositorio.
