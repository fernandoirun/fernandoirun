**[Read in English](README.md)**

<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="assets/hero-es-dark.png">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/hero-es-dark-mobile.png">
  <source media="(max-width: 600px)" srcset="assets/hero-es-light-mobile.png">
  <img src="assets/hero-es-light.png" alt="Fernando Irún. Agentes de IA y automatización, con la seguridad por delante. La IA propone, una persona decide. Al lado, un ejemplo con texto inventado: una consulta, el borrador de la IA, tres comprobaciones y dos botones, enviar o no enviar.">
</picture>

Soy Fernando y vivo en Madrid. Hago **agentes de IA y automatizaciones para empresas pequeñas**. Me ocupo sobre todo de decidir qué puede hacer cada agente y de probarlo.

**Busco un puesto** en ingeniería de IA, ciberseguridad o seguridad en la nube: [LinkedIn](https://www.linkedin.com/in/fernando-irun-de-fez). Si tienes una empresa, ve directamente a [Legium](#legium) o escribe a legium@legium.studio.

Vengo de sistemas y seguridad. Terminé Administración de Sistemas y Redes (ASIR) en 2026 e hice siete meses de prácticas a jornada completa en Kyndryl, en arquitectura de seguridad en la nube y en el centro de operaciones de seguridad (SOC). Ese mismo año fundé [Legium](https://legium.studio) con Daniel Alarcón.

## Áreas de trabajo

- Agentes de IA con límites, probados con ataques. En la última pasada anotada (9 de diciembre de 2026), el asistente de un centro de estética resolvió bien 48 de 49 peticiones. Algo más de la mitad eran ataques, y en la que falló no se escapó nada. Es solo una prueba rápida, no garantiza que sea seguro. El método está en la guía [Cómo construyo agentes de IA](https://github.com/fernandoirun/how-i-build-ai-agents/blob/main/README.es.md), y [approval-inbox-agent](https://github.com/fernandoirun/approval-inbox-agent/blob/main/README.es.md) es una demo que se puede ejecutar.
- Automatización en tu propio servidor, con n8n, Postgres, Docker, avisos por correo y copias de seguridad que se restauran en cada pasada de pruebas. Un ejemplo es [self-hosted-automation-stack](https://github.com/fernandoirun/self-hosted-automation-stack/blob/main/README.es.md), que se levanta con una orden.
- Asistentes dentro de una aplicación de empresa: habilidades, respuestas habladas, WhatsApp y un escudo contra la manipulación, sobre la base que construyó Daniel. Se puede ver en los vídeos de [Ángela Díaz Estética](https://github.com/fernandoirun/case-studies/blob/main/cases/angela-diaz-estetica.es.md).
- Seguridad. En Kyndryl trabajé en identidad y Zero Trust en Azure y en la clasificación de incidentes del SOC, pero eso es interno. En público tengo [azure-zero-trust-baseline](https://github.com/fernandoirun/azure-zero-trust-baseline/blob/main/README.es.md) y [stolen-aws-keys](https://github.com/fernandoirun/stolen-aws-keys/blob/main/README.es.md), los dos con una empresa inventada, [husksec](https://github.com/fernandoirun/husksec) y el [laboratorio](https://github.com/fernandoirun/cybersecurity-home-lab/blob/main/README.es.md).
- Explicar todo esto a gente que no programa: [diez preguntas antes de meter un agente](https://github.com/fernandoirun/how-i-build-ai-agents/blob/main/docs/es/5-para-empresas.md), tres minutos.

## Cómo trabajo

<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="assets/work-es-dark.png">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/work-es-dark-mobile.png">
  <source media="(max-width: 600px)" srcset="assets/work-es-light-mobile.png">
  <img src="assets/work-es-light.png" alt="Seis pasos. Llega algo. Se lee como dato, nunca como una orden. El modelo propone viendo solo lo justo. El programa comprueba. Una persona decide. Se hace una vez y queda escrito.">
</picture>

Los mensajes, los pedidos, el dinero y los datos de salud esperan siempre a que una persona dé el visto bueno. Lo pequeño que se puede deshacer va por su cuenta solo si esa persona lo ha activado.

Lo que llega de fuera lo trato como datos, no como órdenes. Aun así, un correo puede engañar a un modelo, así que es el programa el que limita lo que puede hacer, y esos límites los compruebo con pruebas automáticas.

En este vídeo se le pide algo para la agenda, el asistente avisa de un choque de horas y la persona elige qué hacer.

https://github.com/user-attachments/assets/7000e079-575c-454d-9e92-0ddd0a165a05

<sub>La aplicación real en una copia local, con datos inventados. Las respuestas son de un modelo real, grabadas aparte.</sub>

<details>
<summary><b>Dos intentos de engañarlo:</b> una orden escondida en un mensaje y un falso técnico.</summary>
<br>

https://github.com/user-attachments/assets/88895d1e-74fd-4db6-b622-ffb5ff6c4c19

</details>

## Legium

[Legium](https://legium.studio) somos Daniel Alarcón y yo. Hacemos programas a medida para quitarle papeleo a una empresa: preparan presupuestos, llevan la agenda, recuerdan a quién hay que llamar y rellenan impresos. Los que trabajan allí lo revisan y deciden.

<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="assets/legium-es-dark.png">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/legium-es-dark-mobile.png">
  <source media="(max-width: 600px)" srcset="assets/legium-es-light-mobile.png">
  <img src="assets/legium-es-light.png" alt="Cómo es un encargo. Visitamos, gratis. Ordenamos: una prueba con tus datos, eliges por qué tarea empezamos y te llevas un plan por escrito con precio y plazo. Probamos contigo. En marcha y cuidado: un programa que funciona y un equipo que sabe usarlo. Si no lo ves claro en algún paso, se para ahí.">
</picture>

El precio se cierra antes de empezar. Para pedir la visita, escribe a legium@legium.studio y cuéntanos qué papeleo te quita más tiempo. En [la ficha de Legium](https://github.com/fernandoirun/case-studies/blob/main/cases/legium.es.md) contamos cómo trabajamos y quién hace qué.

## Proyectos

### Clientes de Legium

Los tres clientes ya trabajan con lo que les montamos. El código es privado, así que en cada ficha cuento el problema, la arquitectura, las decisiones y quién hizo qué, con las pantallas de verdad y datos inventados.

- **[Ángela Díaz Estética](https://github.com/fernandoirun/case-studies/blob/main/cases/angela-diaz-estetica.es.md)**. Una aplicación para un centro de estética que trabajaba en papel: agenda, fichas, los números del mes y un asistente al que se le habla, se le escribe o se le manda una foto. En uso a diario, y la seguimos desarrollando. La hacemos juntos [Daniel](https://github.com/DAJA24) y yo. *Mi parte:* el asistente (qué instrucciones sigue, qué sabe hacer y cómo se defiende de los engaños), WhatsApp, las respuestas habladas y las versiones.
- **[Maxwell](https://github.com/fernandoirun/case-studies/blob/main/cases/maxwell.es.md)**. La oficina técnica de una instaladora eléctrica: presupuestos, legalizaciones y bocetos a mano convertidos en planos limpios. En uso. La diseñó y la construyó Daniel. *Mi parte:* ayudar con los presupuestos de mantenimiento, la documentación y la parte comercial.
- **[Mesa de compras](https://github.com/fernandoirun/case-studies/blob/main/cases/purchasing-desk.es.md)** de un departamento de un instituto de FP. En uso. La diseñó y la construyó Daniel. *Mi parte:* algunos de los primeros flujos, en n8n.

<p>
  <a href="https://github.com/fernandoirun/case-studies/blob/main/cases/angela-diaz-estetica.es.md"><img src="assets/angela-today.png" width="145" alt="Ángela Díaz Estética: el día, con las próximas citas"></a>
  <a href="https://github.com/fernandoirun/case-studies/blob/main/cases/angela-diaz-estetica.es.md"><img src="assets/angela-assistant-done.png" width="145" alt="El asistente después de una acción confirmada, con deshacer"></a>
  <a href="https://github.com/fernandoirun/case-studies/blob/main/cases/angela-diaz-estetica.es.md"><img src="assets/angela-follow-up-call-back.png" width="145" alt="El seguimiento de una clienta, con el mensaje escrito"></a>
  <a href="https://github.com/fernandoirun/case-studies/blob/main/cases/angela-diaz-estetica.es.md"><img src="assets/angela-agenda.png" width="145" alt="La agenda, una columna por persona"></a>
</p>

Más: [nuestra propia oficina, la web y diez vídeos cortos](https://github.com/fernandoirun/case-studies/blob/main/README.es.md).

### Proyectos propios (código abierto)

- **[self-hosted-automation-stack](https://github.com/fernandoirun/self-hosted-automation-stack/blob/main/README.es.md)**. Un servicio que contesta las consultas de una empresa desde su propio servidor, y nada sale hasta que una persona lo aprueba. En cada cambio, las pruebas lo levantan desde cero y lo atacan, y después borran los datos y los restauran de una copia. La empresa es inventada y nadie lo usa todavía para trabajar de verdad.

```bash
git clone https://github.com/fernandoirun/self-hosted-automation-stack.git
cd self-hosted-automation-stack && ./stack up
```

<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="assets/stack-es-dark.png">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/stack-es-dark-mobile.png">
  <source media="(max-width: 600px)" srcset="assets/stack-es-light-mobile.png">
  <img src="assets/stack-es-light.png" alt="Arquitectura. Los clientes y la oficina entran por puertas distintas de Caddy. Detrás, en redes sin salida a internet, n8n mueve los pasos y pregunta a un servicio de reglas en Python, a un modelo local opcional, al correo y a PostgreSQL, que guarda el orden de los pasos. Al lado, los paneles y las copias.">
</picture>

Y este es el flujo, tal como se ve en n8n:

<a href="https://github.com/fernandoirun/self-hosted-automation-stack/blob/main/README.es.md#el-flujo"><img src="assets/n8n-workflow.png" alt="El flujo de n8n en cuatro bloques: llega de fuera, el modelo propone, una persona decide, sale una vez"></a>

- **[Cómo construyo agentes de IA](https://github.com/fernandoirun/how-i-build-ai-agents/blob/main/README.es.md)**. Una guía en cinco capítulos cortos: cómo funciona una petición, habilidades, seguridad, pruebas y diez preguntas para cualquier empresa.
- **[approval-inbox-agent](https://github.com/fernandoirun/approval-inbox-agent/blob/main/README.es.md)**. Una demo que prepara respuestas de correo y no puede enviar ninguna sin el visto bueno de una persona. Los correos son inventados y el envío es simulado.
- **[husk](https://github.com/fernandoirun/husk)**. Un agente pequeño hecho desde cero, en menos de 800 líneas de código. Por defecto ejecuta las órdenes en un contenedor de Docker, y deja registrado cada paso.
- **[ai-lab](https://github.com/fernandoirun/ai-lab/blob/main/README.es.md)**. Un kit para montar y examinar un agente en poco tiempo: cuatro plantillas, casos con nota y doce ataques para ver si se deja engañar. Lo hice para competiciones de IA y todavía no lo he llevado a ninguna.
- **[event-scout](https://github.com/fernandoirun/event-scout/blob/main/README.es.md)**. La app con la que me entero de los eventos de IA y ciberseguridad. Lee 22 fuentes dos veces al día, respeta a las que no quieren que las lea un programa y quita lo que el modelo se inventa. Los eventos de las capturas no existen.

<a href="https://github.com/fernandoirun/event-scout/blob/main/README.es.md"><img src="assets/event-scout.png" alt="Cuatro pantallas de event-scout con eventos inventados: a qué estoy apuntado, el mes, un evento y los cursos"></a>

### Seguridad

- **[stolen-aws-keys](https://github.com/fernandoirun/stolen-aws-keys/blob/main/README.es.md)**. Una app para Splunk que detecta el robo de una clave de AWS, sigue las claves y las sesiones que el ladrón ha creado con ella y da las órdenes para desactivarlas. Está probada en un Splunk de verdad, con 161 casos inventados y con un robo que Splunk preparó en 2018 para una competición, pero nunca ha vigilado una cuenta de AWS real.

<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="assets/aws-es-dark.png">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/aws-es-dark-mobile.png">
  <source media="(max-width: 600px)" srcset="assets/aws-es-light-mobile.png">
  <img src="assets/aws-es-light.png" alt="El ladrón encuentra la clave de las fotos dentro de una imagen de Docker. Con ella crea una sesión que dura 36 horas y un administrador nuevo llamado support-aws. Ese usuario tiene una clave, que usa para servidores en Sídney y un modelo de IA, y una contraseña, con la que entra en la consola e intenta parar los registros. Todo acaba en un solo caso, y un informe dice qué hay que desactivar.">
</picture>

- **[azure-zero-trust-baseline](https://github.com/fernandoirun/azure-zero-trust-baseline/blob/main/README.es.md)**. Terraform para una empresa de 25 personas en Azure, para que una contraseña robada no lo entregue todo: administradores solo durante unas horas, reglas de acceso, red privada y seis alertas. No se ha aplicado nunca en un tenant real. En cada cambio se meten 145 errores a propósito, de uno en uno, para comprobar que las pruebas se enteran.

<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="assets/azure-es-dark.png">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/azure-es-dark-mobile.png">
  <source media="(max-width: 600px)" srcset="assets/azure-es-light-mobile.png">
  <img src="assets/azure-es-light.png" alt="Alguien de la empresa pasa por Entra ID para llegar al portal. El portal llega a los documentos y a los secretos por una red privada, y a otra empresa solo a través de un cortafuegos. Los registros van a Microsoft Sentinel, y decide una persona.">
</picture>

- **[husksec](https://github.com/fernandoirun/husksec)**. Un agente para pruebas de seguridad autorizadas: sus escáneres solo se lanzan contra los objetivos apuntados en un fichero. Aún no hay resultados publicados.
- **[cybersecurity-home-lab](https://github.com/fernandoirun/cybersecurity-home-lab/blob/main/README.es.md)**. Trabajo de clase de ASIR: una red virtual con un cortafuegos pfSense, una máquina atacante y un servidor web, y lo que hoy cambiaría.

<details>
<summary><b>En desarrollo:</b> una aplicación de gastos compartidos en la que quien no bebe no paga las copas.</summary>
<br>

Le haces una foto al ticket y lo repartes artículo por artículo: tocas una cara y esa persona ya no lo paga, y con un solo toque quien no bebe deja de pagar el alcohol. El IVA, la propina y los descuentos van según lo que ha pedido cada uno. No tiene cuentas ni anuncios, y el ticket se lee en el propio móvil. Me falta medir cuánto acierta con fotos reales.

<p>
  <img src="assets/who-doesnt-drink.png" width="32%" alt="¿Quién no bebe? Un interruptor por persona">
  <img src="assets/split-by-item.png" width="32%" alt="El ticket, producto a producto, con una cara por persona">
  <img src="assets/totals.png" width="32%" alt="Lo que le toca a cada uno, con la propina en proporción">
</p>

</details>

## Trayectoria

- **Legium**, fundador, con Daniel Alarcón. Madrid, desde 2026.
- **Kyndryl**, prácticas a jornada completa, de enero a julio de 2026. Unos cinco meses en arquitectura de seguridad Zero Trust en la nube y dos en el SOC.
- **Técnico Superior en Administración de Sistemas Informáticos en Red (ASIR)**, Madrid, 2024 a 2026. Nota media, 8,61. Proyecto final, una arquitectura de red segura: 9.
- **IT Specialist, Network Security** (Certiport, 2025). Inglés B2.

**Lo que uso en proyectos reales:** Python, FastAPI, SQLite, React y TypeScript, Claude Code, pytest, GitHub Actions, Git, Linux y Windows.

**En mis propios repositorios:** Terraform, KQL, Splunk (SPL), la API de Claude, Docker, n8n, PostgreSQL, Caddy, Prometheus y Grafana, modelos en local con Ollama.

**De Kyndryl:** Microsoft Azure, Entra ID (PIM, acceso condicional, niveles de identidad), Wiz, Cortex XDR, Microsoft Defender, clasificación con MITRE ATT&CK y redacción de incidentes.

**Aprendiendo ahora:** AZ-900 y SC-300, Docker a fondo, RAG y MCP.
