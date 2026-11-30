# Tutorial: descargar, configurar y ejecutar el proyecto

Esta guía explica cómo iniciar TEPIC · Options Lab en Windows después de obtenerlo desde GitHub. Los comandos se ejecutan en PowerShell, desde la carpeta que contiene `package.json`.

## Antes de empezar: estructura de Supabase y MongoDB

Para usar la aplicación en modo local puedes continuar directamente con el paso 1. Para guardar datos en la nube, prepara las bases con la estructura descrita aquí. Los comandos de npm de este apartado se ejecutan **después de descargar el proyecto e instalar las dependencias del paso 4**.

El proyecto permite elegir almacenamiento local, Supabase o MongoDB. Cuando utilizas Supabase, también puedes conectar MongoDB para archivar revisiones. Son dos usos distintos de MongoDB:

| Configuración | Dónde se guarda la información |
|---|---|
| Supabase | El estado actual se guarda en siete tablas de PostgreSQL. |
| Supabase con archivo MongoDB | El estado actual queda en Supabase y las revisiones se archivan en `analysis_snapshots`. |
| MongoDB seleccionado como almacenamiento | El estado actual se guarda en `terminal_states`, mediante el servicio MongoDB del proyecto. |

### A. Estructura necesaria en Supabase

Crea un proyecto de Supabase. Dentro del esquema `public` deben existir estas siete tablas:

| Tabla | Campos principales | Qué guarda |
|---|---|---|
| `terminal_profiles` | `owner_id`, `display_name`, `email`, `revision`, `initialized`, `created_at`, `updated_at` | El perfil y la revisión actual de cada usuario. |
| `terminal_preferences` | `owner_id`, `risk_free_rate` | La tasa utilizada en los cálculos. |
| `watchlists` | `owner_id`, `list_id`, `position`, `metadata` | Las listas guardadas y sus ajustes. |
| `watchlist_items` | `owner_id`, `list_id`, `position`, `symbol` | Las empresas que pertenecen a cada lista. |
| `paper_orders` | `owner_id`, `order_id`, `position`, `payload`, `symbol`, `side` | Las órdenes simuladas. |
| `investment_cycles` | `owner_id`, `cycle_id`, `position`, `state`, `symbol`, `strategy`, `phase` | Los ciclos de inversión, sus posiciones y movimientos. |
| `analysis_outbox` | `snapshot_id`, `owner_id`, `revision`, `payload`, `created_at`, `delivered_at` | Las revisiones pendientes de archivar o ya entregadas a MongoDB. |

`owner_id` identifica al usuario y es de tipo texto. Las listas, órdenes y ciclos se relacionan con su perfil; los elementos de una lista se relacionan con esa lista. Los campos `metadata`, `payload` y `state` son JSONB. Algunas columnas, como `symbol` en órdenes y ciclos, se generan automáticamente a partir de esos datos.

**Cómo crear toda la estructura:**

1. Abre el editor SQL de tu proyecto Supabase.
2. Abre el archivo [202611130001_terminal_persistence.sql](supabase/migrations/202611130001_terminal_persistence.sql) de este repositorio.
3. Copia y ejecuta su contenido completo **una sola vez en una base que aún no tenga esta migración**.
4. Comprueba que aparecen las siete tablas del cuadro anterior en el esquema `public`.
5. Comprueba también que existen las funciones `load_terminal_state`, `save_terminal_state`, `list_analysis_outbox` y `mark_analysis_delivered`.

La migración crea tablas, relaciones, restricciones, índices, funciones y permisos. Crear únicamente tablas vacías con esos nombres no es suficiente. Si la migración ya fue aplicada, no vuelvas a ejecutarla ni borres las tablas para repetir este tutorial.

Todas las tablas tienen RLS habilitado. El acceso del proyecto se realiza desde el servidor mediante una clave secreta; conserva los permisos que define la migración. Este flujo no requiere crear usuarios en Supabase Auth: utiliza la identidad recibida por el servidor, que en desarrollo local es `local_seedy`.

En `.env.local`, completa:

```dotenv
SUPABASE_URL=https://REFERENCIA_DE_TU_PROYECTO.supabase.co
SUPABASE_SECRET_KEY=TU_CLAVE_SECRETA_DE_SERVIDOR
SUPABASE_SERVICE_ROLE_KEY=
BROKER_OWNER_USER_ID=local_seedy
```

