# Dixon Zambrano

Desarrollador backend y automatización. Estudio Ingeniería en Sistemas (7.º semestre) y vivo en Venezuela.

Construyo APIs, recolectores de datos y bots que tienen que seguir funcionando sin que nadie los mire. Trabajo sobre todo con Python, TypeScript/Node.js, PostgreSQL y Docker.

## Recorrido de lectura

Los cuatro proyectos están ordenados de más chico a más grande. Cada parada dice qué resuelve, qué archivo abrir primero y cuánto tiempo lleva. Si tenés diez minutos, con el 1 y el 2 alcanza para ver cómo trabajo.

### 1. [rates-api](https://github.com/Dixon-0101/rates-api) — la API más chica, para empezar · 5 min

Expone la tasa oficial del BCV con fecha valor, historial incremental y conversión entre USD, VES y EUR. Lee la página pública del BCV cada 15 minutos y guarda lo que encuentra en PostgreSQL.

Para mirar:
- [README](https://github.com/Dixon-0101/rates-api#readme) y [compose.yaml](https://github.com/Dixon-0101/rates-api/blob/production/compose.yaml): cómo levantarla entera con Docker.
- [value_date_rule.py](https://github.com/Dixon-0101/rates-api/blob/production/src/rates_api/domain/value_date_rule.py): la regla que más me gustó resolver — una tasa rige desde su fecha valor, y la que el BCV anuncia para el día siguiente queda guardada pero separada hasta que rige.
- [api_tokens.py](https://github.com/Dixon-0101/rates-api/blob/production/src/rates_api/api/api_tokens.py): autenticación con un token por cliente y comparación en tiempo constante.
- [tests](https://github.com/Dixon-0101/rates-api/tree/production/tests): 55 pruebas unitarias y de API; 6 de integración contra un PostgreSQL descartable.

Python · FastAPI · PostgreSQL · Docker

### 2. [affinage](https://github.com/Dixon-0101/affinage) — datos que se mueven mientras nadie mira · 10 min

Recolector 24/7 del order book público de Binance P2P (USDT/VES). Consulta por banco, pestaña y tramo de monto, y además de guardar precios calcula cuánto inventario se consume entre dos sondeos.

Para mirar:
- [README](https://github.com/Dixon-0101/affinage#readme): el modelo de datos (`market_ticks`, `ad_snapshots`, `ad_velocity`) y cómo se interpreta la velocidad.
- [collector.py](https://github.com/Dixon-0101/affinage/blob/production/affinage/collector.py) y [repository.py](https://github.com/Dixon-0101/affinage/blob/production/affinage/repository.py): el sondeo y lo que se guarda en cada pasada.
- [archiver.py](https://github.com/Dixon-0101/affinage/blob/production/affinage/archiver.py): antes de borrar un día vencido lo exporta a `.csv.gz` y verifica filas, tamaño y sha256.
- [sql/](https://github.com/Dixon-0101/affinage/tree/production/sql): consultas agregadas de ejemplo (velocidad por tramo, patrones por día y hora).

Python · PostgreSQL · Docker

### 3. [llm-whatsapp-bot-assistant](https://github.com/Dixon-0101/llm-whatsapp-bot-assistant) — un bot que atiende un comercio real · 15 min

Asistente de WhatsApp para pequeños comercios: cuenta corriente de clientes, catálogo con inventario, recordatorios, notas de voz y comprensión de lenguaje natural con LLM y tool calling.

Para mirar:
- [README](https://github.com/Dixon-0101/llm-whatsapp-bot-assistant#readme): qué hace y cómo se configura para cualquier negocio (nombre, moneda, métodos de pago, catálogo).
- [migrations/](https://github.com/Dixon-0101/llm-whatsapp-bot-assistant/tree/production/migrations): 13 migraciones; el historial de ventas, abonos y deudas es el corazón del sistema.
- [src/application/agent/](https://github.com/Dixon-0101/llm-whatsapp-bot-assistant/tree/production/src/application/agent): el agente y sus herramientas. Los comandos fijos funcionan sin LLM; la IA se suma como capa opcional.
- [tests/](https://github.com/Dixon-0101/llm-whatsapp-bot-assistant/tree/production/tests): pruebas unitarias y de integración.

TypeScript/Node.js · Baileys · PostgreSQL · Docker · LLM

### 4. [desveless-telegram-bot](https://github.com/Dixon-0101/desveless-telegram-bot) — audio, transcripción y hablantes · 10 min

Bot de Telegram que recibe notas de voz, audios, videos y enlaces, los transcribe y resume. Pensado para reuniones y contenido largo compartido por chat.

Para mirar:
- [README](https://github.com/Dixon-0101/desveless-telegram-bot#readme): características y configuración.
- [chunker.py](https://github.com/Dixon-0101/desveless-telegram-bot/blob/production/bot/services/chunker.py): cómo parte audios largos en fragmentos manejables.
- [diarizer.py](https://github.com/Dixon-0101/desveless-telegram-bot/blob/production/bot/services/diarizer.py): separación de hablantes por características de voz.
- [transcriber/](https://github.com/Dixon-0101/desveless-telegram-bot/tree/production/bot/services/transcriber): dos proveedores (Groq y AssemblyAI) detrás de la misma interfaz, configurables en caliente.

Python · Pyrogram (MTProto) · Groq · AssemblyAI · MongoDB · Docker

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
