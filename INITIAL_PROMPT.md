# INITIAL_PROMPT - Analíticas Bitcoin

## Contexto del Proyecto

**Nombre**: Analíticas Bitcoin
**Objetivo**: Panel web para visualizar métricas y analíticas de Bitcoin en tiempo real
**Stack Definido**: Next.js 14+ (App Router), TypeScript, TailwindCSS
**Ejecución**: Local (MONOLITH pattern - NO Docker)

---

## Instrucciones para el Agente Inicial

### Paso 1: Inicializar Next.js App

```bash
cd ~/projects/analiticas_bitcoin
npx create-next-app@latest . --typescript --tailwind --eslint --app --src-dir --import-alias "@/*"
```

**Configuración recomendada**:
- TypeScript: Yes
- ESLint: Yes
- Tailwind CSS: Yes
- `src/` directory: Yes
- App Router: Yes
- Import alias: @/*

### Paso 2: Verificar Instalación

```bash
npm run dev
# Verificar que corre en http://localhost:3000
```

### Paso 3: Estructura Base Recomendada

```
src/
├── app/
│   ├── layout.tsx        # Layout principal
│   ├── page.tsx          # Dashboard principal
│   └── api/              # API routes internos
├── components/
│   ├── ui/               # Componentes reutilizables
│   ├── charts/           # Gráficos (precio, volumen, etc)
│   └── dashboard/        # Secciones del dashboard
├── lib/
│   ├── api/              # Clientes API (CoinGecko, etc)
│   └── utils/            # Utilidades generales
├── hooks/                # Custom hooks (usePrice, useCrypto)
└── types/                # TypeScript types
```

### Paso 4: Primera Funcionalidad (MVP)

**Objetivo MVP**: Mostrar precio actual de Bitcoin con actualización cada 60 segundos

**Componentes mínimos**:
1. `PriceCard` - Muestra precio BTC/USD
2. `usePrice` hook - Fetch y cache de precio
3. API client para CoinGecko (free tier)

**API Recomendada** (CoinGecko - gratis):
```
GET https://api.coingecko.com/api/v3/simple/price?ids=bitcoin&vs_currencies=usd
```

---

## Decisiones Pendientes (Para PM vía AskUserQuestion)

1. **API de precios**: ¿CoinGecko (gratis, rate limited) o Binance (más datos, más complejo)?
2. **Gráficos**: ¿Recharts (simple) o Chart.js (más control)?
3. **Refresh rate**: ¿60 segundos o tiempo real con WebSocket?
4. **Alcance MVP**: ¿Solo precio o incluir gráfico 24h?

---

## Workflow Sugerido

Después de inicializar, el Arquitecto debería:

1. Crear `Workflow_analiticas_bitcoin_v1.md` con plan detallado
2. Usar AskUserQuestion para decisiones técnicas arriba
3. Definir fases: Setup → MVP Precio → Gráficos → Indicadores → Alertas

---

## Comandos Útiles

```bash
# Desarrollo
npm run dev

# Build producción
npm run build

# Tests
npm test
npm run test:coverage

# Lint
npm run lint
```

---

## Notas Importantes

- **Pattern**: MONOLITH (ejecución local con npm, NO Docker)
- **Coverage objetivo**: 90% mínimo antes de producción
- **Puerto default**: 3000 (Next.js default)
- **PORT_OFFSET**: 11000 reservado para futuras expansiones

---

*Este archivo guía al agente para iniciar el proyecto correctamente. Una vez completada la inicialización, crear el primer Workflow y comenzar desarrollo iterativo.*