Reemplaza los ejemplos por tus valores. `SUPABASE_SECRET_KEY` debe ser una clave de servidor de tu proyecto, normalmente con prefijo `sb_secret_`; una clave pública no sustituye esta credencial. `SUPABASE_SERVICE_ROLE_KEY` es la alternativa heredada y puede quedar vacía si utilizas la clave secreta.

Con las dependencias instaladas, comprueba la conexión y la lectura del estado:

```powershell
npm run db:check:supabase
```

No necesitas insertar perfiles, listas ni ciclos manualmente: la aplicación los guarda al utilizar sus funciones. Una base recién preparada puede estar vacía.

### B. Estructura necesaria en MongoDB

Prepara un clúster de MongoDB Atlas, un usuario de base de datos y el acceso de red desde tu computadora. El nombre de base utilizado en los ejemplos es `tepic_terminal`; si eliges otro, debe coincidir con `MONGODB_DATABASE`.

```text
tepic_terminal
├── analysis_snapshots   Revisiones archivadas desde Supabase
└── terminal_states      Estado actual cuando eliges MongoDB como almacenamiento
```

**Colección `analysis_snapshots`:**

| Campo | Tipo y contenido |
|---|---|
| `_id` | Texto con un UUID que identifica la instantánea. |
| `ownerId` | Texto con el identificador del usuario. |
| `revision` | Número entero positivo que identifica la revisión. |
| `schemaVersion` | Número `1`. |
| `state` | Objeto con `lists`, `orders`, `cycles` y `rate`. Los tres primeros son arreglos; `rate` es un número entre `0` y `0.25`. |
| `createdAt` | Fecha BSON de MongoDB. |

Además del índice de `_id`, esta colección necesita los índices `owner_revision_unique` sobre `{ ownerId: 1, revision: 1 }`, de tipo único, y `owner_created_at` sobre `{ ownerId: 1, createdAt: -1 }`. El comando de preparación del proyecto crea esos índices y el validador de documentos.

**Colección `terminal_states`:**

| Campo | Tipo y contenido |
|---|---|
| `_id` | Texto con el identificador del usuario; hay un documento por usuario. |
| `revision` | Número entero con la revisión actual. |
| `state` | Objeto con `lists`, `orders`, `cycles` y `rate`. |
| `updatedAt` | Fecha BSON de la última actualización. |

`terminal_states` aparece con el primer guardado correcto al seleccionar MongoDB en la aplicación. No la crea `npm run db:mongo:setup`; ese comando prepara `analysis_snapshots`. El repositorio de estado utiliza la unicidad de `_id` y valida los datos en la aplicación. Si solo utilizas MongoDB como archivo de Supabase, es normal que `terminal_states` todavía no exista.

**Cómo preparar MongoDB:**

1. En Atlas, crea un usuario de base de datos y autoriza la IP desde la que se conectará el servicio local.
2. Obtén la URI de conexión para Node.js. Sustituye usuario, contraseña y host; codifica los caracteres especiales de las credenciales cuando corresponda.
3. Crea `.env.mongo.local` en la raíz del proyecto:

```dotenv
MONGODB_URI=mongodb+srv://USUARIO:CONTRASENA@HOST_DEL_CLUSTER/
MONGODB_DATABASE=tepic_terminal
MONGO_BRIDGE_TOKEN=REEMPLAZA_CON_UN_TOKEN_GENERADO
MONGO_BRIDGE_HOST=127.0.0.1
MONGO_BRIDGE_PORT=8788
```

4. Con Node.js instalado, genera un token y sustituye el texto de ejemplo por el resultado:

```powershell
node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"
```

5. En `.env.local`, configura la dirección del servicio y **el mismo token**:

```dotenv
MONGO_BRIDGE_URL=http://127.0.0.1:8788
MONGO_BRIDGE_TOKEN=EL_MISMO_TOKEN_GENERADO
BROKER_OWNER_USER_ID=local_seedy
```

6. Después de instalar las dependencias, prepara la colección de archivo:

```powershell
npm run db:mongo:setup
```

