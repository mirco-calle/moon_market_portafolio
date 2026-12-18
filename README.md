# Moon Market 🌙

> Aplicación **offline-first** (Android + **PWA** instalable) y API de sincronización para pequeños y medianos vendedores de redes sociales y Facebook Marketplace: control de lotes con costos ocultos, ventas rápidas en **1 clic**, catálogo para WhatsApp y termómetro financiero de ganancias reales.

![React Native](https://img.shields.io/badge/React_Native-Expo_58-006c49?logo=expo&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-Strict-3178C6?logo=typescript&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-Installable-10b981)
![Django](https://img.shields.io/badge/Django_5-DRF-092E20?logo=django&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Supabase-3ECF8E?logo=supabase&logoColor=white)

---

## 💡 El problema que resuelve

Muchos comerciantes que venden por WhatsApp, Instagram o Facebook Marketplace calculan sus ganancias "a ojo" y terminan perdiendo dinero por no considerar fletes, comisiones, embalaje o el regateo de los clientes.

**Moon Market** permite llevar el negocio desde el celular incluso **sin conexión a internet**, mostrando en tiempo real el costo unitario real, cuánto capital se debe reponer y cuánta ganancia limpia queda disponible.

---

## ✨ Funcionalidades Principales

- **Thermómetro Financiero (`Dashboard`)**: ganancia neta libre, capital a reponer, stock activo, progreso de recuperación por lote y estado de salud financiera por periodo (*Hoy / 7 días / Mes / Todo*) con barra animada (`react-native-reanimated`).
- **Control de Lotes Mayoristas**: cálculo en vivo del **costo unitario real** sumando compra, flete y costos ocultos (embalaje/bolsas), fotos locales, búsqueda, archivado y edición.
- **Ventas con Regateo + Venta Rápida en 1 Clic**:
  - Modal completo con chips de descuento rápido (`-5`, `-10`, precio fijo), delivery/comisiones, medio de cobro (QR / Efectivo) y vista previa de ganancia.
  - Botón **"Vendí 1"** en Inicio e Inventario con transacción atómica y aviso flotante de **Deshacer (6 s)** usando *soft delete*.
- **Catálogo para WhatsApp**: selección de productos con filtros (*Todos / Con stock / Con foto*), vista previa de burbuja formateada y envío directo vía `wa.me` / WhatsApp.
- **Vista de Tienda / Catálogo (Cliente)**: grilla de 2 columnas con buscador, códigos `COD`, stock disponible, modal de vista previa, carrito flotante con contador y envío del pedido por WhatsApp.
- **Gastos Operativos y Exportación CSV**: registro de gastos vinculados o generales y exportación compatible con Excel (**BOM UTF-8** en móvil vía `expo-sharing` y descarga directa `Blob` en web/PWA).
- **PWA Instalable**: `manifest.json`, Service Worker *network-first*, iconos 192/512, soporte Android (`beforeinstallprompt`) e iOS Safari.
- **Backend Django + Sync Offline-First (`backend/`)**:
  - Autenticación **JWT** (`SimpleJWT`: `register`, `login`, `refresh`, `me`).
  - Sincronización bidireccional **`push` / `pull`** con UUIDs del cliente, orden referencial (`lots → sales → expenses`), resolución de conflictos **last-write-wins (`updated_at`)**, *soft deletes* y aislamiento estricto por usuario.
  - Gestión de suscripciones (**Plan Básico**) con canje de códigos de activación para pagos por **QR Simple**.

---

## 🏗 Arquitectura

```mermaid
flowchart LR
    U["Vendedor (Android / PWA)"] --> C["Cloudflare Pages (dist/)"]
    C --> L["SQLite Local / WASM (Offline-first)"]
    L -. "Sync Push / Pull (JWT)" .-> A["Django + DRF (VM Azure)"]
    A --> DB["PostgreSQL (Supabase)"]
```

- **Frontend / Móvil & Web**: React Native + Expo SDK 58, Expo Router, TypeScript estricto, `expo-sqlite`, `react-hook-form` + `zod`, `zustand`, `react-native-reanimated`, `react-native-web`.
- **Backend**: Django 5, Django REST Framework, SimpleJWT, Gunicorn, WhiteNoise.
- **Infraestructura costo-eficiente**: Cloudflare Pages (PWA HTTPS gratis) + VM Azure existente (API Django) + Supabase PostgreSQL.

---

## 🔒 Principios de Ingeniería

1. **Offline-first estricto**: las operaciones principales funcionan 100 % sin red gracias a `expo-sqlite`.
2. **Aritmética financiera exacta**: todo monto se almacena y calcula en **centavos enteros (`Cents = number`)** — prohibido usar `float`. Porcentajes en *basis points* (`12.5% = 1250 bps`).
3. **Dominio puro y desacoplado**: la lógica financiera vive en `src/domain/` sin dependencias de React ni de la base de datos.
4. **Integridad en base de datos**: transacciones atómicas en ventas, *snapshot* histórico de `unit_cost_cents`, vista derivada `lot_stock` y columnas de sincronización (`created_at`, `updated_at`, `deleted_at`, `dirty`).
5. **Seguridad y aislamiento**: IDs **UUID v4** generados en cliente, permisos `IsOwner` / `IsProSubscriber` y variables sensibles excluidas mediante `.gitignore` (`.env.example` incluido).

---

## 🛠 Instalación y Ejecución Local

### 1. App Móvil / PWA (Expo)

```bash
npm install --legacy-peer-deps

# Desarrollo móvil (Expo Go / QR)
npm start

# Desarrollo Web / PWA
npx expo start --web

# Export estático para despliegue (genera dist/)
EXPO_NO_TELEMETRY=1 npx expo export --platform web
```

> En Windows PowerShell con ejecución de scripts restringida, usa `npm.cmd` / `npx.cmd`.

### 2. Backend Django (`backend/`)

```bash
cd backend
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate

pip install -r requirements/dev.txt
cp .env.example .env

python manage.py check
python manage.py migrate
python manage.py runserver
```

También incluye `Dockerfile` y `docker-compose.yml` para levantar Django + PostgreSQL localmente.

---

## ✅ Calidad y Pruebas

| Capa | Comando | Estado |
|---|---|---|
| TypeScript estricto | `npm run typecheck` | ✅ 0 errores |
| Linter (ESLint Expo flat) | `npm run lint` | ✅ 0 errores |
| Tests de dominio (Jest) | `npm test` | ✅ 19/19 passing |
| Checks & Tests API (pytest) | `cd backend && pytest` | ✅ 10/10 passing |

*(Los tests de backend cubren registro/JWT, canje y rechazo de reuso de códigos QR, guardias de suscripción, idempotencia, resolución de conflictos LWW y aislamiento entre usuarios en `sync_push`/`sync_pull`).*

---

## 🗺 Roadmap

- [x] **Fase 0**: MVP offline-first, venta rápida en 1 clic con *Deshacer*, exportación PWA (`dist/`) y banner de instalación.
- [x] **Fase 1**: Auth JWT, sincronización `push`/`pull` en Django, códigos de activación QR Simple y pantalla de Cuenta / Plan Básico.
- [ ] **Fase 2**: Tienda virtual pública conectada en tiempo real a Supabase (enlace único por WhatsApp, promociones, múltiples fotos/videos y gestión de pedidos).
- [ ] **Fase 3**: Módulos ERP (arqueo de caja, cotizaciones, preventas/señas y reportes avanzados).
- [ ] **Fase 4**: Agente de ventas IA conectado al stock real con control de cuota por tienda.

---

## 📁 Documentación del Repositorio

| Archivo | Propósito |
|---|---|
| [`spec.md`](spec.md) | User stories, reglas de negocio y alcance del MVP. |
| [`architecture.md`](architecture.md) | Esquema relacional SQLite/Django, contratos de sync y estructura de carpetas. |
| [`AGENTS.md`](AGENTS.md) | Convenciones de código, roles y protocolos de desarrollo. |
| [`PRIVACY_POLICY.md`](PRIVACY_POLICY.md) | Política de privacidad base para publicación en Play Store. |
| [`DATA_SAFETY.md`](DATA_SAFETY.md) | Guía de seguridad de datos para Play Console. |

---

## 👤 Autor

Desarrollado por **Mirco** — enfoque en arquitectura limpia, apps offline-first y soluciones rentables para comercios de Latinoamérica.
