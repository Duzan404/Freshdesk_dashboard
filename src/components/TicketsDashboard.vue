<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'
import { Bar } from 'vue-chartjs'
import {
  Chart as ChartJS,
  Title,
  Tooltip,
  Legend,
  BarElement,
  CategoryScale,
  LinearScale
} from 'chart.js'
import type { ChartOptions } from 'chart.js'

ChartJS.register(Title, Tooltip, Legend, BarElement, CategoryScale, LinearScale)

// Interfaces para los tickets
interface Ticket {
  id: number
  subject: string
  description?: string
  status: number // 2: Open, 3: Pending, 4: Resolved, 5: Closed
  priority: number
  type?: string
  created_at: string
  updated_at: string
  due_by?: string
  fr_due_by?: string
  is_escalated: boolean
  custom_fields?: Record<string, any>
  tags?: string[]
  group_id?: number
  responder_id?: number
  company_id?: number
}

// Interface para los agentes
interface Agent {
  id: number
  contact: {
    name: string
    email?: string
  }
  available: boolean
  occasional: boolean
  signature?: string
}

// Estados de tickets
const STATUS_OPEN = 2
const STATUS_PENDING = 3
const STATUS_RESOLVED = 4
const STATUS_CLOSED = 5

// Filtros
const dateRange = ref(30) // Por defecto: últimos 30 días
const groupBy = ref('Por semana')

// Opciones de rango de fechas (solo para tickets resueltos)
// Los tickets sin resolver (status 2 y 3) siempre se muestran todos
const dateRangeOptions = [
  { label: 'Últimos 7 días (resueltos)', value: 7 },
  { label: 'Últimos 30 días (resueltos)', value: 30 }
]

// Datos de tickets
const tickets = ref<Ticket[]>([])
const loading = ref(true)
const error = ref<string | null>(null)
const totalTickets = ref<number>(0)
const loadingMessage = ref('Cargando datos de tickets...')

// Datos de agentes
const agents = ref<Agent[]>([])
const loadingAgents = ref(false)

// Configuración de la API
const FRESHDESK_DOMAIN = import.meta.env.VITE_FRESHDESK_DOMAIN || 'surfrut.freshdesk.com'
const FRESHDESK_API_KEY = import.meta.env.VITE_FRESHDESK_API_KEY || ''

