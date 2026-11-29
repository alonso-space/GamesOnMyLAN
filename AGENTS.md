# AGENTS.md

Guía para agentes de IA que trabajen en este repositorio.

## Principios

- **Seguridad primero.** El código no debe introducir vulnerabilidades ni bugs. Validar las entradas, manejar los errores y no dejar credenciales ni secretos en el código.
- **Pocos comentarios.** No comentar lo obvio. Los comentarios son para explicar el porqué de una decisión, no el qué hace cada línea.
- **Estilo consistente.** Seguir el estilo ya existente en el proyecto y las convenciones oficiales del lenguaje y de las herramientas que se usan.
- **Código entendible.** Evitar trucos, código demasiado ingenioso o "magia negra". Preferir la solución clara y directa; si hace falta algo poco evidente, explicarlo en un comentario.

## Estructura del proyecto

El servidor está en `games_on_my_lan/` (Node.js, Express 5, PostgreSQL, ES Modules). `gomlmanual/` es el manual (React + Vite) y no comparte código con el servidor.

El flujo de una petición es `routes → controllers → services → database`:

- `routes/`: solo declaran rutas y encadenan middlewares.
- `controllers/`: leen y validan la petición, llaman a los services y responden. Sin SQL.
- `services/`: lógica de negocio y consultas a la base de datos.
- `middlewares/`: autenticación, CSRF, límites de uso, subidas.
- `utils/`: funciones puras o auxiliares. Las validaciones de entrada van en `utils/validators.js`.

No saltarse capas: un controller no habla con `pool` directamente, y un service no conoce `req` ni `res`.

## Seguridad

- Toda entrada del usuario (`req.body`, `req.query`, `req.params`, archivos subidos) se trata como no confiable: comprobar su tipo (puede llegar un array u objeto, no solo un string), limpiarla y validar su largo antes de usarla.
- Consultas SQL siempre parametrizadas (`$1`, `$2`...). Nunca concatenar valores dentro del SQL.
- Las contraseñas no se guardan, registran ni loguean en claro, y no se les hace `trim`. Los hashes usan bcrypt, como el resto del código.
- **Decisión del proyecto: la contraseña mínima es de 1 carácter** (`PASSWORD_MIN_LENGTH`). Es intencional: se prioriza la comodidad al depurar y, por ahora, la calidad de la contraseña es responsabilidad de cada usuario. No subir el mínimo ni añadir reglas de complejidad por cuenta propia; si se cree que conviene, sugerirlo sin aplicarlo. El máximo de 72 bytes sí se mantiene, porque es un límite técnico de bcrypt y no una política.
- Los secretos y la configuración viven en `.env`, que nunca se sube al repositorio. Si se añade una variable, documentarla en `.env.example` y en la tabla del `README.md`.
- No debilitar lo que ya protege la app: CSRF, rate limiting, cookies de sesión estrictas, regeneración de sesión al iniciar sesión, y los juegos servidos desde un origen separado.
- Al tocar la subida o extracción de archivos, mantener las validaciones existentes (rutas, tipos, tamaños) y comprobar que la entrada no pueda escribir fuera de su carpeta.
- Los mensajes de error al usuario no deben revelar detalles internos (stack traces, consultas, rutas del servidor). El detalle va al log del servidor.
- Permisos con el mínimo privilegio: comprobar el rol en el servidor, nunca confiar en que la interfaz oculte un botón.

## Estilo y convenciones

- Identificadores en inglés (`usersService`, `isValidId`); comentarios y mensajes para el usuario en español.
- Prettier y ESLint son la fuente de verdad del formato (comillas simples, punto y coma, 100 columnas, 2 espacios, `trailingComma: all`). No discutir el formato a mano: ejecutar `npm run format`.
- ES Modules (`import`/`export`). Nombres de archivo en camelCase, como los existentes.
- Funciones pequeñas con un solo propósito, nombres que digan qué hacen y retornos tempranos en vez de `if` anidados.
- Esquema de base de datos: los cambios van en `src/database/schema.sql` y deben poder ejecutarse más de una vez sin romper (`IF NOT EXISTS`, `ADD COLUMN IF NOT EXISTS`).

## Dependencias

Antes de añadir una dependencia, comprobar que la plataforma o las ya instaladas no resuelven el problema. Si se añade una, justificar para qué sirve. No actualizar versiones ni editar `package-lock.json` a mano si no es parte de la tarea.

## Pruebas y verificación

Desde `games_on_my_lan/`:

```bash
npm test              # Vitest, una pasada
npm run lint          # ESLint
npm run format:check  # Prettier, solo comprueba
```

- Una tarea no está terminada hasta que `lint`, `format:check` y `test` pasan.
- La lógica nueva (validaciones, permisos, servicios) lleva su test en `tests/`, siguiendo la estructura de las pruebas existentes. Los casos de borde importan: vacío, tipo incorrecto, límites.
- Arreglar un bug incluye un test que lo habría detectado.

## Cómo trabajar

- Hacer cambios pequeños y enfocados en lo que se pidió. Si se detecta otro problema por el camino, avisarlo en vez de arreglarlo sin decirlo.
- Si algo pedido es inseguro o una mala práctica, decirlo y proponer la alternativa antes de implementarlo.
- Si no se está seguro de cómo funciona algo, leer el código o preguntar; no inventar.
- No tocar `LICENSE` ni `.github/workflows/` sin que se pida expresamente.
- Mantener `README.md` al día cuando cambie el comportamiento visible o la configuración.
