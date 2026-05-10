# Finanzas Familia Montece Freire

Aplicación web familiar para administrar ingresos, egresos, deudas, servicios, ahorro, diezmo y otros movimientos financieros mensuales. Incluye dashboard, registro de movimientos, tabla con filtros, checkbox de pagos, resumen por categorías, gráficos, exportación PDF/CSV e impresión.

## Tecnologías

- React + Vite para el frontend.
- Tailwind CSS para estilos responsive.
- Recharts para gráficos.
- Netlify Functions como backend serverless.
- PostgreSQL como base de datos, compatible con Netlify Database, Neon o Supabase PostgreSQL mediante `DATABASE_URL`.
- `localStorage` no se usa como almacenamiento principal; la persistencia se realiza en la base de datos.

## Estructura

```text
/finanzas-familia
  /src
    /components
      Dashboard.jsx
      TransactionForm.jsx
      TransactionTable.jsx
      SummaryCards.jsx
      Charts.jsx
      MonthSelector.jsx
      ProgressBar.jsx
      CategorySummary.jsx
      Layout.jsx
      PinGate.jsx
    /pages
      Home.jsx
      Movements.jsx
      Reports.jsx
      Categories.jsx
    /services
      api.js
      exporters.js
    App.jsx
    main.jsx
    index.css
  /netlify
    /functions
      transactions.js
      summary.js
      charts.js
      categories.js
      /utils/db.js
  /database
    schema.sql
  package.json
  netlify.toml
  .env.example
  README.md
```

## Instalación local

```bash
npm install
cp .env.example .env
npm run dev
```

Para probar las funciones serverless localmente:

```bash
npm install -g netlify-cli
netlify dev
```

La app quedará disponible normalmente en:

```text
http://localhost:8888
```

## Variables de entorno

Configure estas variables en `.env` para desarrollo y en Netlify para producción:

```env
VITE_FAMILY_PIN=1234
DATABASE_URL=postgresql://usuario:password@host:5432/database?sslmode=require
```

También puede usar:

```env
NETLIFY_DATABASE_URL=postgresql://usuario:password@host:5432/database?sslmode=require
SUPABASE_DB_URL=postgresql://usuario:password@host:5432/database?sslmode=require
```

Importante: la variable de conexión a la base de datos debe estar disponible para Netlify Functions. No coloque claves privadas dentro del frontend.

## Base de datos

El archivo `database/schema.sql` incluye la estructura base:

- `transactions`
- `categories`
- `monthly_summary` como vista calculada desde `transactions`

Las funciones serverless también ejecutan una inicialización segura con `CREATE TABLE IF NOT EXISTS`, de modo que el esquema pueda prepararse automáticamente al primer uso si la base está vacía.

## Despliegue en Netlify

1. Suba el proyecto a GitHub.
2. Cree un nuevo sitio en Netlify desde el repositorio.
3. Configure:
   - Build command: `npm run build`
   - Publish directory: `dist`
   - Functions directory: `netlify/functions`
4. Agregue las variables de entorno en Netlify:
   - `VITE_FAMILY_PIN`
   - `DATABASE_URL` o `NETLIFY_DATABASE_URL`
5. Ejecute el despliegue.

## Uso principal

1. Ingrese con el PIN familiar.
2. Seleccione el mes de trabajo.
3. Registre ingresos o egresos.
4. En los egresos, marque el checkbox cuando el pago ya esté realizado.
5. Revise el dashboard para ver:
   - Ingresos totales.
   - Egresos totales.
   - Saldo disponible.
   - Presupuesto planificado.
   - Total real ejecutado.
   - Diferencia entre presupuesto y ejecución.
   - Porcentaje de pagos realizados.
   - Pagos pendientes.
6. Use los reportes para exportar PDF, CSV o imprimir.

## Rutas serverless disponibles

```text
GET    /.netlify/functions/transactions
POST   /.netlify/functions/transactions
PUT    /.netlify/functions/transactions/:id
DELETE /.netlify/functions/transactions/:id
PATCH  /.netlify/functions/transactions/:id/pay
GET    /.netlify/functions/summary?month=Mayo
GET    /.netlify/functions/charts?month=Mayo
GET    /.netlify/functions/categories
POST   /.netlify/functions/categories
```

## Lógica financiera

- Total ingresos = suma de registros tipo `Ingreso` del mes.
- Total egresos = suma de registros tipo `Egreso` del mes.
- Saldo = ingresos - egresos.
- Diferencia en ingresos = monto real - presupuesto.
- Diferencia en egresos = presupuesto - monto real.
- Cumplimiento = pagos realizados / egresos registrados * 100.
- Total pendiente = suma de egresos con estado `Pendiente`.
- Total pagado = suma de egresos con estado `Pagado`.

## Seguridad recomendada

El PIN incluido es una protección básica para uso familiar. Para producción real se recomienda implementar autenticación completa con Supabase Auth, Netlify Identity, Clerk u otro proveedor, además de reglas de acceso por usuario/familia.