// Función para obtener tickets de Freshdesk con paginación
const fetchTickets = async (silent = false) => {
  try {
    if (!silent) {
      loading.value = true
    }
    error.value = null
    
    // Si no hay API key, mostrar error
    if (!FRESHDESK_API_KEY) {
      console.warn('⚠️ No se encontró VITE_FRESHDESK_API_KEY.')
      console.info('💡 Crea un archivo .env con: VITE_FRESHDESK_API_KEY=tu-api-key')
      error.value = 'No se ha configurado la API Key de Freshdesk'
      return
    }
    
    console.log('🔄 Iniciando obtención de tickets...')
    loadingMessage.value = 'Conectando con Freshdesk...'
    
    // Configuración de la API
    const headers = {
      'Authorization': 'Basic ' + btoa(FRESHDESK_API_KEY + ':X'),
      'Content-Type': 'application/json'
    }
    
    // Construir consulta:
    // - Tickets sin resolver (status 2 y 3): SIN filtro de fecha (siempre todos desde el inicio)
    // - Tickets resueltos (status 4): CON filtro de fecha (7 o 30 días)
    
    // Calcular fecha de hace X días para tickets resueltos
    const startDate = new Date()
    startDate.setDate(startDate.getDate() - dateRange.value)
    const startDateStr = startDate.toISOString().split('T')[0] // YYYY-MM-DD
    
    // Consulta: Tickets sin resolver (todos) + Tickets resueltos (últimos X días)
    const query = `(status:2%20OR%20status:3)%20OR%20(status:4%20AND%20created_at:>'${startDateStr}')`
    
    console.log(`📅 Filtro aplicado:`)
    console.log(`   - Sin resolver (status 2,3): TODOS desde siempre`)
    console.log(`   - Resueltos (status 4): desde ${startDateStr} (últimos ${dateRange.value} días)`)
    
    const baseUrl = `https://${FRESHDESK_DOMAIN}/api/v2/search/tickets?query="${query}"`
    
    // Primera llamada para obtener el total
    const firstPageUrl = `${baseUrl}&page=1`
    loadingMessage.value = 'Obteniendo primera página...'
    const firstResponse = await fetch(firstPageUrl, { method: 'GET', headers })
    
    if (!firstResponse.ok) {
      throw new Error(`Error HTTP: ${firstResponse.status}`)
    }
    
    const firstPageData = await firstResponse.json()
    const total = firstPageData.total || 0
    totalTickets.value = total
    
    // Calcular número de páginas (30 tickets por página)
    const ticketsPerPage = 30
    const totalPages = Math.ceil(total / ticketsPerPage)
    
    console.log(`📊 Total de tickets: ${total}`)
    console.log(`📄 Páginas a obtener: ${totalPages}`)
    
    // Almacenar los tickets de la primera página
    let allTickets: Ticket[] = firstPageData.results || []
    
    // Si hay más páginas, obtenerlas
    if (totalPages > 1) {
      console.log(`🔄 Obteniendo páginas 2 a ${totalPages}...`)
      loadingMessage.value = `Obteniendo ${totalPages} páginas (${total} tickets)...`
      
      // Crear array de promesas para las páginas restantes
      const pagePromises: Promise<Response>[] = []
      for (let page = 2; page <= totalPages; page++) {
        const pageUrl = `${baseUrl}&page=${page}`
        pagePromises.push(fetch(pageUrl, { method: 'GET', headers }))
      }
      
      // Ejecutar todas las llamadas en paralelo
      loadingMessage.value = `Descargando tickets... (${totalPages} páginas)`
      const responses = await Promise.all(pagePromises)
      
      // Procesar las respuestas
      for (let i = 0; i < responses.length; i++) {
        const response = responses[i]
        const pageNumber = i + 2
        
        if (response && response.ok) {
          const pageData = await response.json()
          const pageTickets = pageData.results || []
          allTickets = allTickets.concat(pageTickets)
          console.log(`✅ Página ${pageNumber}: ${pageTickets.length} tickets obtenidos`)
        } else if (response) {
          console.warn(`⚠️ Error al obtener página ${pageNumber}: ${response.status}`)
        } else {
          console.warn(`⚠️ Error al obtener página ${pageNumber}: respuesta no definida`)
        }
      }
    }
    
    tickets.value = allTickets
    
    console.log(`✅ Total obtenido: ${tickets.value.length} de ${totalTickets.value} tickets`)
    
  } catch (err) {
    const errorMessage = err instanceof Error ? err.message : 'Error desconocido'
    error.value = `Error al obtener tickets: ${errorMessage}`
    console.error('❌', error.value)
    
  } finally {
    if (!silent) {
      loading.value = false
    }
  }
}

// Función para obtener agentes de Freshdesk
const fetchAgents = async (silent = false) => {
  try {
    if (!silent) {
      loadingAgents.value = true
    }
    
    if (!FRESHDESK_API_KEY) {
      console.warn('⚠️ No se puede obtener agentes sin API key')
      return
    }
    
    console.log('👥 Obteniendo agentes...')
    
    const headers = {
      'Authorization': 'Basic ' + btoa(FRESHDESK_API_KEY + ':X'),
      'Content-Type': 'application/json'
    }
    
    const response = await fetch(`https://${FRESHDESK_DOMAIN}/api/v2/agents`, {
      method: 'GET',
      headers
    })
    
    if (!response.ok) {
      throw new Error(`Error HTTP: ${response.status}`)
    }
    
    agents.value = await response.json()
    console.log(`✅ Se obtuvieron ${agents.value.length} agentes`)
    
  } catch (err) {
    const errorMessage = err instanceof Error ? err.message : 'Error desconocido'
    console.error('❌ Error al obtener agentes:', errorMessage)
  } finally {
    if (!silent) {
      loadingAgents.value = false
    }
  }
}

