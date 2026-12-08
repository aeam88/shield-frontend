# 🛡️ Shield API Dashboard

[![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-38B2AC?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Vercel](https://img.shields.io/badge/Vercel-Production-black?logo=vercel)](https://shield-frontend-inky.vercel.app/)

Un dashboard de alto rendimiento y estilo profesional para gestionar y monitorear el Rate Limiting de APIs. Construido con **Next.js 16**, **React 19** y **Tailwind CSS 4**, este dashboard ofrece una interfaz moderna para que los desarrolladores creen claves de API y monitoreen el tráfico en tiempo real.

🌐 **Demo en producción:** [https://shield-frontend-inky.vercel.app/](https://shield-frontend-inky.vercel.app/)

## 🎯 Problema que resuelve

Desarrolladores y equipos que exponen APIs públicas necesitan **controlar el uso de sus endpoints** sin complicarse con configuración manual de rate limiting. Este dashboard centraliza la gestión de claves de API, límites de tasa y monitoreo de tráfico en una sola interfaz, eliminando la necesidad de configurar reglas por endpoint desde cero.

## ✨ Características

- **📊 Analítica en tiempo real**: Monitorea solicitudes totales, eventos bloqueados (429) y tasas de éxito del servicio con gráficos interactivos.
- **🔑 Gestión de claves de API**: Crea, edita y revoca claves de API con límites de tasa personalizados.
- **📈 Insights de uso**: Visualiza patrones de tráfico e identifica los endpoints con mejor rendimiento.
- **📜 Registros de auditoría**: Historial detallado de eventos de solicitudes de API para seguridad y depuración.
- **🎨 UI/UX de alta gama**: Estética moderna glassmorphism con animaciones suaves de Framer Motion y diseño responsivo.
- **🔐 Autenticación segura**: Flujo de autenticación integrado usando tokens JWT.

## 🚀 Stack tecnológico

- **Framework**: [Next.js 16 (App Router)](https://nextjs.org/)
- **Librería de UI**: [React 19](https://react.dev/)
- **Estilos**: [Tailwind CSS 4](https://tailwindcss.com/)
- **Gestión de estado**: [TanStack Query v5](https://tanstack.com/query/latest)
- **Visualizaciones**: [Recharts](https://recharts.org/)
- **Animaciones**: [Framer Motion](https://www.framer.com/motion/)
- **Iconos**: [Lucide React](https://lucide.dev/)
- **Toasts**: [Sonner](https://sonner.steventey.com/)

## 🛠️ Cómo empezar

### Requisitos previos

- Node.js 18.x o superior
- Una instancia en ejecución de la [Shield Rate Limit API](https://github.com/aeam88/rate-limit-api)

### Instalación

1. **Clona el repositorio:**
   ```bash
   git clone https://github.com/aeam/ratelimit-dashboard.git
   cd ratelimit-dashboard
   ```

2. **Instala las dependencias:**
   ```bash
   npm install
   ```

3. **Configura las variables de entorno:**
   Crea un archivo `.env.local` en la raíz del proyecto:
   ```env
   NEXT_PUBLIC_API_URL=http://localhost:3000
   ```

4. **Ejecuta el servidor de desarrollo:**
   ```bash
   npm run dev
   ```

Abre [http://localhost:3001](http://localhost:3001) en tu navegador para ver el resultado.

## 📖 Cómo usar las claves de API

Una vez que generes una clave en el dashboard, puedes usarla en tus aplicaciones incluyéndola en los headers HTTP:

```bash
curl -X GET http://localhost:3000/api/tu-endpoint \
  -H "x-api-key: tu_clave_generada_aqui"
```

La API responderá con headers de estado del límite de tasa:
- `X-RateLimit-Limit`: Total de solicitudes permitidas en la ventana actual.
- `X-RateLimit-Remaining`: Solicitudes restantes disponibles.

## 🧠 Arquitectura / decisiones técnicas

### Next.js App Router + Client Components

El proyecto aprovecha el **App Router** de Next.js 16 para el enrutamiento y los layouts. Sin embargo, la mayor parte de la lógica de UI y estado vive en **Client Components** (`"use client"`), ya que el dashboard depende de datos en tiempo real, autenticación y estado interactivo que no puede resolverse en el servidor. El Server Components se usan para páginas estáticas como el landing y el sitemap.

### Autenticación con JWT + Refresh Token Rotation

- Se implementa un flujo de **access token + refresh token** almacenados en `localStorage`.
- El `AuthProvider` gestiona el estado global del usuario (login, register, logout, OAuth con Google/GitHub).
- En `src/lib/api.ts` se implementa un **request interceptor** que:
  - Adjunta el `Authorization: Bearer` automáticamente.
  - Detecta errores `401` y dispara un refresh token de forma **transparente**.
  - Usa una **cola de peticiones en espera** para evitar múltiples refresh simultáneos (patrón de deduplicación).
- Se soporta **OAuth 2.0** con Google y GitHub mediante redirección.

### API Client propio con fetch + Timeout + Retry

En lugar de usar una librería externa como axios, se implementa un **cliente HTTP personalizado** (`src/lib/api.ts`) sobre `fetch` nativo:

- **Timeout configurable** (90s por defecto) con `AbortController`.
- **Manejo de errores tipado** con la clase `ApiError` (status, message, data).
- **Retry automático** para errores retryables (status 0 o ≥ 500).
- **Interfaz limpia**: `api.get()`, `api.post()`, `api.patch()`, `api.delete()`.

### State Management con TanStack Query v5

- **TanStack Query** gestiona el cache, fetching, revalidación y actualización optimista de datos del dashboard.
- Incluye **devtools** para debugging en desarrollo.
- Se complementa con **prefetching** de datos del dashboard (`prefetchDashboard.ts`) para mejorar la percepción de velocidad.

### Validación de formularios con Zod

- Todos los esquemas de formularios (login, register, profile, password) se definen con **Zod** (`src/lib/validations.ts`).
- Los tipos de TypeScript se derivan automáticamente con `z.infer<>`, garantizando **type-safety** entre validación y UI.

### Estilos con Tailwind CSS 4

- Se usa **Tailwind CSS v4** con configuración vía CSS (`globals.css`) en lugar de `tailwind.config.js`.
- Se incluyen utilidades como `clsx` y `tailwind-merge` para composición condicional de clases.

### Animaciones con Framer Motion

- El landing y transiciones de UI usan **Framer Motion** para animaciones suaves y naturalmente declarativas.
- Se gestiona un `TransitionContext` para coordinar transiciones entre páginas.

### Estructura de componentes

- **Landing**: Componentes modulares en `src/components/landing/` (hero, features, pricing, FAQ, etc.).
- **Dashboard**: Componentes de UI reutilizables en `src/components/` (cards, modals, charts, sidebar).
- **UI Kit**: Primitivas base en `src/components/ui/` (button, badge, card, container, section).

### Deploy en Vercel

- El frontend está desplegado en **Vercel** con el dominio: [https://shield-frontend-inky.vercel.app/](https://shield-frontend-inky.vercel.app/)
- La variable `NEXT_PUBLIC_API_URL` apunta al backend desplegado.

---

## 🏗️ Estructura del proyecto

- `/src/app`: Rutas y layouts de la aplicación.
- `/src/components`: Componentes de UI reutilizables (Cards, Modals, Charts).
- `/src/lib`: Lógica central, incluyendo el cliente de API y el Auth Context.
- `/public`: Recursos estáticos e iconos.

## 🎥 Video

https://github.com/user-attachments/assets/ba54b895-0253-4eeb-900d-2d93a8875764


## 📄 Licencia

Este proyecto está licenciado bajo la Licencia MIT - consulta el archivo [LICENSE](LICENSE) para más detalles.

---

Desarrollado por [AEAM88](https://github.com/aeam88)
