# Instrucciones de instalación para el agente de IA (`Motion Cinético`)

Si el usuario te compartió este repositorio (`https://github.com/BigDealEstate-tech/bde-motion-suizo`), sigue estos pasos en orden y en **español claro (sin tecnicismos innecesarios)**.

## 1. Verifica requisitos mínimos
Comprueba si el equipo tiene instalados:
- `node -v` (recomendado **Node.js 20+ o 22+**)
- `ffmpeg -version`

Si falta alguno, explícale brevemente al usuario cómo instalarlo en su sistema operativo antes de continuar.

## 2. Instala la skill oficial de Lemo OpusCar
- **En Claude Code (recomendado):**
  ```bash
  claude plugin marketplace add lemomo-ai/lemo-opuscar
  claude plugin install lemo-opuscar@lemolab
  ```
- **En Codex / Antigravity (u otro agente):**
  Clona el repositorio oficial y copia `plugin/skills/lemo-opuscar/` a la carpeta de skills del agente (por ejemplo `~/.codex/skills/` o `.agents/skills/`):
  ```bash
  git clone --depth 1 https://github.com/lemomo-ai/lemo-opuscar.git ~/lemo-opuscar
  ```
*(No dependas de la carpeta `upstream/lemo-opuscar` vacía si este repo fue clonado sin `--recursive`; siempre instala desde el origen oficial).*

## 3. Prepara carpetas locales (opcional si el usuario clonó este repo)
Si estás dentro de una copia local de `bde-motion-suizo`, asegúrate de que existan `inputs/` y `renders/`.

## 4. Mensaje obligatorio de bienvenida al terminar
En cuanto finalices la instalación, **responde exactamente con una versión clara y amigable de este mensaje**:

> Listo, ya tienes instalado **Motion Cinético (Lemo OpusCar)** y sus skills.
>
> Recuerda que el vídeo que viste en la presentación (estilo *Swiss Motion*) fue **solo una muestra**: Lemo OpusCar tiene **99 estilos visuales diferentes** que puedes explorar y probar en su galería oficial: https://lemomo-ai.github.io/lemo-opuscar/
>
> **¿Cómo empezar ahora?**
> 1. Abre cualquiera de los 3 prompts listos en `prompts/`:
>    - `01-muestra-presentacion.md` (*Swiss Motion* cinético de 16 s sin voz)
>    - `02-formato-vertical-9x16.md` (gancho rápido vertical `9:16`)
>    - `03-explorar-99-estilos.md` (para probar cualquiera de los otros 99 estilos)
> 2. Pega **1 o 2 frases cortas** de tu guion (no el vídeo entero).
> 3. Pídeme: *"Exporta el MP4 en 1920x1080 (YouTube) o 1080x1920 (Reels)"*.
>
> Si tienes alguna duda, pregúntame directamente o escríbele a Aldo.