// Función para agrupar tickets por fecha
const groupTicketsByPeriod = (ticketsData: Ticket[], period: string) => {
  const grouped: Record<string, { tickets: Ticket[]; timestamp: number }> = {}
  
  ticketsData.forEach(ticket => {
    const date = new Date(ticket.created_at)
    let key = ''
    let timestamp = 0
    
    if (period === 'Por día') {
      const dayStart = new Date(date.getFullYear(), date.getMonth(), date.getDate())
      timestamp = dayStart.getTime()
      key = dayStart.toLocaleDateString('es-ES', { month: 'short', day: 'numeric', year: 'numeric' })
    } else if (period === 'Por semana') {
      // Calcular inicio de la semana (domingo)
      const weekStart = new Date(date)
      weekStart.setDate(date.getDate() - date.getDay())
      weekStart.setHours(0, 0, 0, 0)
      timestamp = weekStart.getTime()
      key = weekStart.toLocaleDateString('es-ES', { month: 'short', day: 'numeric', year: 'numeric' })
    } else { // Por mes
      const monthStart = new Date(date.getFullYear(), date.getMonth(), 1)
      timestamp = monthStart.getTime()
      key = monthStart.toLocaleDateString('es-ES', { month: 'long', year: 'numeric' })
    }
    
    if (!grouped[key]) {
      grouped[key] = { tickets: [], timestamp }
    }
    grouped[key]!.tickets.push(ticket)
  })
  
  return grouped
}

// Calcular métricas
const metrics = computed(() => {
  const total = tickets.value.length
  const resolved = tickets.value.filter(t => t.status === STATUS_RESOLVED || t.status === STATUS_CLOSED).length
  const unresolved = tickets.value.filter(t => t.status === STATUS_OPEN || t.status === STATUS_PENDING).length
  
  return [
    {
      label: 'Tickets creados',
      value: total,
    },
    {
      label: 'Tickets resueltos',
      value: resolved,
    },
    {
      label: 'Tickets sin resolver',
      value: unresolved
    }
  ]
})

// Función para generar color basado en el nombre
const getColorForAgent = (name: string): string => {
  const colors = [
    { bg: '#EF4444', light: '#FEE2E2' }, // Rojo
    { bg: '#F59E0B', light: '#FEF3C7' }, // Ámbar
    { bg: '#10B981', light: '#D1FAE5' }, // Verde
    { bg: '#3B82F6', light: '#DBEAFE' }, // Azul
    { bg: '#8B5CF6', light: '#EDE9FE' }, // Violeta
    { bg: '#EC4899', light: '#FCE7F3' }, // Rosa
    { bg: '#14B8A6', light: '#CCFBF1' }, // Teal
    { bg: '#F97316', light: '#FFEDD5' }  // Naranja
  ]
  
  // Usar el código de caracteres del nombre para seleccionar un color
  const hash = name.split('').reduce((acc, char) => acc + char.charCodeAt(0), 0)
  const index = hash % colors.length
  return colors[index]!.bg
}

