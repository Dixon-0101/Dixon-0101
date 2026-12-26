# Dixon Zambrano

Desarrollador backend y automatización. Estudio Ingeniería en Sistemas (7.º semestre) y vivo en Venezuela.

Construyo servicios que corren solos: APIs con pruebas, recolectores que guardan datos 24/7 y bots que atienden a un negocio por WhatsApp o Telegram. Trabajo sobre todo con Python, TypeScript/Node.js, PostgreSQL y Docker.

**Portafolio:** [me.deprecadoporia.com](https://me.deprecadoporia.com) · [LinkedIn](https://www.linkedin.com/in/dixon-zambrano-39a7922bb) · [Email](mailto:dixon.zambrano.dev@gmail.com)

<a href="https://me.deprecadoporia.com">
  <img src="assets/portfolio.jpg" alt="Portafolio de Dixon Zambrano" width="100%">
</a>

## Proyectos

### [rates-api](https://github.com/Dixon-0101/rates-api) — la tasa del BCV con fecha valor

Lee la página pública del BCV cada 15 minutos y expone tasa vigente, historial y conversión entre monedas. La parte difícil era la regla de fecha valor: la tasa anunciada para el día siguiente queda guardada, pero separada, hasta que rige. FastAPI + PostgreSQL + Docker, con tokens por cliente y 55 pruebas unitarias y de API.

### [affinage](https://github.com/Dixon-0101/affinage) — el mercado P2P de Binance, medido

Recolector 24/7 del order book público (USDT/VES) por banco, pestaña y tramo de monto, que calcula cuánto inventario se consume entre sondeos. Como los datos crudos pesan, cada día vencido se archiva a `.csv.gz` verificando filas, tamaño y sha256 antes de borrarse. Python + PostgreSQL + Docker.

### [llm-whatsapp-bot-assistant](https://github.com/Dixon-0101/llm-whatsapp-bot-assistant) — un comercio atendido por bot

Cuenta corriente de clientes, catálogo con inventario, recordatorios y notas de voz. Los comandos fijos funcionan sin LLM; la IA con tool calling se suma como capa opcional, para que el negocio no dependa de un modelo para lo básico. TypeScript + Baileys + PostgreSQL.

### [desveless-telegram-bot](https://github.com/Dixon-0101/desveless-telegram-bot) — transcripción de audio y video

Transcribe notas de voz, audios, videos y enlaces de TikTok o YouTube; separa hablantes y resume con IA. Dos proveedores (Groq y AssemblyAI) detrás de la misma interfaz, configurables en caliente. Python + Pyrogram + MongoDB + Docker.

## Servicios

¿Necesitás algo de esto para tu negocio o proyecto? Trabajo con comercios y profesionales independientes:

- [Automatización de WhatsApp para comercios](https://me.deprecadoporia.com/servicios/automatizacion-whatsapp)
- [APIs y backend a medida](https://me.deprecadoporia.com/servicios/apis-backend)
- [Webs para profesionales independientes](https://me.deprecadoporia.com/servicios/web-para-profesionales)

## Herramientas

- **Backend:** Python, TypeScript/Node.js, Java, PHP; FastAPI, Flask, NestJS, Spring Boot.
- **Datos:** PostgreSQL, SQL Server (T-SQL), MySQL, pandas.
- **Infraestructura y automatización:** Docker, Linux, nginx, Playwright, Appium.
- **Móvil:** Flutter, Dart (un proyecto pequeño para probar la herramienta).
- **LLM:** APIs compatibles con OpenAI, tool calling, MCP.

## Contacto

¿Buscás a alguien para backend, datos o automatización? Escribime:

- Email: [dixon.zambrano.dev@gmail.com](mailto:dixon.zambrano.dev@gmail.com)
- LinkedIn: [in/dixon-zambrano-39a7922bb](https://www.linkedin.com/in/dixon-zambrano-39a7922bb)
