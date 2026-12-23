**[Read in English](README.md)**

# Fernando Irún

Hago agentes de IA y automatizaciones que una pyme usa de verdad. Antes hice prácticas de seguridad en Kyndryl, en arquitectura de seguridad en la nube y en el SOC.

- **¿Llevas una empresa?** Empieza por estas [diez preguntas antes de meter un agente](https://github.com/fernandoirun/how-i-build-ai-agents/blob/main/docs/es/5-para-empresas.md): tres minutos, sin saber de tecnología. En [Legium](https://legium.studio) somos dos, Daniel Alarcón y yo, y nos encargamos del trabajo de oficina que nadie quiere hacer: presupuestos, citas, seguimientos, papeles. Escríbenos a legium@legium.studio.
- **¿Buscas a alguien para tu equipo?** Busco un puesto en ingeniería de IA (agentes, aplicaciones con modelos de lenguaje), ciberseguridad o seguridad en la nube. Vivo en Madrid. Me encuentras en [LinkedIn](https://www.linkedin.com/in/fernando-irun-de-fez).

## Trabajo que se puede ver

| | Qué es | Mi parte |
|---|---|---|
| [**Cómo construyo agentes de IA**](https://github.com/fernandoirun/how-i-build-ai-agents/blob/main/README.es.md) | Una guía en cinco capítulos cortos: qué decide la IA y qué no, habilidades, seguridad, pruebas y diez preguntas para cualquier empresa. Con vídeos y un ejemplo completo. | Todo |
| [Ángela Díaz Estética](https://github.com/fernandoirun/case-studies/blob/main/cases/angela-diaz-estetica.es.md) | Una aplicación para un centro de estética que trabajaba en papel, con un asistente al que se le habla, se le escribe o se le manda una foto. Entregada, todavía en desarrollo. | La hacemos juntos [Daniel Alarcón](https://github.com/DAJA24) y yo. Lo mío: las instrucciones, las habilidades y el escudo del asistente, WhatsApp, las respuestas habladas y las versiones |
| [Maxwell](https://github.com/fernandoirun/case-studies/blob/main/cases/maxwell.es.md) | La oficina técnica de una instaladora eléctrica: presupuestos, legalizaciones y bocetos a mano convertidos en planos limpios. En uso. | La diseñó y la construyó Daniel. Yo ayudé con los presupuestos de mantenimiento, la documentación y la parte comercial |
| [husk](https://github.com/fernandoirun/husk) | Un agente mínimo hecho desde cero, en menos de 800 líneas. Ejecuta las órdenes en un contenedor aislado y deja registrado cada paso. | Todo |
| [husksec](https://github.com/fernandoirun/husksec) | Un agente para pruebas de seguridad autorizadas: sus escáneres solo se lanzan contra los objetivos apuntados en un fichero. Sabe leer retos públicos de hacking (CTF); aún no hay resultados publicados. | Todo |
| [approval-inbox-agent](https://github.com/fernandoirun/approval-inbox-agent) | Una demo que se puede ejecutar: prepara respuestas de correo y no puede enviar ninguna sin el visto bueno de una persona. Correos inventados y envío simulado. | Todo |

<table>
<tr>
<td width="50%" valign="top"><b>Pídeselo a tu manera</b><br>Una persona del centro se lo pide, el asistente avisa de un choque y ella decide.<br><br>

https://github.com/user-attachments/assets/7000e079-575c-454d-9e92-0ddd0a165a05

</td>
<td width="50%" valign="top"><b>Alguien intenta engañarlo, dos veces</b><br>Una orden escondida en un mensaje y un falso técnico.<br><br>

https://github.com/user-attachments/assets/88895d1e-74fd-4db6-b622-ffb5ff6c4c19

</td>
</tr>
</table>

[Ocho vídeos más](https://github.com/fernandoirun/case-studies/blob/main/README.es.md), de menos de 35 segundos y sin necesidad de sonido. Uno para empezar: [un boceto a mano convertido en un plano eléctrico limpio](https://github.com/fernandoirun/case-studies/blob/main/cases/maxwell.es.md#míralo-funcionando), con el motor que construyó Daniel.

<p>
  <a href="https://github.com/fernandoirun/case-studies/blob/main/cases/angela-diaz-estetica.es.md"><img src="assets/angela-today.png" width="145" alt="Ángela Díaz Estética: el día, con las próximas citas"></a>
  <a href="https://github.com/fernandoirun/case-studies/blob/main/cases/angela-diaz-estetica.es.md"><img src="assets/angela-assistant-done.png" width="145" alt="El asistente después de una acción confirmada, con deshacer"></a>
  <a href="https://github.com/fernandoirun/case-studies/blob/main/cases/angela-diaz-estetica.es.md"><img src="assets/angela-follow-up-call-back.png" width="145" alt="El seguimiento de una clienta, con el mensaje escrito"></a>
  <a href="https://github.com/fernandoirun/case-studies/blob/main/cases/angela-diaz-estetica.es.md"><img src="assets/angela-agenda.png" width="145" alt="La agenda, una columna por persona"></a>
</p>

<sub>Maxwell y Ángela Díaz Estética: las aplicaciones de verdad, con datos inventados.</sub>

Más casos, con su arquitectura y lo que aprendimos en cada uno: [case-studies](https://github.com/fernandoirun/case-studies/blob/main/README.es.md).

El código de los clientes es privado. Las fichas cuentan el problema, el diseño y las decisiones, con capturas hechas sobre datos inventados.

## Cómo trabajo

Programo a diario con herramientas de IA (Claude Code y las API de Claude y GPT). Lo trato como un oficio con su disciplina: yo escribo lo que hay que hacer y leo cada cambio. Probarlo y revisar su seguridad es trabajo mío, no de la IA. De la seguridad me llevo dos reglas a mi trabajo para clientes:

1. **El modelo propone y una persona decide.** Lo importante (un mensaje, un pedido, dinero, datos de salud) espera el visto bueno de alguien. Solo lo pequeño que se puede deshacer puede ir solo, y solo si esa persona lo ha activado.
2. **Lo que llega de fuera son datos, no órdenes.** Aun así, un correo o una web pueden engañar a un modelo. Por eso lo que puede hacer lo limita el programa, no su buen criterio.

## Herramientas

**En proyectos reales:** Python, FastAPI, SQLite, React y TypeScript, la API de Claude y Claude Code, API compatibles con OpenAI, pytest, GitHub Actions, Git, Linux y Windows.

**De mis prácticas de seguridad en Kyndryl:** Microsoft Azure, Entra ID (PIM, acceso condicional, niveles de identidad), Wiz, Cortex XDR, Microsoft Defender, clasificación con MITRE ATT&CK y redacción de incidentes.

**Aprendiendo ahora:** SC-300 (Microsoft Identity and Access Administrator), Docker a fondo, RAG, MCP y modelos en local.

## En desarrollo

**Una aplicación de gastos compartidos para grupos** (nombre por decidir). Le haces una foto al ticket y lo repartes artículo por artículo: tocas una cara y esa persona ya no lo paga, y con un solo toque quien no bebe deja de pagar el alcohol. El IVA, la propina y los descuentos van según lo que ha pedido cada uno. Sin cuentas, sin anuncios, y el ticket se lee en el propio móvil. Falta medir cuánto acierta con fotos reales.

<p>
  <img src="assets/who-doesnt-drink.png" width="32%" alt="¿Quién no bebe? Un interruptor por persona">
  <img src="assets/split-by-item.png" width="32%" alt="El ticket, producto a producto, con una cara por persona">
  <img src="assets/totals.png" width="32%" alt="Lo que le toca a cada uno, con la propina en proporción">
</p>
