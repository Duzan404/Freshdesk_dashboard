# 📊 Freshdesk Dashboard

Dashboard interactivo para visualizar métricas y análisis de tickets de Freshdesk, construido con Vue 3, TypeScript y Chart.js.

## ✨ Características

- 📈 Visualización de métricas de tickets en tiempo real
- 📊 Gráficos de barras con datos agrupados por día, semana o mes
- 🎯 Filtros por rango de fechas (7 y 30 días para tickets resueltos)
- 🔄 Integración directa con la API de Freshdesk
- 📄 **Paginación automática** - Obtiene TODOS los tickets sin límite
- ⚡ Llamadas paralelas para máxima velocidad
- 👥 **Sección de agentes** - Muestra tickets resueltos por cada agente
- 🎨 Interfaz moderna y responsive
- 💬 Mensajes informativos de progreso

## 🚀 Inicio Rápido

### 1. Instalación

```bash
npm install
```

### 2. Configuración de la API de Freshdesk

Crea un archivo `.env` en la raíz del proyecto:

```env
VITE_FRESHDESK_API_KEY=tu-api-key-aqui
VITE_FRESHDESK_DOMAIN=dominio-de-tu-empresa
```

#### ¿Cómo obtener tu API Key de Freshdesk?

1. Inicia sesión en tu cuenta de Freshdesk
2. Ve a **Perfil → Configuración de perfil**
3. En la sección **Tu API Key**, haz clic en "Ver API Key"
4. Copia la clave y pégala en el archivo `.env`

### 3. Iniciar el servidor de desarrollo

```bash
npm run dev
```


## 📁 Estructura del Proyecto

```
freshdesk-dashboard/
├── src/
│   ├── components/
│   │   └── TicketsDashboard.vue  # Componente principal del dashboard
│   ├── App.vue
│   ├── main.ts
│   └── style.css
├── .env                           # Variables de entorno (crear)
└── README.md
```

## 📊 Métricas Mostradas

El dashboard muestra las siguientes métricas:

- **Tickets creados**: Total de tickets en el sistema
- **Tickets resueltos**: Tickets con status 4 (Resolved) - filtrados por fecha
- **Tickets sin resolver**: Tickets con status 2 (Open) o 3 (Pending) - **SIEMPRE TODOS**

### 🎯 Filtro de Fechas

El filtro de fechas tiene dos opciones:
- **Últimos 7 días (resueltos)**: Muestra todos los tickets sin resolver + resueltos de los últimos 7 días
- **Últimos 30 días (resueltos)**: Muestra todos los tickets sin resolver + resueltos de los últimos 30 días

**Importante**: Los tickets sin resolver (Abiertos y Pendientes) **siempre se muestran todos**, sin importar la fecha de creación. El filtro de fecha solo aplica a los tickets resueltos.

## 👥 Top Agentes por Desempeño

El dashboard incluye una sección visual y atractiva que muestra el rendimiento de cada agente:

### ✨ Características Visuales

- **🎨 Avatares con colores dinámicos**: Cada agente tiene un color único generado automáticamente
- **🏆 Badges de ranking**: Los 3 mejores agentes reciben medallas (🥇🥈🥉)
- **⭐ Destacado especial**: Los top 3 tienen borde dorado y efectos visuales especiales
- **📧 Email del agente**: Si está disponible, se muestra el email

### 📊 Información Mostrada

Para cada agente:
- Avatar circular con inicial y color único
- Nombre completo
- ID del agente
- Email (si está disponible)
- **Número de tickets resueltos** (destacado en verde)
- **Ranking** (#1, #2, #3... o medallas para top 3)

### 🎯 Ordenamiento Inteligente

Los agentes se ordenan automáticamente de mayor a menor según:
- **Cantidad de tickets resueltos** en el período seleccionado
- Solo se cuentan tickets con **status 4 (Resolved)**

### 🎨 Colores Dinámicos

Cada agente tiene un color único automático entre:
- 🔴 Rojo - 🟠 Naranja - 🟢 Verde - 🔵 Azul
- 🟣 Violeta - 🌸 Rosa - 🌊 Teal - 🟧 Ámbar

## 🔧 Configuración Avanzada

### Cambiar la consulta de tickets

Por defecto, el dashboard obtiene tickets con status 2 (Open) o 3 (Pending). Para cambiar esto, edita la URL en `TicketsDashboard.vue`:

```typescript
const apiUrl = `https://${FRESHDESK_DOMAIN}/api/v2/search/tickets?query="status:2%20OR%20status:3"`
```

### Ejemplos de consultas:

- Todos los tickets: `query="*"`
- Tickets de alta prioridad: `query="priority:4"`
- Tickets creados hoy: `query="created_at:'2025-10-17'"`

Consulta la [documentación de la API de Freshdesk](https://developers.freshdesk.com/api/) para más opciones.

## 🛠️ Scripts Disponibles

- `npm run dev` - Inicia el servidor de desarrollo
- `npm run build` - Compila la aplicación para producción
- `npm run preview` - Vista previa de la versión de producción

## 🔒 Seguridad

⚠️ **IMPORTANTE**: Nunca subas tu archivo `.env` al repositorio. El archivo `.gitignore` ya está configurado para ignorarlo.

## 📄 Paginación Automática

El dashboard implementa un sistema inteligente de paginación que **obtiene automáticamente todos tus tickets**, sin importar cuántos tengas:

### Proceso automático:

1. 🔍 Primera consulta para obtener el total
2. 🧮 Calcula cuántas páginas necesita (30 tickets por página)
3. ⚡ Obtiene todas las páginas en paralelo (máxima velocidad)
4. 📊 Muestra todos los tickets en el dashboard

### Ejemplo real:

```
📊 Total de tickets: 245
📄 Páginas a obtener: 9
⚡ Obteniendo páginas 2 a 9 en paralelo...
✅ Total obtenido: 245 de 245 tickets
```

**Ventaja:** Si tienes 500 tickets, el dashboard los obtendrá TODOS automáticamente, no solo los primeros 30.

## 📝 Notas

- El dashboard obtiene TODOS los tickets automáticamente mediante paginación
- La API de Freshdesk tiene límites de tasa (rate limiting)
- Para evitar problemas de CORS en producción, considera usar un proxy
- Los mensajes de progreso se muestran durante la carga

## 📚 Documentación Adicional

- [Documentación de Vue 3](https://vuejs.org/)
- [Documentación de Chart.js](https://www.chartjs.org/)
- [API de Freshdesk](https://developers.freshdesk.com/api/)
- Ver `INTEGRACION_API.md` para más detalles técnicos

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Por favor, abre un issue o pull request para cualquier mejora.
