# Dixon Zambrano

Desarrollador backend y automatización. Trabajo como DBA / programador SQL Server en **Atlasoft System** y estudio Ingeniería en Sistemas (7.º semestre). Vivo en Venezuela y trabajo en remoto.

Construyo APIs, recolectores de datos y bots que tienen que seguir funcionando sin que nadie los mire. Python, TypeScript/Node.js, PostgreSQL y Docker son las herramientas con las que más trabajo.

## Proyectos

### [rates-api](https://github.com/Dixon-0101/rates-api)

API de la tasa oficial del BCV. Lee la página pública del BCV cada 15 minutos, aplica la regla de fecha valor (la tasa anunciada para el día siguiente queda separada hasta que rige) y expone tasa actual, historial incremental y conversión entre monedas. FastAPI, PostgreSQL, tokens por cliente y pruebas de integración.

### [affinage](https://github.com/Dixon-0101/affinage)

Recolector 24/7 del order book público de Binance P2P (USDT/VES) por banco, pestaña y tramo de monto. Calcula cuánto inventario se consume entre sondeos, guarda ticks y anuncios en PostgreSQL y archiva cada día a `.csv.gz` con verificación de filas y sha256 antes de purgar. Python, PostgreSQL, Docker.

### [desveless-telegram-bot](https://github.com/Dixon-0101/desveless-telegram-bot)

Bot de Telegram para transcribir y resumir audios, videos y enlaces. Descarga archivos grandes por MTProto (Pyrogram), transcribe con Groq/AssemblyAI, separa hablantes y resume transcripciones largas por fragmentos. Python, MongoDB, Docker.

### [llm-whatsapp-bot-assistant](https://github.com/Dixon-0101/llm-whatsapp-bot-assistant)

Asistente de WhatsApp para pequeños comercios: cuenta corriente de clientes, catálogo con inventario, recordatorios, notas de voz y comprensión de lenguaje natural con LLM y tool calling. TypeScript/Node.js, Baileys, PostgreSQL.

## Herramientas

- **Backend:** Python, TypeScript/Node.js, FastAPI, NestJS, Java/Spring Boot, PHP.
- **Datos:** PostgreSQL, SQL Server (T-SQL), MySQL, pandas.
- **Infraestructura:** Docker, Linux, nginx, SSH, Git.
- **Automatización:** Playwright, Selenium, Appium, web scraping.
- **LLM:** APIs compatibles con OpenAI, tool calling, MCP.

## Contacto

- Email: [dixon.zambrano.dev@gmail.com](mailto:dixon.zambrano.dev@gmail.com)
- LinkedIn: [in/dixon-zambrano-39a7922bb](https://www.linkedin.com/in/dixon-zambrano-39a7922bb)

Escribime si te interesa algún proyecto o si buscás a alguien para backend o automatización.
