# Orly - Travel Expense Splitter

App web mobile-first para llevar y dividir gastos de viaje grupal en tiempo real.

## Requisitos previos

- Node.js 18+
- npm o yarn
- Cuenta Supabase (gratis en https://supabase.com)
- API Key de Anthropic (para escanear tickets)

## Setup rápido

### 1. Clonar el repo

```bash
git clone https://github.com/marcosdlf-max/Orly.git
cd Orly
```

### 2. Configurar Supabase

1. Crear un proyecto en [supabase.com](https://supabase.com)
2. Ir a "Settings" → "API"
3. Copiar `Project URL` y `anon key`
4. Ir a "SQL Editor" y ejecutar el script en `scripts/setup-supabase.sql`

### 3. Variables de entorno

**Backend (`.env`):**
```
PORT=3001
SUPABASE_URL=https://tu-proyecto.supabase.co
SUPABASE_KEY=tu-anon-key
SUPABASE_SERVICE_ROLE=tu-service-role-key
ANTHROPIC_API_KEY=tu-anthropic-api-key
```

**Frontend (`.env.local`):**
```
VITE_SUPABASE_URL=https://tu-proyecto.supabase.co
VITE_SUPABASE_ANON_KEY=tu-anon-key
VITE_API_URL=http://localhost:3001
```

### 4. Instalar dependencias

```bash
# Backend
cd backend
npm install

# Frontend
cd ../frontend
npm install
```

### 5. Correr localmente

```bash
# Terminal 1: Backend
cd backend
npm run dev

# Terminal 2: Frontend
cd frontend
npm run dev
```

Abrir http://localhost:5173 en el navegador (o en el teléfono en la misma red)

## Despliegue en producción

### Frontend (Vercel)

```bash
cd frontend
npm run build
# Conectar el repo a Vercel, agregar variables de entorno y deploy automático
```

### Backend (Railway o Render)

```bash
# En la plataforma elegida:
# 1. Conectar el repo
# 2. Configurar Build Command: cd backend && npm install && npm run build
# 3. Configurar Start Command: cd backend && npm run start
# 4. Agregar las variables de entorno
```

## Estructura del proyecto

```
Orly/
├── backend/              # API Node.js/Express
│   ├── src/
│   │   ├── routes/       # Endpoints
│   │   ├── middleware/   # Auth, CORS, etc
│   │   ├── services/     # Lógica (Claude, Supabase, cálculos)
│   │   └── index.js      # App principal
│   ├── .env             # Variables de entorno
│   └── package.json
├── frontend/             # App React/Vite
│   ├── src/
│   │   ├── components/   # Componentes reutilizables
│   │   ├── pages/        # Pantallas (Registrar, Gastos, Balance)
│   │   ├── hooks/        # Custom hooks
│   │   ├── utils/        # Funciones utilitarias
│   │   ├── styles/       # CSS global + Tailwind
│   │   └── App.jsx       # Entry point
│   ├── .env.local        # Variables de entorno
│   └── package.json
├── scripts/              # Setup y helpers
│   └── setup-supabase.sql
└── README.md
```

## Características

✅ Registro de gastos en tiempo real  
✅ Escaneo de tickets con IA (Claude Vision)  
✅ Balance automático por grupo  
✅ Cálculo de transferencias mínimas  
✅ Soporte ARS/USD con tipo de cambio editable  
✅ Exportación a Excel  
✅ Diseño mobile-first (PWA-ready)  
✅ Sincronización en tiempo real entre usuarios  

## Notas de desarrollo

- La app usa Supabase Realtime para sincronización automática
- El escaneo de tickets requiere foto válida (jpg, png)
- Claude extrae monto, referencia y categoría del comprobante
- Los montos en ARS se convierten con el TC editable
- Las transferencias se calculan con algoritmo greedy
