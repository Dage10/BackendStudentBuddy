# Student Buddy — Backend

[English](README.md) · **Español**

API REST de **Student Buddy**, una app móvil de estudio: pegas un tema, Gemini te devuelve una explicación sencilla y un quiz de 5 preguntas tipo test, y la app guarda tu historial y tus resultados por usuario. Está hecha con NestJS y Neon Postgres, con la seguridad como requisito de partida.

- API en producción: <https://backendstudentbuddy.onrender.com/health> (nivel gratuito: la primera petición tras un rato sin uso puede tardar)
- App móvil: [FrontendStudentBuddy](https://github.com/Dage10/FrontendStudentBuddy)

## Descargar APK
Prueba Student Buddy en tu dispositivo Android:
[Descargar APK](https://drive.google.com/drive/folders/1diT5K60Yppi5LTLNGEF3HpW372JCMUoz?usp=sharing)

## Capturas de pantalla

<p align="center">
  <a href="screenshots/landing.jpg"><img src="screenshots/landing.jpg" width="160" alt="Landing screen"></a>
  <a href="screenshots/Home.jpg"><img src="screenshots/Home.jpg" width="160" alt="Home screen"></a>
  <a href="screenshots/SignIn.jpg"><img src="screenshots/SignIn.jpg" width="160" alt="Sign-in screen"></a>
  <a href="screenshots/SignIn_Error.jpg"><img src="screenshots/SignIn_Error.jpg" width="160" alt="Sign-in error"></a><br>
  <a href="screenshots/SignUp.jpg"><img src="screenshots/SignUp.jpg" width="160" alt="Sign-up screen"></a>
  <a href="screenshots/SignUp_Error.jpg"><img src="screenshots/SignUp_Error.jpg" width="160" alt="Sign-up error"></a>
  <a href="screenshots/Study.jpg"><img src="screenshots/Study.jpg" width="160" alt="Study screen"></a>
  <a href="screenshots/History.jpg"><img src="screenshots/History.jpg" width="160" alt="History screen"></a><br>
  <a href="screenshots/History_No_Sessions.jpg"><img src="screenshots/History_No_Sessions.jpg" width="160" alt="Empty history"></a>
  <a href="screenshots/HistoryDetail.jpg"><img src="screenshots/HistoryDetail.jpg" width="160" alt="History detail"></a>
  <a href="screenshots/History_Detail_Completed_Quiz.jpg"><img src="screenshots/History_Detail_Completed_Quiz.jpg" width="160" alt="Completed quiz detail"></a>
  <a href="screenshots/History_Finished_Quiz.jpg"><img src="screenshots/History_Finished_Quiz.jpg" width="160" alt="Finished quiz"></a><br>
  <a href="screenshots/Quiz_Correct_Answer.jpg"><img src="screenshots/Quiz_Correct_Answer.jpg" width="160" alt="Correct answer"></a>
  <a href="screenshots/Quiz_Wrong_Answer.jpg"><img src="screenshots/Quiz_Wrong_Answer.jpg" width="160" alt="Wrong answer"></a>
  <a href="screenshots/QuizResult.jpg"><img src="screenshots/QuizResult.jpg" width="160" alt="Quiz result"></a>
  <a href="screenshots/DeleteAccount.jpg"><img src="screenshots/DeleteAccount.jpg" width="160" alt="Delete account"></a><br>
  <a href="screenshots/DeleteAccount_Incorrect_password.jpg"><img src="screenshots/DeleteAccount_Incorrect_password.jpg" width="160" alt="Incorrect password while deleting account"></a>
</p>

## Funcionalidades

- Registro e inicio de sesión con contraseñas hasheadas con argon2id y JWT firmados (caducan a los 7 días).
- Sesiones de estudio: el tema se envía a Gemini, que devuelve una explicación y un quiz que se validan con un esquema estricto antes de guardar nada.
- Endpoints de quiz que nunca revelan la respuesta correcta antes de contestar; cada pregunta se contesta una sola vez.
- Historial por usuario con notas y borrado completo de la cuenta (usuario, sesiones y preguntas).
- Límites de frecuencia y de tamaño, cabeceras de seguridad y registro de eventos de seguridad.

## Stack

| Área | Elección |
|---|---|
| Framework | NestJS 12 sobre Express, TypeScript, ESM |
| Base de datos | Neon (PostgreSQL) con `pg` (pool de conexiones, solo consultas parametrizadas) |
| Validación | Zod con `StandardSchemaValidationPipe` |
| Autenticación | `argon2` (argon2id) y `jsonwebtoken` (HS256) |
| IA | `@google/genai` (Gemini) con salida JSON estructurada |
| Endurecimiento | `helmet`, `@nestjs/throttler` |
| Tests | Vitest y Supertest (extremo a extremo), con Gemini simulado |
| Alojamiento | Render |

## Arquitectura

```
 App móvil (Expo)
      │  HTTPS
      ▼
 API NestJS ── ThrottlerGuard → AuthGuard → validación Zod → servicios
      │                                           │
      ▼                                           ▼
 Neon Postgres                              API de Gemini
 users · sessions · quiz_results
```

```
src/
├── app.module.ts          módulo raíz (config, throttler, filtro global)
├── app.setup.ts           configureApp(): helmet, límite de cuerpo, trust proxy, validación
├── main.ts                arranque y timeouts HTTP
├── auth/                  registro, login, borrar cuenta, AuthGuard
├── study/                 crear sesión (Gemini), historial, detalle de sesión
├── quiz/                  consultar preguntas, contestar una pregunta
├── database/              envoltorio del Pool de pg (consultas parametrizadas)
├── health/                GET /health
└── common/                filtro de registro de seguridad
test/                      tests extremo a extremo y simulación de Gemini
```

## Primeros pasos

### Requisitos

- Node.js (LTS actual) y npm
- Un proyecto en [Neon](https://neon.com) (usa una **base de datos aparte para los tests**)
- Una clave de la API de Gemini de [Google AI Studio](https://aistudio.google.com)

### Instalar y ejecutar

Crea un archivo local `.env` en la carpeta del backend con los valores indicados abajo. Antes de iniciar la API, asegúrate de que tu base de datos de Neon ya tenga las tablas `users`, `sessions` y `quiz_results`; este repositorio no incluye archivos SQL ni migraciones.

```bash
npm ci
npm run start:dev        # modo watch, http://localhost:3001
```

### Variables de entorno

Los secretos van en `.env`, que está en `.gitignore`. No lo subas nunca.

| Variable | Obligatoria | Descripción |
|---|---|---|
| `DATABASE_URL` | Sí | Cadena de conexión de Neon |
| `JWT_SECRET` | Sí | Mínimo 32 caracteres. Genera uno con `openssl rand -base64 48` |
| `GEMINI_API_KEY` | Sí | Clave de la API de Gemini (solo en el backend) |
| `GEMINI_MODEL` | Sí | Nombre del modelo de Gemini, para cambiarlo sin tocar código |
| `PORT` | No | Puerto de escucha (por defecto `3001`) |
| `TRUST_PROXY` | No | Número de proxies delante de la app. `3` en Render (Cloudflare y el balanceador de Render). Sin definir en local |

## Tests

```bash
npm run test:e2e
```

- Crea `.env.test` (en `.gitignore`) con las mismas variables que `.env`, una **base de datos de pruebas** (nunca la de producción) y `TRUST_PROXY=1`.
- Los tests usan usuarios llamados `t_*` y los borran al terminar.
- Gemini está simulado: ningún test llama a la API real.
- Los tests cubren autenticación, aislamiento entre usuarios, secreto de las respuestas del quiz, validación, límites de frecuencia, respuestas inválidas de la IA y borrado de cuenta.

## API

| Método y ruta | Auth | Descripción |
|---|---|---|
| `GET /health` | No | Comprobación de que el servicio está vivo |
| `POST /auth/register` | No | Crea una cuenta. Devuelve solo `id` y `username` |
| `POST /auth/login` | No | Devuelve `{ accessToken }` |
| `DELETE /auth/me` | Sí | Borra la cuenta y todos sus datos. Cuerpo: `{ password }` |
| `POST /study` | Sí | Crea una sesión con `{ topic }`. Devuelve `sessionId`, `explanation` y las preguntas sin respuestas |
| `GET /study` | Sí | Tus 50 sesiones más recientes con nota |
| `GET /study/:id` | Sí | Una de tus sesiones con su explicación |
| `GET /quiz/:sessionId` | Sí | Preguntas de una sesión. La respuesta correcta solo aparece tras contestar |
| `POST /quiz/:sessionId/answer` | Sí | Cuerpo: `{ questionId, answer }`. Devuelve `{ isCorrect, correctAnswer }` |

Las rutas con autenticación esperan `Authorization: Bearer <accessToken>`. Los errores son genéricos a propósito (`400 Invalid Input`, `401`, `403`, `404`, `409`, `429`, `502`).

## Seguridad

- **Contraseñas:** argon2id; ninguna respuesta contiene el hash. El login da el mismo `401` con contraseña incorrecta y con usuario inexistente, y un hash falso mantiene un tiempo de respuesta parecido.
- **Tokens:** HS256 con lista de algoritmos permitidos, caducidad de 7 días y secreto de al menos 32 caracteres.
- **Propiedad de los datos:** el acceso al quiz comprueba que la sesión pertenece al usuario autenticado antes de devolver preguntas o aceptar respuestas. La actualización solo afecta a esa pregunta verificada que aún no se había contestado.
- **Entrada:** esquemas Zod estrictos (se rechazan campos desconocidos), límite JSON de 16 kb y SQL siempre parametrizado.
- **La salida de la IA no es fiable:** la respuesta de Gemini se valida con un esquema antes de guardarse, y el texto del usuario se delimita como material de estudio, no como instrucciones.
- **Límites:** 30 peticiones por minuto en global, 10 en `/auth` y 5 en `POST /study`, por IP. Timeouts del servidor para cabeceras y petición.
- **Cabeceras y logs:** `helmet`; los logs de seguridad registran solo `401`, `403` y `429` con método y ruta, nunca cuerpos, cabeceras ni tokens.
- **Cadena de suministro:** lockfile, `npm ci`, 0 vulnerabilidades en las dependencias de producción y 2 avisos de severidad baja en herramientas de desarrollo de Nest CLI.

## Privacidad y tus datos

| Dato | Dónde | A quién se envía | Borrado |
|---|---|---|---|
| Usuario y email | Neon | A nadie | `DELETE /auth/me` |
| Contraseña | Neon, como hash argon2id | A nadie | `DELETE /auth/me` |
| Temas, explicaciones y respuestas del quiz | Neon | **A Google (Gemini)**: el texto del tema | `DELETE /auth/me` (en cascada) |

En el nivel gratuito de Gemini, Google puede usar el texto enviado para mejorar sus productos. La app avisa al usuario antes de enviar texto. La API usa `store: false` en las peticiones. Las direcciones IP no se guardan: se usan en memoria para los límites de frecuencia.

## Despliegue

Desplegado en Render con las variables anteriores en su panel (`TRUST_PROXY=3`). Comprueba `/health` tras cada despliegue.

## Limitaciones conocidas

- Un token no se puede revocar antes de que caduque (7 días), tampoco tras borrar la cuenta.
- Los límites de frecuencia son por IP y se guardan en memoria, lo que vale para una sola instancia.
- El registro revela que un usuario o email ya existe (`409`).
- El contenido de la IA no se modera, y todos los fallos de Gemini devuelven `502`.
- Fuera de alcance: refresh tokens, verificación de email, recuperar contraseña y MFA.

## Licencia

Este proyecto está bajo la [Licencia MIT](LICENSE).