// Calcular tickets resueltos por agente
const ticketsByAgent = computed(() => {
  // Solo considerar tickets resueltos (status 4)
  const resolvedTickets = tickets.value.filter(t => t.status === STATUS_RESOLVED)
  
  // Agrupar por agente
  const agentStats: Record<number, { agent: Agent | null; count: number }> = {}
  
  resolvedTickets.forEach(ticket => {
    if (ticket.responder_id) {
      if (!agentStats[ticket.responder_id]) {
        const agent = agents.value.find(a => a.id === ticket.responder_id)
        agentStats[ticket.responder_id] = {
          agent: agent || null,
          count: 0
        }
      }
      agentStats[ticket.responder_id]!.count++
    }
  })
  
  // Convertir a array y ordenar por cantidad de tickets (mayor a menor)
  const sortedAgents = Object.entries(agentStats)
    .map(([agentId, data]) => ({
      agentId: parseInt(agentId),
      agentName: data.agent?.contact.name || `Agente #${agentId}`,
      ticketsResolved: data.count,
      email: data.agent?.contact.email || ''
    }))
    .sort((a, b) => b.ticketsResolved - a.ticketsResolved)
  
  // Calcular el máximo para los porcentajes
  const maxTickets = sortedAgents[0]?.ticketsResolved || 1
  
  // Agregar ranking, porcentaje y color
  return sortedAgents.map((agent, index) => ({
    ...agent,
    rank: index + 1,
    percentage: Math.round((agent.ticketsResolved / maxTickets) * 100),
    color: getColorForAgent(agent.agentName)
  }))
})

// Datos del gráfico de barras
const chartData = computed(() => {
  const grouped = groupTicketsByPeriod(tickets.value, groupBy.value)
  
  // Ordenar por timestamp de más antigua a más reciente
  const sortedEntries = Object.entries(grouped).sort((a, b) => {
    return a[1].timestamp - b[1].timestamp
  })
  
  // Tomar las últimas 5 semanas/días/meses (más recientes)
  const recentEntries = sortedEntries.slice(-5)
  const recentKeys = recentEntries.map(([key]) => key)
  
  const unresolvedData = recentEntries.map(([, data]) => {
    return data.tickets.filter(t => t.status === STATUS_OPEN || t.status === STATUS_PENDING).length
  })
  
  const createdData = recentEntries.map(([, data]) => {
    return data.tickets.length
  })
  
  const resolvedData = recentEntries.map(([, data]) => {
    return data.tickets.filter(t => t.status === STATUS_RESOLVED || t.status === STATUS_CLOSED).length
  })
  
  return {
    labels: recentKeys,
    datasets: [
      {
        label: 'Total unresolved tickets',
        backgroundColor: '#FDB777',
        data: unresolvedData
      },
      {
        label: 'Total de tickets creados',
        backgroundColor: '#3B82F6',
        data: createdData
      },
      {
        label: 'Total de tickets resueltos',
        backgroundColor: '#10B981',
        data: resolvedData
      }
    ]
  }
})

const chartOptions: ChartOptions<'bar'> = {
  responsive: true,
  maintainAspectRatio: false,
  plugins: {
    legend: {
      position: 'right',
      align: 'center',
      labels: {
        usePointStyle: true,
        pointStyle: 'rect',
        padding: 15,
        font: {
          size: 12
        }
      }
    },
    tooltip: {
      mode: 'index',
      intersect: false
    }
  },
  scales: {
    x: {
      grid: {
        display: false
      }
    },
    y: {
      beginAtZero: true,
      grid: {
        color: '#E5E7EB'
      },
      ticks: {
        stepSize: 10
      }
    }
  }
}

// Referencias para los intervalos
let autoScrollInterval: number | null = null
let dataRefreshInterval: number | null = null

// Función para realizar auto-scroll (de arriba hacia abajo)
const performAutoScroll = () => {
  console.log('🔄 Realizando auto-scroll para mantener activa la pantalla...')
  
  // Scroll hasta abajo de manera suave
  window.scrollTo({
    top: document.documentElement.scrollHeight,
    behavior: 'smooth'
  })
  
  // Después de 2 segundos, volver arriba
  setTimeout(() => {
    window.scrollTo({
      top: 0,
      behavior: 'smooth'
    })
  }, 2000)
}