El usuario de preparación necesita permisos para crear la colección, modificar su validador y crear índices. Si la colección ya existe, el comando actualiza su validación e índices sin borrar los documentos; revisa la compatibilidad de los datos existentes antes de ejecutarlo. Para el uso cotidiano, el servicio necesita lectura y escritura en las colecciones que vayas a utilizar.

7. Inicia el servicio desde la raíz en una terminal separada:

```powershell
npm run db:mongo:serve
```

8. Déjalo funcionando y, en otra terminal desde la raíz, comprueba la lectura:

```powershell
npm run db:check:mongo
```

La comprobación puede ser correcta aunque aún no existan documentos para el usuario. Para iniciar todo después, `npm run dev` intenta arrancar el servicio MongoDB configurado o reutiliza el puerto si ya está ocupado por un servicio; evita abrir dos copias del mismo servicio.

En la aplicación, selecciona **Supabase** o **MongoDB** como almacenamiento según el destino que quieras utilizar. Si buscas archivar las revisiones de Supabase, conserva Supabase como destino y configura también el servicio MongoDB.

La conexión MongoDB seguía pendiente por un error TLS en la última prueba de este tutorial. Crear las colecciones no resuelve por sí solo ese fallo: verifica también el clúster, la IP autorizada y la conectividad. Consulta los detalles en el apartado 9.

Al llegar al paso 5 de esta guía, conserva los valores que ya hayas configurado; no los sustituyas por los campos vacíos de la plantilla mínima.

## 1. Instalar los requisitos

Instala lo siguiente en tu computadora:

| Herramienta | Para qué se necesita |
|---|---|
| Node.js 22.18.0 o posterior | Ejecuta la aplicación y sus servicios. El instalador incluye npm. |
| Git, si vas a clonar el repositorio | Descarga el proyecto mediante `git clone`. No hace falta si descargas el ZIP. |
| Un editor de texto, como Visual Studio Code | Permite abrir el proyecto y editar los archivos de configuración. |
| Un navegador | Permite utilizar la aplicación una vez iniciada. |

Puedes obtener los instaladores en los sitios oficiales de Node.js, Git y Visual Studio Code. Al instalar Node.js, conserva la opción de añadirlo al PATH.

Cierra y vuelve a abrir la terminal después de instalar. Comprueba las herramientas:

```powershell
node -v
npm -v
```

La versión de Node.js debe ser al menos `v22.18.0`. Si usarás Git, comprueba también:

```powershell
git --version
```

No necesitas instalar React, TypeScript o Vite por separado: npm instalará las versiones que utiliza el proyecto. Para abrir la aplicación en modo local tampoco necesitas instalar una base de datos.

## 2. Descargar el proyecto desde GitHub

Elige una de estas dos opciones. Si ya descargaste y descomprimiste el proyecto, continúa en el paso 3.

### Opción A: descargar un ZIP

1. Abre el repositorio del proyecto en GitHub.
2. Pulsa **Code** y después **Download ZIP**.
3. Extrae el ZIP en una carpeta de tu computadora.
4. Abre la carpeta extraída y localiza `package.json`.

La carpeta puede llamarse `LSW-PROYECTO-main` u otro nombre según el repositorio y la rama. Usa esa carpeta en los siguientes comandos. Debes extraer el ZIP antes de ejecutar el proyecto.

### Opción B: clonar con Git

En GitHub, copia la URL HTTPS del repositorio desde **Code**. En PowerShell, entra en la carpeta donde quieres descargarlo y ejecuta:

```powershell
git clone URL_DEL_REPOSITORIO LSW-PROYECTO
cd LSW-PROYECTO
```

Sustituye `URL_DEL_REPOSITORIO` por la URL que copiaste. Si el repositorio es privado, necesitarás acceso a él.

## 3. Abrir una terminal en la raíz del proyecto

Si guardaste el proyecto en `C:\LSW-PROYECTO`, ejecuta:

```powershell
cd C:\LSW-PROYECTO
```

Si está en otra ubicación, utiliza tu ruta. Cuando tenga espacios, escríbela entre comillas:

```powershell
cd "C:\Users\TuUsuario\Downloads\LSW-PROYECTO-main"
```

También puedes abrir la carpeta en Visual Studio Code y seleccionar **Terminal > Nueva terminal**.

Comprueba que estás en la carpeta correcta:

```powershell
Test-Path package.json
```

