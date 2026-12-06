# 🎮 Yohovani Vargas — Portafolio Web Interactivo (Retro Arcade Edition v4.0)

![Version](https://img.shields.io/badge/version-4.0.0-amber?style=for-the-badge)
![HTML5](https://img.shields.io/badge/HTML5-Canvas_2D-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-CDN-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![WebAudio](https://img.shields.io/badge/Web_Audio_API-Chiptune_NES-8B5CF6?style=for-the-badge)
![Bilingual](https://img.shields.io/badge/Idioma-ES_%7C_EN-10B981?style=for-the-badge)

Portafolio web interactivo con estética retro estilo **Super Mario Bros (NES)** diseñado para **Yohovani Vargas** (*Backend Software Engineer & Production Support Analyst*). Combina una experiencia jugable de plataformas 2D (**Modo Historia**) donde cada etapa académica y profesional es un mundo con jefe final, junto con un currículum ejecutivo interactivo y exportable a PDF (**Modo Rápido**).

---

## 📋 Tabla de Contenidos

1. [Características Principales](#-características-principales)
2. [Stack Tecnológico y Dependencias](#-stack-tecnológico-y-dependencias)
3. [Arquitectura del Proyecto](#-arquitectura-del-proyecto)
4. [Modo Historia: Niveles, Jefes y Evolución](#-modo-historia-niveles-jefes-y-evolución)
5. [Motor Físico, Colisiones y Controles](#-motor-físico-colisiones-y-controles)
6. [Motor Musical Chiptune (Web Audio API)](#-motor-musical-chiptune-web-audio-api)
7. [Modo Rápido (CV Interactivo + PDF)](#-modo-rápido-cv-interactivo--pdf)
8. [Instalación y Despliegue](#-instalación-y-despliegue)
9. [Personalización](#-personalización)

---

## ✨ Características Principales

- **Doble Experiencia de Navegación:**
  - **1 PLAYER — Modo Historia:** Videojuego de plataformas 2D en HTML5 Canvas con 4 mundos jugables, bloques `[?]` con logros no bloqueantes, peligros ambientales, jefes estilo Bowser y desbloqueo progresivo de habilidades.
  - **2 PLAYER — Modo Rápido:** Currículum interactivo animado con filtros por categoría tecnológica, línea de tiempo profesional, copiado rápido de contacto y hoja de estilos optimizada para impresión/PDF.
- **Cambio Global de Idioma (`ES | EN`):** Traducción instantánea en tiempo real de toda la interfaz, diálogos flotantes de logros, nombres de jefes, habilidades desbloqueadas y contenido del CV sin reiniciar el progreso de la partida.
- **Arte Pixel-Art Procedural en Canvas:**
  - Retrato principal estilo anime-pixel inspirado en el entorno de operaciones de **Citi** (hoodie azul rey, gafete con lanyard, headset con micrófono y escudo digital cyan).
  - **Evolución de Seniority y Vestimenta por Nivel:** El sprite del jugador cambia automáticamente de atuendo en cada mundo (con vista previa interactiva en la pantalla de inicio).
- **Audio 100% Procedural (Sin archivos externos):** Sintetizador chiptune integrado mediante **Web Audio API** con 7 pistas de música de fondo dinámicas y 10 efectos de sonido retro.
- **Diseño Responsivo y Mando Táctil Ergonómico:** Controles adaptados a dispositivos móviles con **D-Pad deslizable** de pulgar izquierdo y botones arcade dedicados de pulgar derecho (`JUMP`, `ATK`, `DASH`).

---

## 🛠 Stack Tecnológico y Dependencias

El proyecto está construido bajo una **arquitectura Single-File (`index.html`)** sin necesidad de bundlers (`Webpack`, `Vite`) ni compilación previa, garantizando carga instantánea y portabilidad total:

| Tecnología / API | Uso en el Proyecto |
| :--- | :--- |
| **HTML5 Canvas 2D API** | Renderizado a 60 FPS del videojuego, cámaras parallax, partículas, sprites pixel-art y retratos procedurales con escalado `devicePixelRatio` (Retina/HiDPI). |
| **Vanilla JavaScript (ES6+)** | Bucle principal (`requestAnimationFrame`), motor de físicas AABB, máquina de estados de jefes, diccionario bilingüe `I18N` y gestión de eventos táctiles/teclado. |
| **Web Audio API** | Síntesis de audio en tiempo real (osciladores `square`, `triangle`, `sawtooth`, `sine`) para música de fondo estilo NES 2A03 y efectos de sonido (SFX). |
| **Tailwind CSS (CDN)** | Sistema de diseño responsivo, tarjetas, modales, barras de progreso y utilidades visuales. |
| **CSS3 Custom Animations & Media Queries** | Efecto de líneas CRT (`.crt-overlay`), botones arcade con relieve táctil (`.arcade-btn`), animaciones de diálogo flotante y reglas `@media print` para exportación limpia a PDF. |
| **Google Fonts** | Tipografías `Press Start 2P` (HUD y estética retro), `Inter` (lectura de CV y UI) y `JetBrains Mono` (métricas, código y etiquetas técnicas). |

---

## 🏗 Arquitectura del Proyecto

```text
portfolio-retro/
├── index.html          # Aplicación completa autocontenida (UI, CSS, Motor 2D, Audio y Datos)
└── README.md           # Documentación técnica del proyecto
```

### Módulos Internos dentro de `index.html`

1. **`I18N` (Internacionalización):** Diccionario centralizado (`es` / `en`) que sincroniza textos de cabecera, HUD, descripciones de atuendos, logros por nivel y experiencia del CV.
2. **`LEVELS_DATA` & `UNLOCKED_ABILITIES`:** Configuración declarativa de los 4 niveles (dimensiones del mundo, paleta de colores, abismos, pinchos, plataformas estáticas/móviles, bloques `[?]`, enemigos y parámetros de cada Jefe).
3. **`BGM_TRACKS` & Web Audio Synthesizer:** Secuenciador por pasos basado en BPM con canales independientes para melodía principal, línea de bajo y percusión retro.
4. **Procedural Pixel Renderer (`drawAnimeCitiPortrait`, `drawYohovaniCharacter`, `drawBoss`):** Funciones de dibujo vectorial/pixel en Canvas que generan los sprites animados y sus variantes de vestimenta sin depender de imágenes externas.
5. **2D Physics & Collision Engine (`updateGame`, `checkSolidObstacleCollision`):** Resolución física desacoplada por ejes (`X` e `Y`) con detección de colisiones para jugador, enemigos, proyectiles y plataformas móviles.

---

## 🕹 Modo Historia: Niveles, Jefes y Evolución

Cada nivel representa una etapa clave en la trayectoria de **Yohovani Vargas**, modificando la ambientación visual, la vestimenta del personaje, la música de fondo y el Jefe final:

| Mundo | Etapa / Rol | Período | Vestimenta del Sprite | Jefe Final (HP) | Habilidad Desbloqueada |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1-1** | **IPN** · Ing. en Sistemas Computacionales | Sep 2015 – Dic 2019 | Sudadera Guinda (`#6C1D45`) y Blanco oficial del IPN + mochila escolar | **Sinodal Rex** (`3 HP`) | **Doble Salto** *(Distributed Threads)* |
| **1-2** | **Digyto** · Full Stack Developer | Ago 2020 – Sep 2021 | Camisa de cuadros blanco y negro con capucha, playera negra y cadena plateada | **Monolith Bowser** (`4 HP`) | **Proyectil REST API** (`[X]` / `ATK`) |
| **1-3** | **TCS · CitiBanamex** · Release & Software Engineer | Sep 2021 – 2025 | Saco azul marino ejecutivo sobre camisa celeste + gafete de proyecto | **Rollback Dragon** (`5 HP`) | **CI/CD Pipeline Dash** (`[C]` / `DASH`) |
| **1-4** | **Citi México** · Production Support & Systems Analyst | 2025 – Presente | Hoodie azul rey Citi, lanyard con gafete, headset con micrófono y escudo digital cyan | **Sev-1 Titan** (`7 HP`) | **Gen-AI Overdrive** *(Disparo Triple + Dash Rápido + New Game+)* |

### Mecánicas Destacadas del Gameplay
- **Logros No Bloqueantes:** Al golpear un bloque `[?]` desde abajo, se despliega un banner flotante en la parte superior del canvas durante 4.2 segundos sin pausar la acción, otorgando **`+500 PTS`** y restaurando **`+25 HP`** de energía.
- **Resumen de Etapa:** Al derrotar al Jefe y tocar la bandera de meta, se muestra un modal con la habilidad desbloqueada y la lista completa de los logros recolectados en ese nivel (y el resumen global al finalizar el Mundo 1-4).
- **Acceso Directo al Jefe:** Incluye el botón `👹 Ir al Jefe` en el HUD para reclutadores o visitantes que deseen probar directamente el combate contra el Jefe del nivel actual.

---

## ⚙️ Motor Físico, Colisiones y Controles

### Sistema de Colisiones y Dificultad
- **Resolución Separada por Ejes (`X` luego `Y`):** Evita que las colisiones laterales contra tuberías, bloques `[?]` o plataformas provoquen teletransportaciones o caídas a través del suelo.
- **Colisión Estricta de Proyectiles (`checkSolidObstacleCollision`):** Tanto los disparos **API Bolt** del jugador como los proyectiles de los Jefes (`CÁLCULO`, `DEADLOCK`, `ROLLBACK`, `SEV-1`) impactan y detonan contra tuberías, bloques y plataformas de cobertura.
- **Peligros y Enemigos:**
  - **Abismos con lava** (con sistema de reaparición inteligente en el último punto firme seguro `lastSafeX/Y` y penalización de `-34 HP`).
  - **Pinchos de Firewall** en el suelo (`-25 HP`).
  - **Plataformas móviles** horizontales sobre abismos.
  - **Enemigos variados:** *Bugs* estándar (`1 HP`), *Bugs Blindados* (`2 HP`) y *Drones* aéreos.

### Controles (Teclado y Móvil)

| Acción | Teclado (Desktop) | Mando Táctil (Móvil / Tablet) |
| :--- | :--- | :--- |
| **Mover Izquierda / Derecha** | `←` `→` o `A` `D` | **D-Pad Deslizable** izquierdo (permite deslizar el pulgar entre `◀` y `▶` sin levantarlo) |
| **Saltar / Doble Salto** | `↑`, `W` o `Barra Espaciadora` | Botón amplio **`▲ JUMP`** (pulgar derecho) |
| **Disparar API Bolt** *(Nivel 1-2+)* | `X` o `J` | Botón **`ATK`** |
| **CI/CD Dash Invulnerable** *(Nivel 1-3+)* | `C`, `K` o `Shift` | Botón **`DASH`** |
| **Cerrar Modal** | `Esc` | Botón `✕` o acción del modal |

---

## 🎵 Motor Musical Chiptune (Web Audio API)

El archivo incluye un sintetizador procedural de 4 voces que emula el chip de sonido **Ricoh 2A03 (NES)** sin cargar ningún archivo de audio externo:

- **Canal Melódico (`square` / `triangle` / `sawtooth`):** Ejecuta las melodías principales según el escenario.
- **Canal de Bajo (`triangle`):** Línea de bajo rítmica sincronizada al BPM de cada pista.
- **Canal de Percusión:** Síntesis de bombo (`Kick`), tarola (`Snare`) y platillos (`Hi-Hat`) mediante barridos rápidos de frecuencia.

### Pistas Dinámicas Incluidas
1. `Portfolio Lobby` *(128 BPM)* — Pantalla de inicio y Modo Rápido.
2. `1-1 IPN Overworld` *(136 BPM)* — Aventura universitaria.
3. `1-2 Digyto Underground` *(122 BPM)* — Tema subterráneo en tono menor.
4. `1-3 TCS Sky Cloud` *(144 BPM)* — Arpegios rápidos en las nubes.
5. `1-4 Citi Fortress` *(138 BPM)* — Fortaleza final.
6. `Boss Battle!` *(165 BPM)* — Se activa automáticamente al entrar en la arena de cualquier Jefe.
7. `Stage Clear!` *(142 BPM)* — Fanfarria de victoria al completar un nivel.

---

## ⚡ Modo Rápido (CV Interactivo + PDF)

Pensado para reclutadores y líderes técnicos que desean revisar el perfil profesional de forma directa:

- **Encabezado Ejecutivo:** Resumen profesional, ubicación (`CDMX, México`) y botones con copiado instantáneo al portapapeles (`yohovanivargas@gmail.com` y `+52 492-218-31-56`).
- **Inventario Técnico Filtrable:** 18 habilidades técnicas con barras de dominio filtrables por categoría (*Lenguajes & Big Data*, *Backend & APIs*, *DevOps & Automatización*, *IA & Automatización Avanzada*, *Plataformas & Herramientas* y *Competencias Core*).
- **Quest Log (Experiencia Profesional):** Línea de tiempo detallada con logros cuantificables en **Citi** (`2025–Presente`), **Tata Consultancy Services — Proyecto CitiBanamex** (`2021–2025`) y **Digyto** (`2020–2021`).
- **Exportación a PDF (`Imprimir / PDF`):** Reglas CSS `@media print` que ocultan elementos de interfaz arcade y convierten el documento a un formato limpio con fondo blanco ideal para guardar como PDF.

---

## 🚀 Instalación y Despliegue

Al tratarse de un proyecto estático autocontenido en HTML5/CSS3/JS, no requiere instalación de dependencias (`npm install` no es necesario):

### Ejecución Local
1. Clona o descarga este repositorio.
2. Abre `index.html` directamente en cualquier navegador moderno (Chrome, Edge, Firefox, Safari) o levanta un servidor local:
   ```bash
   # Con Python 3
   python -m http.server 8080

   # O con Node.js (npx)
   npx serve .
   ```
3. Visita `http://localhost:8080`.

### Despliegue Gratuito en Producción
- **GitHub Pages:** Sube `index.html` y `README.md` a un repositorio en GitHub → *Settings* → *Pages* → Selecciona la rama `main` (`/root`).
- **Vercel / Netlify:** Arrastra la carpeta del proyecto o conecta el repositorio para despliegue automático con HTTPS.

---

## 🔧 Personalización

Si deseas actualizar datos o ajustar parámetros del juego dentro de `index.html`:

- **Datos de Contacto y Enlaces:** Busca `yohovanivargas@gmail.com`, `+52 492-218-31-56`, `LinkedIn` o `GitHub` en la sección `#quick-mode-view`.
- **Logros y Niveles:** Edita el arreglo `LEVELS_DATA` (soporta bloques `es` y `en` por separado).
- **Habilidades y Experiencia del CV:** Edita `SKILLS_DATA` y `QUICK_EXPERIENCE_DATA`.
- **Dificultad y Energía:** Ajusta `MAX_PLAYER_HP` (por defecto `100`) o los parámetros `maxHp`, `speed` y `fireInterval` dentro del objeto `boss` de cada nivel.

---

Desarrollado con pasión por la ingeniería de software y los videojuegos retro · **Yohovani Vargas** (CDMX, México).