// Función para actualizar datos (actualización silenciosa en segundo plano)
const refreshData = () => {
  console.log('🔄 Actualizando datos automáticamente en segundo plano...')
  fetchTickets(true) // silent = true (no muestra spinner)
  fetchAgents(true) // silent = true (no muestra spinner)
}

// Cargar datos al montar el componente
onMounted(() => {
  // Carga inicial de datos
  fetchTickets()
  fetchAgents()
  
  // Configurar auto-scroll cada 5 minutos (300000 ms)
  autoScrollInterval = window.setInterval(() => {
    performAutoScroll()
  }, 300000) // 5 minutos
  
  // Configurar actualización automática de datos cada 30 segundos (30000 ms)
  dataRefreshInterval = window.setInterval(() => {
    refreshData()
  }, 30000) // 30 segundos
  
  console.log('✅ Auto-scroll configurado (cada 5 minutos)')
  console.log('✅ Actualización automática de datos configurada (cada 30 segundos)')
})

// Limpiar intervalos al desmontar el componente
onUnmounted(() => {
  if (autoScrollInterval !== null) {
    clearInterval(autoScrollInterval)
    console.log('🛑 Auto-scroll detenido')
  }
  
  if (dataRefreshInterval !== null) {
    clearInterval(dataRefreshInterval)
    console.log('🛑 Actualización automática de datos detenida')
  }
})
</script>

<template>
  <div class="dashboard">
    <!-- Mensaje de error -->
    <div v-if="error && !loading" class="error-message">
      <span class="error-icon">⚠️</span>
      <div>
        <p>{{ error }}</p>
        <p class="error-hint">Por favor, verifica tu conexión o configuración de API</p>
      </div>
    </div>

    <!-- Indicador de carga -->
    <div v-if="loading" class="loading">
      <div class="spinner"></div>
      <p>{{ loadingMessage }}</p>
    </div>

    <!-- Contenido del dashboard -->
    <div v-else>

    <!-- Gráfico de barras -->
    <div class="chart-section">
      <div class="chart-header">
        <div class="chart-title-section">
          <h2>GRAFICO DE TICKETS</h2>
          <div class="metrics-summary">
            <div class="metric-item" v-for="metric in metrics" :key="metric.label">
              <span class="metric-label-inline">{{ metric.label }}:</span>
              <span class="metric-value-inline">{{ metric.value }}</span>
            </div>
          </div>
        </div>
        <div class="chart-filters-group">
          <div class="chart-filter">
            <span>Período:</span>
            <select v-model.number="dateRange" @change="() => fetchTickets(false)">
              <option v-for="option in dateRangeOptions" :key="option.value" :value="option.value">
                {{ option.label }}
              </option>
            </select>
          </div>
          <div class="chart-filter">
            <span>Agrupar por:</span>
            <select v-model="groupBy">
              <option>Por semana</option>
              <option>Por día</option>
              <option>Por mes</option>
            </select>
          </div>
        </div>
      </div>
      <div class="chart-container">
        <Bar :data="chartData" :options="chartOptions" />
      </div>
    </div>

    <!-- Tickets resueltos por agente -->
    <div class="agents-section">
      
      <div v-if="ticketsByAgent.length === 0 && !loadingAgents" class="no-data">
        <div class="no-data-icon">📭</div>
        <p>No hay datos de agentes disponibles</p>
        <span class="no-data-hint">Verifica que los tickets tengan agentes asignados</span>
      </div>

      <div v-else class="agents-grid">
        <div 
          v-for="agentData in ticketsByAgent" 
          :key="agentData.agentId"
          class="agent-card"
          :class="{ 'top-performer': agentData.rank <= 3 }"
        >
          <!-- Badge de ranking -->
          <div class="rank-badge" :class="`rank-${agentData.rank}`" v-if="agentData.rank <= 3">
            <span v-if="agentData.rank === 1">🥇</span>
            <span v-else-if="agentData.rank === 2">🥈</span>
            <span v-else>🥉</span>
          </div>
          <div class="rank-number" v-else>
            #{{ agentData.rank }}
          </div>
          
          <div class="agent-content">
            <div class="agent-header">
              <div class="agent-avatar" :style="{ backgroundColor: agentData.color }">
                {{ agentData.agentName.charAt(0).toUpperCase() }}
              </div>
              <div class="agent-details">
                <h3 class="agent-name">{{ agentData.agentName }}</h3>
                <p class="agent-meta">
                  <span class="agent-id">ID: {{ agentData.agentId }}</span>
                  <span v-if="agentData.email" class="agent-email">{{ agentData.email }}</span>
                  <span class="stat-number">{{ agentData.ticketsResolved }} tickets resueltos</span>
                </p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    </div>
  </div>
