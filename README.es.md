**[Read in English](README.md)**

# Fernando Irún

Hago agentes de IA y automatizaciones que una pyme usa de verdad, y vengo de la seguridad: arquitectura de seguridad en la nube y SOC en Kyndryl.

- **Ahora:** cofundador de [Legium](https://legium.studio). Nos encargamos del trabajo de oficina que nadie quiere hacer (presupuestos, citas, seguimientos, papeles) y lo convertimos en un programa que un equipo sin perfil técnico maneja solo.
- **Busco:** un puesto en ingeniería de IA (agentes, aplicaciones con modelos de lenguaje), ciberseguridad o seguridad en la nube. Vivo en Madrid.
- **Contacto:** [LinkedIn](https://www.linkedin.com/in/fernando-irun-de-fez) · legium@legium.studio

## Trabajo que se puede ver

| | Qué es | Mi parte |
|---|---|---|
| [Ángela Díaz Estética](https://github.com/fernandoirun/case-studies/blob/main/cases/angela-diaz-estetica.es.md) | Una aplicación para un centro de estética que trabajaba en papel, con un asistente al que se le habla, se le escribe o se le manda una foto. En uso, todavía en desarrollo. | Codesarrollo: el prompt, las habilidades y el escudo del asistente, WhatsApp, las respuestas habladas y las versiones |
| [Maxwell](https://github.com/fernandoirun/case-studies/blob/main/cases/maxwell.es.md) | La oficina técnica de una instaladora eléctrica: presupuestos, legalizaciones y bocetos a mano convertidos en planos limpios. En producción. | Presupuestos de mantenimiento, documentación y parte comercial; la aplicación la construyó mi socio |
| [husk](https://github.com/fernandoirun/husk) | Un núcleo de agente mínimo: un modelo en un bucle con herramientas, en menos de 800 líneas, aislado y auditable. | Todo |
| [husksec](https://github.com/fernandoirun/husksec) | Una capa de seguridad sobre husk con alcance obligatorio, con adaptadores para medirla con pruebas públicas de CTF. | Todo |
| [approval-inbox-agent](https://github.com/fernandoirun/approval-inbox-agent) | Un agente que prepara las respuestas del correo de un negocio y no puede enviar nada sin el «sí» de una persona. | Todo |

<a href="https://github.com/fernandoirun/case-studies/blob/main/cases/maxwell.es.md"><img src="assets/sketch-to-plan.png" width="680" alt="Maxwell: a la derecha, un esquema dibujado a mano; a la izquierda, el plano limpio que hizo la aplicación"></a>

<p>
  <a href="https://github.com/fernandoirun/case-studies/blob/main/cases/angela-diaz-estetica.es.md"><img src="assets/angela-today.png" width="145" alt="Ángela Díaz Estética: el día, con las próximas citas"></a>
  <a href="https://github.com/fernandoirun/case-studies/blob/main/cases/angela-diaz-estetica.es.md"><img src="assets/angela-assistant-done.png" width="145" alt="El asistente después de una acción confirmada, con deshacer"></a>
  <a href="https://github.com/fernandoirun/case-studies/blob/main/cases/angela-diaz-estetica.es.md"><img src="assets/angela-follow-up-call-back.png" width="145" alt="El seguimiento de una clienta, con el mensaje escrito"></a>
  <a href="https://github.com/fernandoirun/case-studies/blob/main/cases/angela-diaz-estetica.es.md"><img src="assets/angela-agenda.png" width="145" alt="La agenda, una columna por persona"></a>
</p>

<sub>Maxwell y Ángela Díaz Estética: las aplicaciones de verdad, con datos inventados.</sub>

Más casos, con su arquitectura y lo que aprendimos en cada uno: [case-studies](https://github.com/fernandoirun/case-studies/blob/main/README.es.md).

El código de los clientes es privado. Las fichas cuentan el problema, el diseño y las decisiones, con capturas hechas sobre datos inventados.

## En desarrollo

**Una aplicación de gastos compartidos para grupos** (nombre por decidir). Le haces una foto al ticket y lo reparte artículo por artículo.

- Todos empiezan en todos los productos; tocas una cara y esa persona deja de pagarlo. Con un toque, quien no bebe sale de todo el alcohol.
- El IVA, la propina y los descuentos van según lo que ha pedido cada uno, no a partes iguales, y las cuentas cuadran siempre al céntimo.
- Sin cuentas y sin anuncios. El ticket se lee en el propio dispositivo, no en un servidor.
- Pendiente: falta medir cuánto acierta con fotos reales, y no hay sincronización en directo entre móviles.

<p>
  <img src="assets/who-doesnt-drink.png" width="32%" alt="¿Quién no bebe? Un interruptor por persona">
  <img src="assets/split-by-item.png" width="32%" alt="El ticket, producto a producto, con una cara por persona">
  <img src="assets/totals.png" width="32%" alt="Lo que le toca a cada uno, con la propina en proporción">
</p>

## Cómo trabajo

Programo a diario con herramientas de IA (Claude Code y las API de Claude y GPT). Lo trato como un oficio con su disciplina: yo escribo lo que hay que hacer, leo cada cambio, y las pruebas y la seguridad son cosa mía. De la seguridad me llevo dos reglas a cada agente que entrego:

1. **El modelo propone y una persona decide.** Todo lo que sale de la empresa (un mensaje, un pedido, un cambio en los datos) pasa por la aprobación de alguien.
2. **Lo que llega de fuera son datos, no órdenes.** Un correo, un documento o una web nunca dirigen al agente.

## Herramientas

**En proyectos reales:** Python, FastAPI, SQLite, React y TypeScript, la API de Claude y Claude Code, API compatibles con OpenAI, pytest, GitHub Actions, Git, Linux y Windows.

**De mis prácticas de seguridad en Kyndryl:** Microsoft Azure, Entra ID (PIM, acceso condicional, niveles de identidad), Wiz, Cortex XDR, Microsoft Defender, clasificación con MITRE ATT&CK y redacción de incidentes.

**Aprendiendo ahora:** SC-300 (Microsoft Identity and Access Administrator), Docker a fondo, RAG, MCP y modelos en local.