Debe mostrar `True`. Todos los comandos de npm de esta guía se ejecutan desde esta carpeta, no desde `src`, `app` o `supabase`.

## 4. Instalar las dependencias

Ejecuta:

```powershell
npm ci
```

Este comando descarga las dependencias indicadas por `package-lock.json` y prepara `node_modules`. Necesita conexión a Internet. Espera a que termine y aparezca de nuevo el indicador de la terminal.

Se ejecuta al preparar una copia nueva del proyecto o cuando necesites reinstalar sus dependencias. No hace falta ejecutarlo cada vez que abras la aplicación.

## 5. Crear el archivo de variables de entorno

El archivo principal se llama **`.env.local`**. En esta guía no se utiliza un archivo llamado `.environment`.

Créalo en la raíz del proyecto, al mismo nivel que `package.json`:

```text
LSW-PROYECTO/
├── .env.local
├── package.json
├── package-lock.json
├── app/
├── src/
└── scripts/
```

En Visual Studio Code, usa **Nuevo archivo** y escribe exactamente `.env.local`. Comprueba que no termine en `.txt`. Si ya existe, edítalo conservando tus valores.

### Configuración mínima para empezar

Puedes iniciar la interfaz y usar la demostración y los ciclos de práctica sin claves externas, incluso sin crear `.env.local`. Si quieres dejar preparado el archivo, utiliza esta plantilla:

```dotenv
# Alpaca Paper: deja las claves vacías para usar demostración.
ALPACA_API_KEY=
ALPACA_SECRET_KEY=
ALPACA_DATA_FEED=iex
ALPACA_OPTIONS_FEED=indicative
BROKER_OWNER_USER_ID=local_seedy

# Persistencia remota opcional: completar después de preparar las bases.
SUPABASE_URL=
SUPABASE_SECRET_KEY=
SUPABASE_SERVICE_ROLE_KEY=
MONGO_BRIDGE_URL=
MONGO_BRIDGE_TOKEN=

# Servicio de brókers opcional.
TRADING_RUNNER_URL=
TRADING_RUNNER_TOKEN=
ALPACA_AUTOMATION_ENABLED=false
ALPACA_F5_ENABLED=false
ALPACA_F5_AUTOMATION_ENABLED=false

# Información adicional opcional.
SEC_USER_AGENT=
FRED_API_KEY=
```

Cada línea tiene la forma `NOMBRE=valor`. Las líneas que empiezan con `#` son comentarios. Deja vacías las integraciones que todavía no hayas configurado.

Si tu copia incluye `.env.example`, puedes consultarlo como referencia de las variables disponibles. Contiene direcciones y valores ilustrativos: reemplázalos por tus datos o deja vacíos los campos de servicios que no uses. Copiar la plantilla sin editarla no configura esos servicios.

Los archivos con claves son personales y están excluidos por `.gitignore`. No publiques su contenido ni añadas prefijos `VITE_` o `NEXT_PUBLIC_` a estas variables: las credenciales se utilizan en el servidor.


### Conectar Alpaca Paper (opcional)

Obtén tus dos claves de una cuenta Alpaca Paper y completa `ALPACA_API_KEY` y `ALPACA_SECRET_KEY` en `.env.local`. Mantén `ALPACA_DATA_FEED=iex` y `BROKER_OWNER_USER_ID=local_seedy` para este desarrollo local. Las claves son propias de cada persona que instala el proyecto; descargarlo desde GitHub no proporciona acceso a una cuenta.

Guarda el archivo. Solo si completaste las claves de Alpaca, comprueba la conexión desde la raíz con:

```powershell
npm run broker:check
```

Este comando consulta la cuenta Paper y datos históricos sin enviar órdenes. Si falla, revisa las credenciales, que ambas pertenezcan a la misma cuenta Paper y tu conexión a Internet.