</template>

<style scoped>
.dashboard {
  padding: 20px;
  background: #f5f5f5;
  min-height: 100vh;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
}

/* Nota informativa */
.filter-note {
  background: #EFF6FF;
  border: 1px solid #BFDBFE;
  border-left: 4px solid #3B82F6;
  padding: 12px 16px;
  border-radius: 6px;
  margin-bottom: 20px;
  display: flex;
  align-items: center;
  gap: 10px;
}

.note-icon {
  font-size: 18px;
  flex-shrink: 0;
}

.note-text {
  font-size: 13px;
  color: #1E40AF;
  line-height: 1.4;
}

/* Información Total */
.total-info {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 12px 20px;
  border-radius: 8px;
  margin-bottom: 20px;
  display: flex;
  align-items: center;
  gap: 10px;
  box-shadow: 0 2px 8px rgba(102, 126, 234, 0.3);
}

.total-icon {
  font-size: 20px;
}

.total-text {
  font-size: 14px;
  flex: 1;
}

.total-text strong {
  font-size: 18px;
  font-weight: 600;
}

.total-loaded {
  font-size: 13px;
  opacity: 0.9;
  font-style: italic;
}

/* Métricas */
.metrics-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 15px;
  margin-bottom: 20px;
}

.metric-card {
  background: white;
  padding: 24px;
  border-radius: 8px;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}

.metric-label {
  font-size: 13px;
  color: #666;
  margin-bottom: 12px;
}

.metric-value-row {
  display: flex;
  align-items: center;
  gap: 12px;
}

.metric-value {
  font-size: 32px;
  font-weight: 600;
  color: #1a1a1a;
}

.metric-change {
  font-size: 14px;
  font-weight: 500;
  padding: 4px 0;
}

.metric-change.positive {
  color: #10B981;
}

.metric-change.negative {
  color: #EF4444;
}

/* Gráfico */
.chart-section {
  background: white;
  padding: 24px;
  border-radius: 8px;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
  margin-bottom: 20px;
}

.chart-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
}

.chart-header h2 {
  font-size: 16px;
  font-weight: 600;
  margin: 0;
  color: #1a1a1a;
}

.chart-title-section {
  display: flex;
  align-items: center;
  gap: 30px;
}

.metrics-summary {
  display: flex;
  align-items: center;
  gap: 20px;
}

.metric-item {
  display: flex;
  align-items: baseline;
  gap: 6px;
  padding: 8px 16px;
  background: linear-gradient(135deg, #f8f9fa 0%, #e9ecef 100%);
  border-radius: 8px;
  border: 1px solid #dee2e6;
  transition: all 0.2s ease;
}

.metric-item:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
  border-color: #ced4da;
}

.metric-label-inline {
  font-size: 13px;
  font-weight: 500;
  color: #495057;
  white-space: nowrap;
}

.metric-value-inline {
  font-size: 18px;
  font-weight: 700;
  color: #212529;
}

.chart-filters-group {
  display: flex;
  align-items: center;
  gap: 20px;
}

.chart-filter {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 14px;
  color: #666;
}

.chart-filter span {
  white-space: nowrap;
}

