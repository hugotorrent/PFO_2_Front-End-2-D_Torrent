# 🏀 PFO2 — Prompt Engineering en Agentes de IA

## Datos del Estudiante

| Campo | Detalle |
|-------|---------|
| **Nombre** | Torrent Hugo |
| **Institución** | IFTS N°29 — Instituto de Formacion Tecnica Superior |
| **Materia** | Desarrollo de Sistemas Web (Front End) - 2° D |
| **Comisión** | Lunes  *("D")* |
| **Entrega** | 26/06/2026 |

---

## 🔗 Deploy

> **[👉 Ver proyecto completo en Vercel](https://tu-proyecto.vercel.app)**

---

## 🎯 Objetivo

Diseñar y estructurar un único prompt inicial de alta precisión para generar una Landing Page sobre la **NBA (equipos y reglas)**. El mismo prompt fue ejecutado en dos agentes de desarrollo distintos para comparar su capacidad de resolución autónoma, sin modificar el código manualmente.

---

## 🤖 Agentes Utilizados

| # | Agente | Modelo | Link |
|---|--------|--------|------|
| 1 | Google Antigravity | Claude Sonnet 4.6 (Thinking) | [Ver Landing](https://tu-proyecto.vercel.app/agent1) |
| 2 | Google Antigravity | Gemini 3.1 Pro | [Ver Landing](https://tu-proyecto.vercel.app/agent2) |

---

## 📄 Prompt Utilizado

```
# Rol
Eres un desarrollador frontend senior especializado en diseño web moderno y experiencia 
de usuario deportiva.

# Tarea
Crea una Landing Page completa, profesional y visualmente atractiva en un único archivo 
HTML con CSS y JavaScript embebidos (sin frameworks externos, solo vanilla JS y CSS puro).

# Tema
Landing Page informativa sobre la NBA: equipos y reglas del juego. 
El nombre del sitio es "NBA ZONE — Tu guía definitiva del básquet".

# Secciones requeridas (en este orden)

1. **Header**: Navbar fijo con logo "🏀 NBA ZONE" y menú de navegación con links ancla 
   a cada sección: Inicio, Equipos, Reglas, Leyendas, Contacto.
   Fondo oscuro semitransparente con efecto blur al hacer scroll.

2. **Hero Section**: Fondo con gradiente de azul oscuro a negro con efecto de cancha 
   de básquet sutil. Título principal: "Descubrí el mundo de la NBA". Subtítulo: 
   "Equipos, reglas, historia y todo lo que necesitás saber sobre el mejor básquet 
   del mundo". Botón CTA: "Explorar ahora" que haga scroll a la sección de equipos.

3. **Equipos Destacados**: Grilla de 6 cards, una por cada equipo icónico:
   - Los Angeles Lakers (color: #552583, emoji: 💜)
   - Boston Celtics (color: #007A33, emoji: 💚)
   - Chicago Bulls (color: #CE1141, emoji: ❤️)
   - Golden State Warriors (color: #1D428A, emoji: 💙)
   - Miami Heat (color: #98002E, emoji: 🔥)
   - New York Knicks (color: #006BB6, emoji: 🔵)
   Cada card debe mostrar: emoji del equipo, nombre, conferencia (Este/Oeste), 
   ciudad, y un dato curioso o número de campeonatos. Efecto hover con el color 
   del equipo.

4. **Reglas del Juego**: Sección con fondo ligeramente diferente. Mostrar 6 reglas 
   fundamentales de la NBA en formato de cards con ícono, título y descripción:
   - ⏱️ Duración del partido: 4 cuartos de 12 minutos cada uno
   - 🏀 24 segundos: El equipo debe intentar encestar en 24 segundos o pierde la posesión
   - 5️⃣ 5 jugadores: Cada equipo tiene 5 jugadores en cancha simultáneamente
   - 3️⃣ Triple: Anotar desde más allá de la línea de 3 puntos vale 3 puntos
   - 🚫 Faltas: Un jugador es expulsado al acumular 6 faltas personales
   - 🏆 Playoffs: Los 8 mejores de cada conferencia clasifican a los playoffs

5. **Leyendas de la NBA**: 3 cards con foto placeholder (círculo con inicial), nombre, 
   apodo, equipo más representativo y logro destacado:
   - Michael Jordan — "Air Jordan" — Chicago Bulls — 6 campeonatos, 6 MVP de Finals
   - LeBron James — "King James" — Lakers/Heat/Cavaliers — 4 campeonatos, récord de puntos
   - Kobe Bryant — "Black Mamba" — Los Angeles Lakers — 5 campeonatos, 81 puntos en un juego

6. **Formulario de Contacto**: Título "¿Tenés alguna pregunta sobre la NBA?". 
   Campos: Nombre, Email, Equipo favorito (dropdown con los 30 equipos de la NBA), 
   Mensaje, y botón "Enviar pregunta". Solo maquetado visual, sin backend.

7. **Footer**: Logo "🏀 NBA ZONE", descripción "Tu fuente de información sobre la NBA", 
   links de navegación, íconos de redes sociales (🐦 Twitter, 📸 Instagram, 
   📘 Facebook, ▶️ YouTube) y texto "Este sitio es de carácter informativo y educativo. 
   No tiene afiliación oficial con la NBA."

# Requisitos técnicos
- Un solo archivo index.html autocontenido
- CSS moderno con variables CSS, flexbox y grid
- Paleta de colores: 
    Primario: #1D428A (azul NBA)
    Acento: #C8102E (rojo NBA)
    Fondo principal: #0a0a0a (negro)
    Fondo cards: #1a1a1a
    Texto: #ffffff y #cccccc
- Tipografía: Google Fonts — "Bebas Neue" para títulos, "Inter" para texto
- Responsive: mobile, tablet y desktop con media queries
- Animaciones: fade-in al hacer scroll (IntersectionObserver), hover suave en cards
- Navbar que cambia de estilo al hacer scroll hacia abajo

# Restricciones
- No usar frameworks como React, Vue o Angular
- No usar librerías CSS como Bootstrap o Tailwind
- Todo el código en un único archivo HTML
- El resultado debe poder abrirse directamente en el navegador sin servidor

# Resultado esperado
Un archivo index.html completo, funcional y visualmente impactante sobre la NBA, 
listo para subir a GitHub y desplegar en Vercel.
```

---

## 📁 Estructura del Repositorio

```
pfo2-nba/
├── index.html          # Portada de acceso con los 3 links
├── prompt.html         # Prompt en formato visual
├── agent1/
│   └── index.html      # Landing generada con Claude Sonnet 4.6 (Thinking)
├── agent2/
│   └── index.html      # Landing generada con Gemini 3.1 Pro
├── screenshots/
│   ├── agent1.png      # Captura del sitio generado por Agente 1
│   └── agent2.png      # Captura del sitio generado por Agente 2
└── README.md
```

---

## 📸 Capturas de Pantalla

### Agente 1 — Claude Sonnet 4.6 (Thinking)


###  Inicio
![Pantalla Inicio](/screenshots/C1.png)
### Equipos
![Pantalla Equipos](/screenshots/C2.png)
### Reglas
![Pantalla Reglas](/screenshots/C5.png)
### Leyendas
![Pantalla Leyendas](/screenshots/C3.png)
### Contactos
![Pantalla Contactos](/screenshots/C4.png)

### Agente 2 — Gemini 3.1 Pro


###  Inicio
![Pantalla Inicio](/screenshots/G1.png)
### Equipos
![Pantalla Equipos](/screenshots/G2.png)
### Reglas
![Pantalla Reglas](/screenshots/G5.png)
### Leyendas
![Pantalla Leyendas](/screenshots/G3.png)
### Contactos
![Pantalla Contactos](/screenshots/G4.png)
---

## ⚙️ Proceso de Desarrollo

1. Se diseñó un único prompt siguiendo las guías oficiales de **Anthropic** y **OpenAI** para prompt engineering
2. El prompt fue ejecutado en **Google Antigravity** con el modelo **Claude Sonnet 4.6 (Thinking)**
3. El mismo prompt fue ejecutado nuevamente con el modelo **Gemini 3.1 Pro**
4. En ningún caso se modificó el código generado manualmente — los agentes actuaron de forma autónoma
5. Ambas landings fueron integradas en un único repositorio con una portada de acceso

---

## 📚 Fuentes de Prompt Engineering

- [Anthropic — Prompt Engineering Guide](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview)
- [OpenAI — Prompt Engineering Guide](https://platform.openai.com/docs/guides/prompt-engineering)

---

*Este proyecto es de carácter educativo — IFTS N°29 · 2026*