La conexión de datos y cuenta no sustituye la configuración del servicio de ejecución. Si también necesitas ese servicio, sigue el apartado [Servicio de ejecución](#servicio-de-ejecución-opcional) de este mismo documento. Allí se explica cómo crear `.env.trading.local`, generar el token compartido y completar `TRADING_RUNNER_URL` y `TRADING_RUNNER_TOKEN`. Dejarlas vacías permite iniciar la interfaz, pero no arranca el servicio de brókers.

### Servicio de ejecución (opcional)

Crea `.env.trading.local` en la raíz del proyecto:

```dotenv
ALPACA_API_KEY=LA_MISMA_CLAVE_DE_PRACTICA
ALPACA_SECRET_KEY=EL_MISMO_SECRETO_DE_PRACTICA
BROKER_OWNER_USER_ID=local_seedy
ALPACA_DATA_FEED=iex
ALPACA_AUTOMATION_ENABLED=false
TRADING_RUNNER_TOKEN=UN_TOKEN_ALEATORIO_COMPARTIDO
TRADING_RUNNER_DB=.sites-runtime/trading-runner.sqlite
TRADING_RUNNER_HOST=127.0.0.1
TRADING_RUNNER_PORT=8790
```

Genera el token con Node.js y reemplaza el valor de ejemplo:

```powershell
node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"
```

En `.env.local`, completa la dirección del servicio y **el mismo token**:

```dotenv
TRADING_RUNNER_URL=http://127.0.0.1:8790
TRADING_RUNNER_TOKEN=EL_MISMO_TOKEN_DEL_SERVICIO
ALPACA_AUTOMATION_ENABLED=false
```

Para iniciar el servicio por separado, abre otra terminal desde la raíz:

```powershell
npm run trading:serve
```

Conserva la automatización desactivada para revisar la instalación. El servicio
guarda sus planes y eventos en SQLite y requiere permanecer encendido. Reinicia
la aplicación después de modificar sus archivos de entorno. No publiques los
archivos de credenciales ni el token.

### Conectar Supabase, MongoDB y FRED (opcional)

Para guardar información en bases remotas, sigue el apartado [Antes de empezar: estructura de Supabase y MongoDB](#antes-de-empezar-estructura-de-supabase-y-mongodb) de este mismo documento. Pegar las claves no crea las tablas, las colecciones ni sus permisos.

- **Supabase:** prepara tu proyecto, aplica la migración indicada en esa guía y completa `SUPABASE_URL` y `SUPABASE_SECRET_KEY` en `.env.local`. Puedes comprobarlo con `npm run db:check:supabase`.
- **MongoDB:** configura el usuario y el acceso de red, crea `.env.mongo.local` con la URI y las variables del servicio, y ejecuta `npm run db:mongo:setup` según la guía. Añade la URL y el mismo token del servicio en `.env.local`. El arranque local intenta iniciar MongoDB cuando encuentra la URI y el token; también puedes iniciarlo por separado con `npm run db:mongo:serve`.
- **FRED:** completa `FRED_API_KEY` con tu clave propia y comprueba la conexión mediante `npm run fred:check`.
- **SEC EDGAR:** si utilizarás esta fuente, completa `SEC_USER_AGENT` con el nombre de tu proyecto y un correo de contacto real.

Deja vacías las variables de las integraciones que no uses. Sin persistencia remota, los datos del modo local se conservan en el navegador.

## 6. Iniciar la aplicación

Desde la raíz, ejecuta:

```powershell
npm run dev
```

Espera a que la terminal indique que el servidor está listo. Abre en el navegador la dirección que muestre; normalmente será:

```text
http://localhost:5173
```

Mantén abierta la terminal mientras uses la aplicación. Para detenerla, pulsa **Ctrl + C**.

Si configuraste Alpaca, selecciona **Alpaca** como fuente de datos en la interfaz para consultar sus datos. El modo demostración sigue siendo una opción independiente.

Cada vez que cambies `.env.local` u otro archivo de entorno, guarda los cambios, detén el servidor y vuelve a ejecutar `npm run dev`.

Para iniciar en otro puerto:

```powershell
npm run dev -- --port 3000
```

En ese caso abre `http://localhost:3000`, o la dirección que indique la terminal.



## 7. Resolver problemas comunes de inicio

| Problema | Qué revisar |
|---|---|
| `node` o `npm` no se reconoce | Instala Node.js con npm y PATH habilitados; después vuelve a abrir la terminal. |
| PowerShell bloquea `npm.ps1` | Usa `npm.cmd ci` y `npm.cmd run dev` en lugar de los comandos equivalentes con `npm`. |
| No se encuentra `package.json` | Entra en la raíz del proyecto. `Test-Path package.json` debe mostrar `True`. |
| Faltan módulos o dependencias | Ejecuta `npm ci` y comprueba que termine correctamente antes de iniciar. |
| La versión de Node.js no es compatible | Comprueba `node -v` y utiliza una versión 22.18.0 o posterior. |
| El puerto está ocupado | Utiliza `npm run dev -- --port 3000` y abre la URL indicada. |
| Las claves nuevas no se aplican | Comprueba el nombre `.env.local`, su ubicación y que esté guardado; reinicia el servidor. |
| Aparece “MongoDB sin configurar” | Es un aviso esperado si no configuraste MongoDB; la interfaz puede iniciar igualmente. |
| MongoDB no conecta o muestra `MongoServerSelectionError` | Comprueba que el clúster esté disponible, que tu IP esté autorizada en Atlas, que el usuario y la URI sean correctos y que la red permita la conexión. Si aparece un error TLS, revisa también la conexión segura y cualquier proxy o antivirus que la intercepte; no desactives la validación de certificados. |
| Alpaca falla al conectar | Ejecuta `npm run broker:check` y revisa el error, las claves Paper y la conectividad. |

## 8. Volver a abrir el proyecto otro día

Si ya instalaste las dependencias y configuraste tus archivos, solo necesitas:

```powershell
cd C:\LSW-PROYECTO
npm run dev
```

Cambia la ruta por la de tu equipo. Abre la dirección que indique la terminal y mantenla abierta mientras utilizas el proyecto.

## 9. Resultado de la verificación del tutorial

Verificación realizada el 27 de noviembre de 2026 en Windows, con Node.js `v26.10.0` y npm `11.19.1`. Se utilizó una copia aislada del código local sin reutilizar sus dependencias instaladas. No se descargó de nuevo el repositorio desde GitHub ni se probó en una segunda computadora.

| Comprobación | Resultado |
|---|---|
| Instalación con `npm ci` | Correcta: se instalaron 706 paquetes. |
| Arranque con `npm run dev` sin `.env.local` | Correcto: la página principal respondió HTTP 200. |
| Arranque con la plantilla de este tutorial | Correcto: la página principal respondió HTTP 200. |
| Parámetro `--port` | Correcto: los servidores de prueba arrancaron en puertos alternativos. |
| Alpaca Paper con la configuración proporcionada para la revisión | Cuenta activa e histórico recibido: 753 velas diarias de AAPL. Consulta de solo lectura. |
| Supabase con la configuración proporcionada para la revisión | Conexión y consulta correctas. No se modificaron datos. |
| FRED con la configuración proporcionada para la revisión | Se obtuvieron las tres variables macroeconómicas del diagnóstico. |
| MongoDB con la configuración proporcionada para la revisión | Pendiente: falló la conexión con `MongoServerSelectionError`; los servidores devolvieron un error de negociación TLS (`ERR_SSL_TLSV1_ALERT_INTERNAL_ERROR`). |
| Formato y referencias del documento | Bloques de código cerrados, variables sin duplicados, comandos existentes y enlaces internos válidos. Se conservan los seis enlaces a videos. |

La interfaz puede iniciarse siguiendo esta guía. Las conexiones externas requieren las credenciales y la configuración de cada instalación. MongoDB requiere resolver el fallo de conexión y repetir la comprobación antes de dar esa integración por operativa. Estas pruebas verifican instalación, arranque HTTP y consultas concretas; no validan todas las pantallas ni el envío de órdenes.

Durante la revisión se retiraron del Markdown las claves y la contraseña incluidas en la plantilla. Deben permanecer en los archivos de entorno personales. Si compartiste la versión que contenía esas credenciales, revócalas o regénéralas y actualiza tus archivos locales.







## VIDEOS DE EXPLICACION DEL PROYECTO

## 00 Corrección de observaciones
https://youtu.be/t_siDom7dzg?si=QTHY3qo8NNbtGnVe

## 01 Screener y Conexiones
https://youtu.be/5TDYX-j4dFI?si=jH91GbAOkG-dbQvq

## 02 Recomendador
https://youtu.be/VeVAupDuCjU?si=XQl6oMCk4zycjmGj

## 03 Ciclo de inversiones
https://youtu.be/6ZU4LfdOq0w

## 04 Portafolio
https://youtu.be/7RN8Elk9Zmo

## 05 Cadena de Opciones
https://youtu.be/LAyYy7UhuNM
