---
marp: true
theme: default
paginate: true
transition: fade
size: 16:9
lang: es-ES
title: "Desarrollo cloud native con Aspire, sin YAML hasta el final!"
description: "Aplicación distribuida con API .NET, frontend Node, worker Python, PostgreSQL y Redis; ejecución local y despliegue a Azure Container Apps con Aspire."
header: '<span class="event-mark">Azure Cloud Lab <strong>2026</strong></span>'
footer: "Emiliano Montesdeoca · Azure Cloud Lab 2026"
style: |
  @font-face {
    font-family: "Space Grotesk";
    src: url("assets/SpaceGrotesk-VariableFont_wght.ttf") format("truetype");
    font-style: normal;
    font-weight: 300 700;
    font-display: swap;
  }
  :root {
    --net-navy: #000819;
    --net-night: #005a9e;
    --net-cyan: #ff4f12;
    --net-cyan-text: #005a9e;
    --net-purple: #0078d4;
    --net-violet: #ffcfa4;
    --net-blue: #0085fd;
    --net-ink: #212528;
    --net-surface: #f2f4f7;
    --net-muted: #63717a;
    --net-border: #d6dde2;
  }
  section {
    font-family: "Space Grotesk", "Segoe UI", "Inter", system-ui, sans-serif;
    font-size: 28px;
    line-height: 1.38;
    padding: 58px 72px 72px;
    background: #ffffff;
    color: var(--net-ink);
  }
  section h1 { font-size: 1.82em; line-height: 1.12; color: var(--net-navy); letter-spacing: -0.025em; }
  section.lead h1.cover-title { font-size: 2.35em; line-height: 1.04; max-width: 12em; }
  section h2 { font-size: 1.42em; line-height: 1.18; color: var(--net-navy); margin-bottom: 0.55em; }
  section h3 { color: var(--net-purple); margin-bottom: 0.25em; }
  section strong { color: var(--net-navy); }
  section a { color: var(--net-purple); text-decoration-color: var(--net-cyan); text-underline-offset: 0.1em; }
  section li { margin: 0.34em 0; }
  section code { font-size: 0.82em; background: var(--net-surface); padding: 0.1em 0.25em; border-radius: 4px; }
  section pre { font-size: 0.67em; line-height: 1.36; background: var(--net-surface); border-left: 4px solid var(--net-cyan); padding: 0.55em 0.75em; }
  section pre code { font-size: 1em; background: transparent; padding: 0; }
  section header { top: 28px; right: 72px; left: auto; width: 220px; text-align: right; }
  section header p { margin: 0; }
  section header .event-mark {
    display: inline-block;
    color: var(--net-navy);
    font-size: 19px;
    font-weight: 700;
    letter-spacing: -0.035em;
    border-bottom: 2px solid var(--net-cyan);
    padding-bottom: 0.12em;
    white-space: nowrap;
  }
  section header .event-mark strong { color: var(--net-cyan-text); }
  section footer { left: 72px; bottom: 18px; font-size: 13px; color: var(--net-muted); }
  section::after { right: 72px; bottom: 18px; font-size: 13px; color: var(--net-muted); }
  section.lead {
    background:
      radial-gradient(ellipse at 82% 15%, rgba(0, 120, 212, 0.26), transparent 30%),
      radial-gradient(ellipse at 16% 94%, rgba(255, 79, 18, 0.16), transparent 32%),
      linear-gradient(135deg, var(--net-navy) 0%, var(--net-night) 100%);
    color: #fff;
  }
  section.lead h1, section.lead h2, section.lead strong, section.lead a { color: #fff; }
  section.lead h2 { color: var(--net-cyan); }
  section.lead p { color: #eef3f6; }
  section.lead header .event-mark { color: #fff; }
  section.lead header .event-mark strong { color: var(--net-cyan); }
  section.lead footer, section.lead::after { color: #afbabe; }
  section.lead .event-name {
    margin: 0.45em 0 0.35em;
    color: var(--net-violet);
    font-size: 0.75em;
    line-height: 1.2;
  }
  section.bio .bio-layout {
    display: grid;
    grid-template-columns: minmax(0, 1.2fr) minmax(0, 0.8fr);
    align-items: center;
    gap: 1.15em;
  }
  section.bio .bio-copy { align-self: start; font-size: 0.82em; line-height: 1.3; }
  section.bio .bio-copy ul { margin: 0.4em 0 0.7em; padding-left: 1.1em; }
  section.bio .bio-copy li { margin: 0.35em 0; line-height: 1.25; }
  section.bio .bio-badges { display: flex; align-items: center; gap: 0.55em; margin-top: 0.55em; }
  section.bio .bio-badges img { display: block; width: auto; height: 86px; object-fit: contain; }
  section.bio .bio-badges img.mvp { height: 46px; }
  section.bio .bio-photo {
    display: block;
    width: 100%;
    height: 390px;
    border-radius: 10px;
    object-fit: cover;
    object-position: center 32%;
  }
  section.hook {
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
  }
  section.hook h1 { max-width: 15em; font-size: 2.2em; line-height: 1.1; }
  section.components .component-grid {
    display: grid;
    grid-template-columns: repeat(4, minmax(0, 1fr));
    gap: 0.45em;
    margin-top: 0.75em;
  }
  section.components .component-card {
    display: flex;
    min-height: 1.65em;
    align-items: center;
    justify-content: center;
    padding: 0.3em 0.4em;
    border: 1px solid var(--net-border);
    border-left: 4px solid var(--net-cyan);
    border-radius: 8px;
    background: var(--net-surface);
    color: var(--net-navy);
    font-size: 0.68em;
    font-weight: 600;
    text-align: center;
  }
  section .cols { display: grid; grid-template-columns: 1fr 1fr; gap: 1.3em; align-items: start; }
  section .cols-wide { display: grid; grid-template-columns: 1.35fr 0.65fr; gap: 1.25em; align-items: start; }
  section .cols-narrow { display: grid; grid-template-columns: 0.7fr 1.3fr; gap: 1.25em; align-items: start; }
  section .card-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 0.55em; }
  section .card-grid.three { grid-template-columns: repeat(3, minmax(0, 1fr)); }
  section .card {
    padding: 0.55em 0.65em;
    border: 1px solid var(--net-border);
    border-radius: 9px;
    background: var(--net-surface);
  }
  section .card h3 { margin: 0 0 0.25em; font-size: 0.85em; }
  section .card p, section .card li { font-size: 0.7em; }
  section .architecture {
    display: grid;
    grid-template-columns: 1fr auto 1fr auto 1fr;
    align-items: center;
    gap: 0.42em;
    margin: 1em 0;
  }
  section .architecture .resource {
    min-height: 3em;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    padding: 0.4em;
    border: 2px solid var(--net-cyan);
    border-radius: 10px;
    background: var(--net-surface);
    text-align: center;
  }
  section .architecture .resource small { color: var(--net-muted); font-size: 0.58em; }
  section .architecture .arrow { color: var(--net-purple); font-size: 1.5em; font-weight: 700; }
  section .highlight { color: var(--net-cyan-text); font-weight: 700; }
  section blockquote { border-left: 5px solid var(--net-cyan); padding-left: 0.7em; color: #3d464c; }
  section table { font-size: 0.7em; width: 100%; }
  section th { background: var(--net-navy); color: #fff; }
  .small { font-size: 0.68em; color: var(--net-muted); }
  .tiny { font-size: 0.58em; color: var(--net-muted); }
  .metric { font-size: 1.45em; font-weight: 700; line-height: 1.15; color: var(--net-navy); }
---

<!-- _class: lead -->
<!-- _paginate: false -->

<h1 class="cover-title">Desarrollo cloud native con Aspire, sin YAML hasta el final!</h1>

## Dos APIs, una base de datos, Redis y un modelo mental que escala

**Emiliano Montesdeoca del Puerto**

<p class="event-name">Azure Cloud Lab 2026 · 1 de diciembre · 16:00 hora local / 17:00 CET</p>

<!--
TIEMPO: 0:00 – 0:30

Dar la bienvenida al evento y presentar la promesa: modelar en código una aplicación distribuida,
ejecutarla en local con el Dashboard y llevarla a Azure Container Apps sin empezar escribiendo YAML.
-->

---

<!-- _class: bio -->

## Hola, soy Emi

<div class="bio-layout">
  <div class="bio-copy">
    <ul>
      <li>Uruguayo, canario de adopción</li>
      <li>Cloud Solutions Team Lead · Intelequia</li>
      <li>Microsoft MVP en Developer Technologies desde 2022</li>
      <li>Me interesa reducir el “tiempo hasta primera ejecución” de los equipos</li>
    </ul>
    <div class="bio-badges">
      <img src="assets/most-active-speaker-2025.svg" alt="Most Active Speaker 2025">
      <img src="assets/most-active-speaker-2024.svg" alt="Most Active Speaker 2024">
      <img src="assets/most-active-speaker-2023.svg" alt="Most Active Speaker 2023">
      <img class="mvp" src="assets/microsoft-mvp.png" alt="Microsoft MVP">
    </div>
  </div>
  <img class="bio-photo" src="https://avatars.githubusercontent.com/u/13499480?v=4" alt="Fotografía de Emiliano Montesdeoca">
</div>

<!--
TIEMPO: 0:30 – 2:00

Presentación breve. No convertirla en un currículum. Conectar la charla con una preocupación real:
que una persona nueva pueda clonar, ejecutar y entender el sistema sin recibir instrucciones de
configuración repartidas por chat, tickets y documentos desactualizados.
-->

---

<!-- _class: lead hook -->

<h1>¿Por qué construir una aplicación empieza tan lejos de escribir funcionalidad?</h1>

<!--
TIEMPO: 3:00 – 4:00

Dejar dos segundos para pensar. Pedir por manos o chat: ¿cuántas terminales, contenedores, cadenas de
conexión y pasos de “lee el README” hacen falta antes de probar una funcionalidad?
-->

---

<!-- _class: components -->

## Una aplicación es más que el código

<div class="component-grid">
  <div class="component-card">Servicios</div>
  <div class="component-card">Bases de datos</div>
  <div class="component-card">Mensajería</div>
  <div class="component-card">Caché</div>
  <div class="component-card">Puertos</div>
  <div class="component-card">Secretos</div>
  <div class="component-card">Entornos</div>
  <div class="component-card">Dependencias</div>
  <div class="component-card">Health checks</div>
  <div class="component-card">Logs y trazas</div>
  <div class="component-card">Despliegue</div>
  <div class="component-card">Onboarding</div>
</div>

<br>

**El problema no es que existan. El problema es conectarlas una y otra vez.**

<!--
TIEMPO: 4:00 – 5:30

Recorrer solo tres grupos: ejecución, configuración y observación. No hace falta tener todos los
elementos. La propuesta de Aspire es dar a esas relaciones un lugar compartido.
-->

---

## El coste oculto del “ya casi funciona”

<div class="cols">
<div>

### Lo que repetimos

- Ejecutar proyectos en el orden correcto
- Descubrir puertos que cambian
- Copiar cadenas de conexión
- Esperar a que una dependencia esté lista
- Correlacionar logs entre servicios

</div>
<div>

### Lo que se rompe

- El README envejece
- Cada portátil queda configurado distinto
- El entorno local no se parece al destino
- Diagnosticar lleva más que corregir
- El onboarding depende de una persona

</div>
</div>

<!--
TIEMPO: 5:30 – 7:30

Enfatizar que Docker Compose resuelve parte del problema de contenedores, pero no toda la experiencia:
la aplicación, el código, la configuración, los health checks y la observabilidad siguen siendo una
responsabilidad dispersa. Aspire trabaja una capa por encima.
-->

---

## Aspire, en una frase

# Una forma **code-first** de describir, ejecutar y observar sistemas distribuidos.

Aspire conecta:

1. lo que forma tu aplicación
2. qué necesita cada recurso
3. cómo se arranca, se diagnostica y se publica

<!--
TIEMPO: 7:30 – 9:00

Definición deliberadamente sencilla. “Code-first” significa que la topología se versiona junto al
código y se revisa como cualquier otra modificación. No significa que Aspire sea un framework
obligatorio para todos los servicios.
-->

---

## Qué es… y qué no es

<div class="cols">
<div class="card">

### Sí

- Orquestación para desarrollo
- Modelo de recursos y relaciones
- Integraciones y configuración
- Dashboard de observabilidad
- Artefactos de despliegue

</div>
<div class="card">

### No

- Un reemplazo de ASP.NET Core
- Un proveedor cloud
- Un runtime al que migrar todo
- Una obligación de usar contenedores
- Una abstracción que oculta todo

</div>
</div>

<!--
TIEMPO: 9:00 – 10:30

Aspire no sustituye Kubernetes, Azure Container Apps, ASP.NET Core o Docker Compose. Puede orquestar
proyectos y contenedores localmente y generar artefactos para distintos destinos. Si el equipo no se
beneficia del problema de composición, tampoco hay que usarlo por obligación.
-->

---

## Las cuatro piezas que conviene recordar

<div class="card-grid">
  <div class="card">
    <h3>AppHost</h3>
    <p>El modelo ejecutable: recursos, dependencias, endpoints y destino.</p>
  </div>
  <div class="card">
    <h3>Integraciones</h3>
    <p>Paquetes que unen aplicaciones con PostgreSQL, Redis, Azure, Kafka, etc.</p>
  </div>
  <div class="card">
    <h3>Service Defaults</h3>
    <p>Observabilidad, health checks, descubrimiento y resiliencia comunes.</p>
  </div>
  <div class="card">
    <h3>Dashboard + CLI</h3>
    <p>Ejecutar, explorar, describir, diagnosticar, publicar y desplegar.</p>
  </div>
</div>

<!--
TIEMPO: 10:30 – 12:00

Estas cuatro piezas son el mapa mental de toda la sesión. En la demo veremos las cuatro, pero el
AppHost será el protagonista.
-->

---

<!-- _class: lead hook -->
<!-- _paginate: false -->

<h1>IT'S DEMO TIME</h1>

<!--
TIEMPO: 19:00 – 41:30

Cambiar a la terminal y dejar esta slide fuera del flujo visual. La demo completa se ejecuta en vivo:
crear la solución, conectar las dos APIs, añadir PostgreSQL, añadir Redis, mostrar observabilidad y,
si hay tiempo, publicar a Docker Compose.

No hay que mostrar comandos en las slides; el guion privado completo está en DEMO.md.
-->

---

## Cuándo encaja Aspire

<div class="cols">
<div>

### Muy buen encaje

- 2+ servicios o procesos
- infraestructura local repetible
- diagnóstico distribuido
- onboarding frecuente
- varios destinos de publicación

</div>
<div>

### Evalúa el coste

- una sola aplicación sencilla
- políticas internas muy rígidas
- integración ya resuelta con otra plataforma
- equipo que no necesita modelo local compartido

</div>
</div>

<!--
TIEMPO: 42:00 – 43:00

No vender Aspire como requisito universal. Es especialmente útil cuando la complejidad ya está en la
composición. La demo usa cuatro dependencias para hacerlo visible con poco código.
-->

---

## Tres ideas para llevarte

1. **Modela la aplicación**, no solo cada proyecto.
2. **Usa las mismas relaciones** para arrancar, observar y publicar.
3. **Prueba Aspire sobre un problema real** antes de rediseñar el sistema.

```bash
dotnet new aspire
aspire run
```

<p class="small">Guion completo: <code>DEMO.md</code> · Código final: <code>src/</code></p>

<!--
TIEMPO: 43:00 – 44:30

Cerrar el contenido antes de las preguntas. Si el formato real reserva cinco minutos, arrancar Q&A
al minuto 55; estas frases deben poder omitirse sin perder el mensaje.
-->

---

<!-- _class: lead -->
<!-- _paginate: false -->

# Gracias

## ¿Preguntas?

**Emiliano Montesdeoca**

linkedin.com/in/emimontesdeoca · @emimontesdeocaa

<p class="small">
  <a href="https://www.youtube.com/watch?v=5K1D3exiClY">YouTube</a> ·
  <a href="https://www.linkedin.com/events/7531709180458520576?viewAsMember=true">LinkedIn</a> ·
  <a href="https://www.azurecloudlab.net/">Azure Cloud Lab 2026</a>
</p>

<!--
TIEMPO: 44:30 – 60:00

Preguntas previsibles:
- ¿Puedo usar Aspire sin Azure? Sí. La demo es 100 % local y se publica a Docker Compose.
- ¿Sustituye a Docker Compose? Puede publicar uno, pero su valor principal es el modelo unificado.
- ¿Aspire es solo local? No. También modela y publica destinos de despliegue; el Dashboard puede
  incluirse en artefactos de Compose y Kubernetes.
- ¿Por qué no EF Core? Para mantener la demo mínima y enseñar la integración de conexión Npgsql.

Si no se conoce una respuesta: anotarla y responder después con la documentación oficial enlazada.
-->
