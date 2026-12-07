# Mi Tienda · Plataforma para locales al paso y minimarkets rurales

![Estado](https://img.shields.io/badge/Estado-WIP%20%7C%20En%20desarrollo-D97706?style=for-the-badge)

> [!WARNING]
> **Proyecto en desarrollo (Work in Progress — WIP):** prototipo experimental en construcción activa, aún no apto para uso en producción. Algunas funcionalidades, migraciones y flujos de sincronización están sujetos a cambios o refactorización.

Control de **insumos, almuerzos, encargos, fiados, caja y ganancias** para locales de carretera y
minimarkets rurales, con **funcionamiento sin internet** y sincronización automática.

- **Backend multitenant** (FastAPI + PostgreSQL): cada local está aislado; roles superadmin, dueño y vendedor.
- **App Android y escritorio** (Kotlin Multiplatform + Compose): la venta sigue funcionando sin señal.
- **Métricas reales** por día, semana, mes y trimestre, con calendario de la zona horaria del local.

![CI](actions/workflows/ci.yml/badge.svg)

---

## 1. Arquitectura

```mermaid
flowchart LR
    subgraph Equipo["Celular o PC del local"]
        UI["UI Compose\n(venta, encargos, inventario, métricas…)"]
        FA["TiendaApp\n(fachada de negocio)"]
        COLA[("Outbox SQLite\nventas pendientes\nclient_uuid + local_id + usuario_id")]
        SES[("Sesión segura\nKeystore / archivo 600")]
        UI --> FA
        FA --> COLA
        FA --> SES
    end

    subgraph Nube["Servidor (DBaaS)"]
        API["API FastAPI\nJWT · roles · SSE\nidempotencia por client_uuid"]
        DB[("PostgreSQL\nlocales · usuarios · ventas · insumos…\nFKs compuestas (local_id, id)")]
        API --> DB
    end

    COLA -- "HTTPS + Bearer\nsolo la sesión activa" --> API
    API -- "eventos SSE del propio local" --> UI
```

**Decisiones clave**

| Tema | Decisión |
|---|---|
| Multitenancy | `local_id` sale **siempre del token JWT**, nunca del body. Llaves foráneas compuestas `(local_id, id)` impiden referencias cruzadas incluso con SQL directo. |
| Sin internet | Cada venta se guarda en el celular con un `client_uuid` antes de enviarse. Reintentos idempotentes: nunca se duplica ni se descuenta dos veces. |
| Aislamiento offline | Cada operación queda ligada al `local_id` y `usuario_id` de la sesión que la creó. Otra cuenta en el mismo equipo **no** la envía. |
| Dinero | Montos como texto decimal (`"1794867.80"`) en la API y centavos `Long` en la app. Nunca `Float` ni `Double`. |
| Histórico | Cada ítem vendido guarda precio y costo del momento. Cambiar precios o recetas no altera meses anteriores. |
| Concurrencia | Descuento de porciones e insumos con `UPDATE … WHERE disponible >= cantidad`: sin sobreventa ni stock negativo. |
| Tiempo real | Eventos SSE por local (sin consultas en bucle a la base). |

## 2. Estructura del repositorio

```
app/                  Backend FastAPI (routers, servicios, seguridad, migrador)
migraciones/          Esquema SQL versionado: 001 … 004
scripts/seed_demo.py  Datos demo: 2 locales y 90 días de historia
tests/                Batería pytest (97 pruebas: aislamiento, permisos, idempotencia, métricas…)
app_kmp/              App Kotlin Multiplatform
  shared/             Lógica compartida: dominio, red, outbox, sincronización (commonMain)
  app/                UI Compose (Android y escritorio)
  branding/logo.svg   Logo de la app
app_tienda/           App Flutter anterior (en retiro, ver sección 9)
.github/workflows/ci.yml   Integración continua
```

## 3. Puesta en marcha local

Requisitos: Python 3.11+, PostgreSQL 15+ (o `docker compose up -d`), JDK 17 y Android SDK 35 para la app.

```bash
# Backend
python3 -m venv .venv && .venv/bin/pip install -r requirements-dev.txt
cp .env.example .env                       # ajuste DATABASE_URL y JWT_SECRET
export $(grep -v '^#' .env | xargs)
.venv/bin/python -m app.migrador           # aplica migraciones versionadas (idempotente)
.venv/bin/python -m scripts.seed_demo --reset   # SOLO desarrollo: datos demo
.venv/bin/uvicorn app.main:crear_app --factory --port 8000
# Documentación interactiva: http://localhost:8000/docs
```

Cuentas demo (solo desarrollo): `dueno@elcruce.demo`, `vendedor@elcruce.demo`, `dueno@losrobles.demo`. Clave: `demo-clave-2025`.

```bash
# App (Android o escritorio)
cd app_kmp
./gradlew :app:run                          # escritorio
./gradlew :app:assembleDebug                # APK en app/build/outputs/apk/debug/
```
En el emulador de Android use `http://10.0.2.2:8000` como servidor (localhost apunta al emulador).

## 4. Pruebas

```bash
# Backend (requiere PostgreSQL con una base tienda_test)
TEST_DATABASE_URL=postgresql://tienda:tienda@localhost:5432/tienda_test .venv/bin/pytest

# App: lógica compartida + integración con el backend
python -m scripts.seed_demo --reset         # la integración consume stock del demo: recargar antes
BACKEND_URL=http://localhost:8000 ./gradlew :shared:jvmTest
```

Sin `BACKEND_URL` activo, las pruebas de integración se **omiten** (aparecen como *skipped*), no pasan en falso.

CI (`.github/workflows/ci.yml`) ejecuta ambas baterías en cada push y pull request.

## 5. Despliegue en DBaaS (Neon o Supabase)

El backend no tiene estado propio: todo está en PostgreSQL. Pasos:

1. **Crear la base.** En Neon (o Supabase) cree un proyecto y copie la cadena de conexión.
   Use **conexión directa o de sesión** (no el pooler de transacciones de Supabase en puerto 6543:
   psycopg usa sentencias preparadas y no funcionan con ese modo).
   Formato: `postgresql://USUARIO:CLAVE@HOST/BASE?sslmode=require`.
2. **Variables de entorno** en el servicio que aloja la API (Render, Railway, Fly.io, VPS…):
   ```
   DATABASE_URL=postgresql://...?sslmode=require
   JWT_SECRET=<32+ caracteres aleatorios, p. ej. python -c "import secrets;print(secrets.token_urlsafe(48))">
   JWT_MINUTOS=60
   POOL_MIN=1
   POOL_MAX=5
   ENTORNO=produccion          # activa validaciones estrictas, oculta /docs y bloquea el seed demo
   CONFIAR_PROXY=1             # solo detrás de un proxy HTTPS de confianza (lee X-Forwarded-*)
   JWT_SECRETS_ANTERIORES=...  # opcional: claves previas para rotar sin cerrar sesiones abiertas
   ```
   Al arrancar en `ENTORNO=produccion` la API se niega a iniciar si el `JWT_SECRET` es débil o de ejemplo,
   si `DATABASE_URL` no usa `sslmode=require`, o si `JWT_MINUTOS` supera 480.
3. **Migrar** (una vez por versión): `python -m app.migrador`. Es idempotente y no borra datos.
4. **Arrancar la API:** `uvicorn app.main:crear_app --factory --host 0.0.0.0 --port $PORT`.
5. **Crear el superadmin:** `python -m app.cli crear-superadmin correo@dominio.cl` (pide la clave en consola).
6. **Dar de alta un local** con la API (`POST /api/admin/locales`) y su dueño (`POST /api/admin/locales/{id}/usuarios`).
7. **Verificar:** `GET /health` debe responder `{"status":"ok","base_de_datos":"ok",...}`.

Recomendaciones antes de vender: servir la API solo por **HTTPS**, rotar `JWT_SECRET` cada cierto tiempo,
y activar copias de seguridad automáticas del proveedor de base de datos.
La app Android está configurada hoy para pruebas (`usesCleartextTraffic`): en la versión comercial,
use solo HTTPS y retire esa opción.

## 6. Manual del dueño

**Primer ingreso.** Abra *Mi Tienda*, escriba la dirección del servidor que le entregó su proveedor,
su correo y su clave. El equipo recuerda la sesión: la próxima vez entra directo.

**Vender (pestaña Venta).** Toque un plato para sumarlo; con el botón **−** quita uno.
Elija el medio de pago (efectivo viene marcado) y toque **COBRAR**. Si no hay señal, la venta
queda guardada en el equipo y se envía sola cuando vuelve la conexión. La franja muestra lo que pasó.

**Encargos.** *Nuevo encargo*: nombre del cliente, minutos hasta el retiro, servir o llevar, y los platos.
En la lista, **Entregar** lo convierte en venta (una sola vez: reenviar no cobra dos veces) y **Cancelar** devuelve las porciones.

**Inventario.** Toque un insumo, elija *merma*, *salida* o *entrada* (la entrada es solo del dueño),
la cantidad y una nota. Los insumos bajo el mínimo aparecen marcados.

**Fiados.** Lista de lo que deben los clientes. Escriba el monto que pagan y toque **Cobrar**.
No se puede cobrar más que el saldo.

**Métricas.** Día, semana, mes o trimestre. *Cobrado* es lo que entró en el período;
*fiado generado* son las ventas a crédito nuevas; *cartera pendiente* es lo que le deben hoy en total.
*Ganancia neta* = ingresos − costos (insumos y mermas). El ranking le muestra qué platos dejan más.

**Caja.** Al final del día toque **Cerrar caja de hoy**. Verá el cuadre por efectivo, transferencia y tarjeta,
y el fiado pendiente. Si ya cerró ese día, se lo indicará.

**Menú del día.** Escriba cuántas porciones hay de cada plato y toque **Guardar menú de hoy**.
Los platos sin porciones no se pueden vender. **Texto para WhatsApp** arma el menú listo para copiar y pegar en su grupo o a sus clientes.

**Recetas y precios.** Toque *Editar* en un plato: cambie el precio o la cantidad de cada insumo por porción.
Más abajo ajusta el costo de cada insumo. Los cambios afectan las ventas futuras, no las pasadas.

**Exportar.** Elija las fechas (AAAA-MM-DD) y descargue ventas o movimientos en CSV. Se abre en Excel.
El archivo queda en *Descargas* (escritorio) o en la carpeta de la app (celular).

**Equipo.** Cree la cuenta de un vendedor con su correo y una clave inicial de al menos 10 caracteres.
Requiere conexión. Entréguele la clave y pídale que la cambie en su primer ingreso.

**Si algo sale mal.**
- *"Sin conexión · pendientes: N"*: sus ventas están guardadas; no hace falta hacer nada.
- *"Conflicto 409"*: el servidor ya tiene una operación distinta con ese mismo registro. No se envió de nuevo; avise al soporte.
- *"Sesión expirada"*: ingrese de nuevo. Sus operaciones pendientes siguen guardadas.
- *"N de otra sesión"*: hay operaciones de otra cuenta en este equipo. Se enviarán cuando esa persona ingrese.

**Documento.** Por defecto cada venta es *interno* (no pida nada más). Si el cliente pide boleta o factura, toque
el botón correspondiente, escriba el folio y, para factura, el RUT. **Copiar comprobante** deja el texto listo para WhatsApp.

**Vendedores.** En *Equipo* ve a sus vendedores. **Desactivar** corta su acceso al instante; **Reactivar** se lo devuelve.

## 7. Manual del vendedor

Entre con su correo. Puede **vender**, **registrar encargos**, **entregar o cancelar encargos**,
**registrar mermas y salidas**, **cobrar fiados** y **ver el menú del día** (también el texto de WhatsApp).
No ve costos, ganancias ni la caja, y no puede cargar entradas de mercadería.

## 7b. Anular una venta por error

Desde **Ventas** (solo dueño) puede anular una venta con un motivo de al menos 5 caracteres.
- La venta **no se borra**: queda marcada como anulada, con motivo, fecha y quién la anuló.
- Los insumos vuelven al stock. Las porciones del menú vuelven **solo si la venta es de hoy** (así no se inflan los cupos de hoy por corregir un día anterior).
- Se rechaza (409) si la caja de ese día ya está cerrada, si es un fiado con abonos registrados, o si viene de un encargo.
- Una venta anulada no cuenta en métricas, CSV, cartera ni cierres. Anular dos veces no devuelve stock dos veces.

## 7c. Despliegue con Docker y Render

- `Dockerfile`: imagen `python:3.11-slim`, usuario no root, sin dependencias de desarrollo, con healthcheck sobre `/health`.
  Al arrancar aplica las migraciones (idempotentes) y luego levanta uvicorn en el `PORT` que indique la plataforma.
- `render.yaml`: blueprint de Render. Los secretos no tienen valor en el archivo: `DATABASE_URL` y `JWT_SECRETS_ANTERIORES`
  se cargan en el panel, y `JWT_SECRET` lo genera Render.

```bash
docker build -t mi-tienda-api .
docker run --rm -p 8000:8000 -e DATABASE_URL=... -e JWT_SECRET=... -e ENTORNO=produccion mi-tienda-api
```

Sin Docker a mano, el mismo arranque se prueba con `sh docker/arranque.sh` (con el venv activo).

## 8. Registro tributario liviano (Etapa 1, sin integración con el SII)

Cada venta es un **comprobante interno** por defecto. Puede marcarla como **boleta** (folio opcional) o **factura**
(exige RUT válido). Las ventas sin estos campos siguen funcionando igual.

- El RUT se valida con el módulo 11 y se guarda normalizado (`12345678-5`). Se acepta `K`.
- Cada venta guarda neto e IVA (19 %) calculados en exacto a partir de su total (IVA incluido).
- El CSV de ventas incluye `tipo_documento`, `folio_documento`, `rut_cliente`, `neto` e `iva`.
- El comprobante interno trae siempre la leyenda: *"Comprobante interno — No válido como documento tributario SII"*.

Esto **no** reemplaza la emisión de documentos electrónicos. Para emitir boletas o facturas ante el SII se necesita
una integración certificada (Etapa 2, pendiente).

## 8b. Seguridad y límites conocidos

- Contraseñas con **Argon2**; tokens **JWT** con expiración; cada endpoint valida rol y estado del local.
- Un local **suspendido** deja de operar de inmediato, incluso con un token vigente.
- Las contraseñas de vendedores **no** se guardan en el equipo (el alta va en línea).
- **Límite de intentos de login:** 5 fallos por correo en 15 minutos bloquean ese correo (429 con `Retry-After`);
  50 fallos por IP también bloquean. Es **en memoria**: con varias instancias de la API hay que compartir el contador.
- **Revocación inmediata:** cada llamada revisa en la base si el usuario y el local siguen activos. Desactivar un
  vendedor corta su acceso en la siguiente llamada, aunque su token no haya vencido.
- **Rotación de clave:** `JWT_SECRET` firma los tokens nuevos; `JWT_SECRETS_ANTERIORES` solo verifica los antiguos.
- **Cabeceras:** `nosniff`, `X-Frame-Options: DENY`, `no-store` en `/api` y HSTS cuando la conexión es HTTPS.
- **Escritorio Windows:** el token se cifra con **DPAPI**: solo ese usuario de Windows, en ese equipo, puede leerlo.
  En Linux y macOS queda el respaldo de permisos de archivo (600). Keychain de macOS es pendiente.
- **Tiempo real:** el bus de eventos es en memoria: funciona con **una** instancia de la API.
  Para varias instancias hay que cambiarlo por LISTEN/NOTIFY.
- **Firma de la app:** el release se firma con un keystore que nunca va a git. Variables:
  `TIENDA_KEYSTORE_FILE`, `TIENDA_KEYSTORE_PASSWORD`, `TIENDA_KEY_ALIAS`, `TIENDA_KEY_PASSWORD`
  (o un archivo `keystore.properties` local). Sin ellas, el release sale sin firmar.
- **Instalador Windows:** `./gradlew :app:packageMsi` genera el MSI. Se construye **en Windows** (jpackage necesita WiX).

## 9. Estado del proyecto

Versión actual: **1.0.0-beta.1** (pre-release). Ver las notas de la release en GitHub.

| Fase | Contenido | Estado |
|---|---|---|
| 1 | Backend multitenant, migraciones, roles, aislamiento, pruebas | Completa |
| 2 | Operación rural, métricas por calendario, caja, CSV, seed, idempotencia estricta | Completa |
| 3 | App KMP offline-first, sesión segura, reconexión inmediata | Completa |
| 4 | Aislamiento del outbox por sesión, paridad de pantallas, venta rápida, CI y documentación | Completa |
| 5 | Gestión de vendedores, endurecimiento (429, rotación de JWT, DPAPI, firma), registro tributario liviano | Completa |
| 6 | Anulación de ventas, despliegue Docker/Render, validación visual en equipos reales | En curso |
| 7 | Despliegue real en DBaaS con HTTPS y respaldos, retiro de la app Flutter | Pendiente |

**Retiro de la app Flutter (`app_tienda/`).** Es la versión anterior. Se archivará cuando la app Kotlin
esté validada visualmente en Android y escritorio. No se usa para producción.

## 10. Licencia y créditos

Proyecto personal de **Benjamín Bustos**.