.chart-filter select {
  border: 1px solid #E5E7EB;
  background: white;
  color: #3B82F6;
  cursor: pointer;
  outline: none;
  font-weight: 500;
  padding: 6px 12px;
  border-radius: 6px;
  font-size: 13px;
  transition: all 0.2s;
}

.chart-filter select:hover {
  border-color: #3B82F6;
  background: #EFF6FF;
}

.chart-filter select:focus {
  border-color: #3B82F6;
  box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.1);
}

.chart-container {
  height: 400px;
  margin-bottom: 15px;
}

.chart-footer {
  text-align: center;
  color: #666;
  font-size: 13px;
  padding-top: 10px;
  border-top: 1px solid #E5E7EB;
}

/* Tabs */
.tabs {
  display: flex;
  gap: 5px;
  background: white;
  padding: 5px;
  border-radius: 8px;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}

.tab {
  flex: 1;
  padding: 12px 20px;
  border: none;
  background: transparent;
  cursor: pointer;
  font-size: 14px;
  font-weight: 500;
  color: #666;
  border-radius: 6px;
  transition: all 0.2s;
}

.tab.active {
  background: #f0f0f0;
  color: #1a1a1a;
}

.tab:hover {
  background: #f8f8f8;
}

/* Error Message */
.error-message {
  background: #FEF2F2;
  border: 1px solid #FCA5A5;
  border-radius: 8px;
  padding: 16px 20px;
  margin-bottom: 20px;
  display: flex;
  align-items: center;
  gap: 12px;
}

.error-icon {
  font-size: 24px;
}

.error-message p {
  margin: 0;
  color: #991B1B;
  font-size: 14px;
  line-height: 1.5;
}

.error-hint {
  color: #DC2626 !important;
  font-weight: 500;
  margin-top: 4px !important;
}

/* Loading */
.loading {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-height: 400px;
  gap: 20px;
}

.spinner {
  width: 50px;
  height: 50px;
  border: 4px solid #f3f3f3;
  border-top: 4px solid #3B82F6;
  border-radius: 50%;
  animation: spin 1s linear infinite;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

.loading p {
  color: #666;
  font-size: 16px;
}

/* Sección de Agentes */
.agents-section {
  background: white;
  padding: 32px;
  border-radius: 12px;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
  margin-top: 20px;
}

.section-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 28px;
  padding-bottom: 20px;
  border-bottom: 2px solid #F3F4F6;
}

.header-content h2 {
  font-size: 22px;
  font-weight: 700;
  margin: 0 0 6px 0;
  color: #1a1a1a;
}

.header-subtitle {
  font-size: 14px;
  color: #6B7280;
  margin: 0;
}

.loading-badge {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 8px 16px;
  background: #EFF6FF;
  border-radius: 20px;
  font-size: 13px;
  color: #3B82F6;
  font-weight: 500;
}

.loading-spinner-small {
  width: 14px;
  height: 14px;
  border: 2px solid #BFDBFE;
  border-top: 2px solid #3B82F6;
  border-radius: 50%;
  animation: spin 0.8s linear infinite;
}

.no-data {
  text-align: center;
  padding: 60px 20px;
}

.no-data-icon {
  font-size: 64px;
  margin-bottom: 16px;
}

.no-data p {
  font-size: 16px;
  color: #6B7280;
  margin: 0 0 8px 0;
  font-weight: 500;
}

.no-data-hint {
  font-size: 14px;
  color: #9CA3AF;
}

.agents-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
  gap: 20px;
}

.agent-card {
  background: linear-gradient(135deg, #FFFFFF 0%, #F9FAFB 100%);
  border: 2px solid #E5E7EB;
  border-radius: 12px;
  padding: 0;
  position: relative;
  overflow: hidden;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  cursor: pointer;
}

.agent-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 12px 24px rgba(0, 0, 0, 0.12);
  border-color: #3B82F6;
}

