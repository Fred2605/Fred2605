## Hola, soy Fredy Huatay Guerrero

Ingeniero de Sistemas (Universidad Señor de Sipán), en Chiclayo, Perú. Hago desarrollo web y aplico visión por computadora a la conservación en el Área de Conservación Privada Chaparrí, donde trabajé como guía entre 2021 y 2023.

### Proyectos destacados

| Proyecto | Qué es | Tecnologías |
|---|---|---|
| **ACOTURCH** · [ver demo](https://acoturch-web.vercel.app) | Sitio web de turismo comunitario en Chaparrí: recorridos con paradas reales, reservas de visitas guiadas con varios guías por turno y un panel para administrarlas. En español e inglés. | Next.js 15, React 19, TypeScript, Tailwind, Supabase |
| **[Almacén y facturación](https://github.com/Fred2605/almacen-facturacion)** · [ver demo](https://almacen-facturacion-demo.onrender.com) | Inventario con kárdex, boletas y facturas con numeración correlativa, comprobantes en PDF y roles de administrador y vendedor. 62 pruebas automáticas. | Java 21, Spring Boot 4, Spring Security, JPA, Thymeleaf |
| **[Monitoreo del oso de anteojos](https://github.com/Fred2605/monitoreo-oso-de-anteojos)** · [sistema en línea](https://osos.observer) | Sistema web en producción que encuentra osos de anteojos en las fotos y videos de las cámaras trampa de Chaparrí y reconoce a cada oso por las manchas de su cara. 94,1 % de nombres correctos, 186 pruebas automáticas y despliegue automático. | Python, PyTorch, YOLOv11, FastAPI, Docker, GitHub Actions |
| **[Clasificador de fototrampeo](https://github.com/Fred2605/clasificador-fototrampeo)** | Encuentra a los animales en fotos de cámaras trampa y dice la especie entre 18 grupos de fauna del bosque tropical (sajino, huangana, sachavaca, tigrillo…). Entrenado con datos abiertos y medido en cámaras que nunca vio: el 82 % de los animales sale con nombre y de esos acierta el 93 %. | Python, PyTorch, timm, MegaDetector, Gradio |
| **[Plataforma de fototrampeo](https://github.com/Fred2605/plataforma-fototrampeo)** | Aplicación web para llevar una campaña de cámaras trampa de principio a fin: el modelo del clasificador identifica la fauna en segundo plano, el equipo revisa solo las fotos dudosas y la plataforma calcula los indicadores ecológicos (abundancia relativa, ocupación, patrones de actividad) y exporta los datos en Camtrap DP, el estándar que acepta GBIF. 138 pruebas automáticas, con SQLite y con PostgreSQL. | Python, FastAPI, PostgreSQL, React, TypeScript, Docker, GitHub Actions |
| **[Algarrobal](https://github.com/Fred2605/algarrobal)** · [ver demo](https://fred2605.github.io/algarrobal/) | App web instalable para monitorear algarrobos en el bosque seco: registro de campo sin señal que se sincroniza al volver la conexión, análisis de crecimiento por zona con ANOVA y correlaciones, y cuentas que un administrador aprueba, con permisos por rol protegidos en la base de datos. 79 pruebas automáticas. | JavaScript, PWA, IndexedDB, Supabase, PostgreSQL + PostGIS |
| **[jsonparser](https://github.com/Fred2605/jsonparser)** | Analizador de JSON escrito desde cero, sin la biblioteca estándar: errores con línea y columna, comando de terminal y fuzzing que lo compara con `encoding/json`. | Go |

El código de ACOTURCH y del sistema de monitoreo es privado; puedo mostrarlo en una entrevista. Del sistema de monitoreo hay un [caso de estudio](https://github.com/Fred2605/monitoreo-oso-de-anteojos) con capturas y diagramas; el sistema en línea solo admite las cuentas del equipo de la reserva.

### Más proyectos

Empezaron como trabajos de la universidad y los rehice con pruebas automáticas, Docker e integración continua.

- **[Denuncias con microservicios](https://github.com/Fred2605/denuncias-microservicios)**: API de denuncias ciudadanas con gateway, registro de servicios (Eureka) y un servicio con MySQL, todo levantado con Docker Compose. Java 21, Spring Boot 4, Spring Cloud.
- **[Denuncias en PHP con MVC](https://github.com/Fred2605/denuncias-php-mvc)**: sistema web de denuncias con un MVC propio, sin framework. Corregí los problemas de seguridad de la primera versión (XSS, CSRF, rutas abiertas) y le agregué 31 pruebas. PHP 8, PDO, MySQL.

### Herramientas

Java · Spring Boot · TypeScript · React · Next.js · Python · FastAPI · PyTorch · Go · PHP · PostgreSQL · MySQL · Docker · GitHub Actions