.agent-card.top-performer {
  border-width: 2px;
  border-color: #FBBF24;
  box-shadow: 0 4px 12px rgba(251, 191, 36, 0.2);
}

.agent-card.top-performer:hover {
  border-color: #F59E0B;
  box-shadow: 0 12px 24px rgba(251, 191, 36, 0.3);
}

/* Badges de ranking */
.rank-badge {
  position: absolute;
  top: 12px;
  right: 12px;
  width: 36px;
  height: 36px;
  background: white;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 20px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.15);
  z-index: 10;
}

.rank-number {
  position: absolute;
  top: 12px;
  right: 12px;
  padding: 4px 12px;
  background: #F3F4F6;
  border-radius: 12px;
  font-size: 13px;
  font-weight: 600;
  color: #6B7280;
}

.agent-content {
  padding: 24px;
}

.agent-header {
  display: flex;
  align-items: center;
  gap: 16px;
  margin-bottom: 20px;
}

.agent-avatar {
  width: 56px;
  height: 56px;
  border-radius: 50%;
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 24px;
  font-weight: 700;
  flex-shrink: 0;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
}

.agent-details {
  flex: 1;
  min-width: 0;
}

.agent-name {
  font-size: 17px;
  font-weight: 600;
  color: #1a1a1a;
  margin: 0 0 6px 0;
  line-height: 1.2;
}

.agent-meta {
  display: flex;
  flex-direction: column;
  gap: 8px;
  margin: 0;
}

.agent-id {
  font-size: 12px;
  color: #9CA3AF;
  font-weight: 500;
}

.agent-email {
  font-size: 11px;
  color: #6B7280;
  font-style: italic;
}

.agent-stats-section {
  margin-top: 16px;
  padding-top: 16px;
  border-top: 1px solid #F3F4F6;
}

.stat-row {
  margin-bottom: 12px;
}

.stat-main {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.stat-number {
  font-size: 14px;
  font-weight: 700;
  color: #059669;
  background: linear-gradient(135deg, #D1FAE5 0%, #A7F3D0 100%);
  padding: 6px 12px;
  border-radius: 6px;
  border: 1px solid #6EE7B7;
  display: inline-block;
  line-height: 1;
}

.stat-label {
  font-size: 11px;
  color: #6B7280;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  font-weight: 600;
}

/* Responsive */
@media (max-width: 1200px) {
  .metrics-grid {
    grid-template-columns: repeat(2, 1fr);
  }
  
  .agents-grid {
    grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  }
}

@media (max-width: 768px) {
  .metrics-grid {
    grid-template-columns: 1fr;
  }
  
  .chart-header {
    flex-direction: column;
    align-items: flex-start;
    gap: 15px;
  }
  
  .chart-title-section {
    flex-direction: column;
    align-items: flex-start;
    gap: 15px;
    width: 100%;
  }
  
  .metrics-summary {
    flex-direction: column;
    align-items: flex-start;
    gap: 10px;
    width: 100%;
  }
  
  .metric-item {
    width: 100%;
    justify-content: space-between;
  }
  
  .chart-filters-group {
    flex-direction: column;
    align-items: flex-start;
    gap: 10px;
    width: 100%;
  }
  
  .chart-filter {
    width: 100%;
  }
  
  .chart-filter select {
    flex: 1;
    width: 100%;
  }
  
  .agents-section {
    padding: 20px;
  }
  
  .section-header {
    flex-direction: column;
    align-items: flex-start;
    gap: 12px;
  }
  
  .header-content h2 {
    font-size: 18px;
  }
  
  .agents-grid {
    grid-template-columns: 1fr;
  }
  
  .agent-card {
    padding: 0;
  }
  
  .agent-content {
    padding: 20px;
  }
  
  .agent-avatar {
    width: 48px;
    height: 48px;
    font-size: 20px;
  }
  
  .stat-number {
    font-size: 28px;
  }
}
</style>

