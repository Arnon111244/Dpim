<template>
  <VCard class="map-page elevation-0">
    <!-- Header -->
    <VCardTitle class="d-flex align-center pa-4 bg-gradient-primary">
      <VAvatar color="white" size="40" class="me-3">
        <VIcon icon="ri-route-line" color="primary" size="24" />
      </VAvatar>
      <div>
        <div class="text-h6 font-weight-bold">ระบบแผนที่และคำนวณระยะทาง</div>
        <div class="text-caption text-grey-lighten-1">วางแผนเส้นทางและคำนวณระยะทางอัจฉริยะ</div>
      </div>
      <VSpacer />

      <!-- Action Buttons -->
      <div class="d-flex gap-2 align-center">
        <!-- Map Style Selector -->
        <VMenu>
          <template #activator="{ props }">
            <VBtn icon v-bind="props" variant="text" color="white">
              <VIcon icon="ri-layout-grid-line" />
              <VTooltip activator="parent" location="bottom">เปลี่ยนรูปแบบแผนที่</VTooltip>
            </VBtn>
          </template>
          <VList density="compact">
            <VListItem @click="changeMapStyle('streets')" :active="mapStyle === 'streets'">
              <template #prepend>
                <VIcon icon="ri-road-map-line" />
              </template>
              <VListItemTitle>แผนที่ถนน</VListItemTitle>
            </VListItem>
            <VListItem @click="changeMapStyle('satellite')" :active="mapStyle === 'satellite'">
              <template #prepend>
                <VIcon icon="ri-global-line" />
              </template>
              <VListItemTitle>ดาวเทียม</VListItemTitle>
            </VListItem>
            <VListItem @click="changeMapStyle('dark')" :active="mapStyle === 'dark'">
              <template #prepend>
                <VIcon icon="ri-moon-line" />
              </template>
              <VListItemTitle>โหมดมืด</VListItemTitle>
            </VListItem>
          </VList>
        </VMenu>

        <!-- Fit Bounds -->
        <VBtn icon variant="text" color="white" @click="fitBounds" :disabled="points.length === 0">
          <VIcon icon="ri-focus-3-line" />
          <VTooltip activator="parent" location="bottom">ปรับมุมมองแผนที่</VTooltip>
        </VBtn>

        <!-- Undo -->
        <VBtn icon variant="text" color="white" :disabled="!canUndo" @click="undo">
          <VIcon icon="ri-arrow-go-back-line" />
          <VTooltip activator="parent" location="bottom">ย้อนกลับ (Ctrl+Z)</VTooltip>
        </VBtn>

        <!-- Redo -->
        <VBtn icon variant="text" color="white" :disabled="!canRedo" @click="redo">
          <VIcon icon="ri-arrow-go-forward-line" />
          <VTooltip activator="parent" location="bottom">ทำซ้ำ (Ctrl+Y)</VTooltip>
        </VBtn>

        <!-- Export -->
        <VBtn icon variant="text" color="white" @click="exportRoute" :disabled="points.length === 0">
          <VIcon icon="ri-download-line" />
          <VTooltip activator="parent" location="bottom">ส่งออกเส้นทาง</VTooltip>
        </VBtn>
      </div>
    </VCardTitle>

    <VDivider />

    <VCardText class="pa-0">
      <!-- Search Section -->
      <div class="search-section pa-4 bg-surface">
        <VRow>
          <VCol cols="12" md="8">
            <VTextField v-model="searchQuery" label="ค้นหาสถานที่"
              placeholder="ลองค้นหา 'สยามพารากอน', 'สนามบินสุวรรณภูมิ', 'จตุจักร'..."
              prepend-inner-icon="ri-search-line" :loading="isSearching" @keyup.enter="searchLocation"
              @input="searchLocation" clearable variant="outlined" density="comfortable" hide-details />

            <!-- Search Results Dropdown -->
            <VExpandTransition>
              <VCard v-if="showSearchResults && searchResults.length > 0" class="search-results mt-2 elevation-8">
                <VList density="compact">
                  <VListItem v-for="(result, index) in searchResults" :key="index" @click="selectSearchResult(result)"
                    class="search-result-item">
                    <template #prepend>
                      <VAvatar color="primary" variant="tonal" size="40">
                        <VIcon :icon="getAddressIcon(result)" />
                      </VAvatar>
                    </template>

                    <VListItemTitle class="text-subtitle-2 font-weight-medium">
                      {{ result.display_name }}
                    </VListItemTitle>
                    <VListItemSubtitle v-if="result.address" class="text-caption">
                      <VIcon icon="ri-map-pin-2-line" size="12" class="me-1" />
                      <span v-if="result.address.road">{{ result.address.road }}</span>
                      <span v-if="result.address.city || result.address.town || result.address.village">
                        , {{ result.address.city || result.address.town || result.address.village }}
                      </span>
                    </VListItemSubtitle>

                    <template #append>
                      <VIcon icon="ri-add-circle-line" color="primary" />
                    </template>
                  </VListItem>
                </VList>
              </VCard>
            </VExpandTransition>
          </VCol>

          <VCol cols="12" md="3">
            <div class="d-flex gap-2">
              <VBtn color="primary" :loading="isCalculatingRoute" :disabled="points.length < 2"
                @click="calculateOptimalRoute" variant="flat" size="large" block>
                <VIcon start icon="ri-route-line" />
                คำนวณเส้นทาง
              </VBtn>
              <VBtn color="error" variant="outlined" @click="clearAll" :disabled="points.length === 0" size="large">
                <VIcon icon="ri-delete-bin-line" />
                <VTooltip activator="parent" location="bottom">ล้างทั้งหมด</VTooltip>
              </VBtn>
            </div>
          </VCol>
        </VRow>
      </div>

      <!-- Map and Points Section -->
      <VRow class="ma-0">
        <!-- Map -->
        <VCol cols="12" lg="8" class="pa-4">
          <VCard class="map-card elevation-4">
            <div ref="mapContainer" class="map-container">
              <div v-if="!map" class="map-loading">
                <VProgressCircular indeterminate color="primary" size="64" width="6" />
                <p class="mt-4 text-h6 font-weight-medium">กำลังโหลดแผนที่...</p>
                <p class="text-caption text-grey">โปรดรอสักครู่</p>
              </div>
            </div>

            <!-- Map Overlay Info -->
            <div class="map-overlay" v-if="points.length > 0">
              <VChip color="white" class="elevation-4">
                <VIcon start icon="ri-map-pin-line" color="primary" />
                <strong>{{ points.length }}</strong> จุด
              </VChip>
              <VChip v-if="totalDistance > 0" color="white" class="elevation-4 ml-2">
                <VIcon start icon="ri-route-line" color="success" />
                <strong>{{ formatDistance(totalDistance) }}</strong>
              </VChip>
            </div>
          </VCard>
        </VCol>

        <!-- Sidebar -->
        <VCol cols="12" lg="4" class="pa-4">
          <!-- Points Card -->
          <VCard class="points-card mb-4 elevation-2">
            <VCardTitle class="d-flex align-center py-3 bg-primary-subtle">
              <VIcon icon="ri-map-pin-user-line" class="me-2" size="22" color="primary" />
              <span class="text-subtitle-1 font-weight-bold">จุดที่เลือก</span>
              <VSpacer />
              <VChip size="small" color="primary" variant="flat">
                {{ points.length }} จุด
              </VChip>
            </VCardTitle>

            <VDivider />

            <VCardText class="pa-0" style="max-block-size: 350px; overflow-y: auto;">
              <VList v-if="points.length > 0" density="compact" class="py-0">
                <VListItem v-for="(point, index) in points" :key="point.id" class="point-item py-3"
                  :class="{ 'selected-point': selectedPoint?.id === point.id }" draggable="true"
                  @dragstart="onDragStart(index)" @dragover="onDragOver" @drop="onDrop(index)"
                  @click="selectedPoint = point; point.marker.openPopup()">
                  <template #prepend>
                    <VAvatar :color="point.color" size="36" class="mr-3">
                      <span class="text-subtitle-2 font-weight-bold text-white">{{ Number(index) + 1 }}</span>
                    </VAvatar>
                  </template>

                  <VListItemTitle class="text-subtitle-2 font-weight-medium mb-1">
                    {{ point.name }}
                  </VListItemTitle>
                  <VListItemSubtitle class="text-caption text-grey">
                    <VIcon icon="ri-map-pin-2-line" size="12" class="mr-1" />
                    {{ point.lat.toFixed(4) }}, {{ point.lng.toFixed(4) }}
                  </VListItemSubtitle>

                  <template #append>
                    <div class="d-flex gap-1">
                      <VBtn icon="ri-eye-line" size="x-small" color="primary" variant="text"
                        @click.stop="map?.setView([point.lat, point.lng], 16); point.marker.openPopup()">
                        <VIcon icon="ri-eye-line" />
                        <VTooltip activator="parent" location="top">ดูบนแผนที่</VTooltip>
                      </VBtn>
                      <VBtn icon="ri-delete-bin-line" size="x-small" color="error" variant="text"
                        @click.stop="removePoint(point.id)">
                        <VIcon icon="ri-delete-bin-line" />
                        <VTooltip activator="parent" location="top">ลบจุด</VTooltip>
                      </VBtn>
                    </div>
                  </template>
                </VListItem>
              </VList>

              <VEmptyState v-else icon="ri-map-pin-add-line" title="ยังไม่มีจุดที่เลือก"
                text="คลิกบนแผนที่เพื่อเพิ่มจุด หรือค้นหาสถานที่" class="my-8">
                <template #actions>
                  <VBtn color="primary" variant="flat" size="small" @click="map?.setView([13.7563, 100.5018], 12)">
                    <VIcon start icon="ri-focus-3-line" />
                    กลับไปที่กรุงเทพฯ
                  </VBtn>
                </template>
              </VEmptyState>
            </VCardText>
          </VCard>

          <!-- Distance Info Card -->
          <VCard v-if="points.length > 1" class="distance-card elevation-2">
            <VCardTitle class="d-flex align-center py-3 bg-primary-subtle">
              <VIcon icon="ri-route-line" class="me-2" size="22" color="primary" />
              <span class="text-subtitle-1 font-weight-bold">รายละเอียดเส้นทาง</span>
              <VSpacer />
              <VChip v-if="isCalculatingRoute" size="small" color="info" variant="flat">
                <VProgressCircular indeterminate size="14" width="2" class="mr-2" />
                กำลังคำนวณ...
              </VChip>
            </VCardTitle>

            <VDivider />

            <VCardText class="pa-3" style="max-block-size: 300px; overflow-y: auto;">
              <!-- Route Segments -->
              <div v-if="routeSegments.length > 0" class="mb-3">
                <VList density="compact" class="route-list py-0">
                  <VListItem v-for="(segment, index) in routeSegments" :key="index"
                    class="route-segment px-2 py-2 mb-2 rounded-lg">
                    <template #prepend>
                      <div class="d-flex align-center">
                        <VAvatar :color="segment.from.color" size="28" variant="flat">
                          <span class="text-caption font-weight-bold text-white">{{ Number(index) + 1 }}</span>
                        </VAvatar>
                        <VIcon icon="ri-arrow-right-line" class="mx-2 text-grey" size="18" />
                        <VAvatar :color="segment.to.color" size="28" variant="flat">
                          <span class="text-caption font-weight-bold text-white">{{ Number(index) + 2 }}</span>
                        </VAvatar>
                      </div>
                    </template>

                    <VListItemTitle class="text-body-2 font-weight-medium">
                      {{ segment.from.name }}
                    </VListItemTitle>
                    <VListItemSubtitle class="text-caption">
                      ไป {{ segment.to.name }}
                    </VListItemSubtitle>

                    <template #append>
                      <VChip size="small" color="primary" variant="flat">
                        {{ formatDistance(segment.distance) }}
                      </VChip>
                    </template>
                  </VListItem>
                </VList>
              </div>

              <VDivider class="my-3" />

              <!-- Total Distance -->
              <div class="total-distance-section pa-4 rounded-xl bg-gradient-primary-soft">
                <div class="d-flex align-center justify-space-between">
                  <div class="d-flex align-center">
                    <VAvatar color="primary" size="48" class="mr-3">
                      <VIcon icon="ri-flag-line" size="28" />
                    </VAvatar>
                    <div>
                      <div class="text-caption text-grey-darken-1 mb-1">ระยะทางรวมทั้งหมด</div>
                      <div class="text-h5 font-weight-bold text-primary">
                        {{ formatDistance(totalDistance) }}
                      </div>
                    </div>
                  </div>
                  <VChip color="success" variant="flat">
                    <VIcon start icon="ri-check-line" size="16" />
                    เสร็จสิ้น
                  </VChip>
                </div>
              </div>
            </VCardText>
          </VCard>

          <!-- Instructions Card -->
          <VCard v-if="points.length === 0" class="instructions-card elevation-2" variant="tonal" color="info">
            <VCardText class="pa-4">
              <div class="d-flex align-start mb-3">
                <VAvatar color="info" size="40" class="mr-3">
                  <VIcon icon="ri-lightbulb-line" size="24" />
                </VAvatar>
                <div>
                  <div class="text-h6 font-weight-bold mb-2">💡 วิธีใช้งาน</div>
                  <div class="text-body-2">เริ่มต้นใช้งานได้ง่ายๆ ด้วยขั้นตอนเหล่านี้</div>
                </div>
              </div>

              <VList density="compact" class="bg-transparent">
                <VListItem class="px-0">
                  <template #prepend>
                    <VAvatar color="info" size="24" variant="tonal">
                      <span class="text-caption font-weight-bold">1</span>
                    </VAvatar>
                  </template>
                  <VListItemTitle class="text-body-2">คลิกบนแผนที่เพื่อเพิ่มจุด</VListItemTitle>
                </VListItem>

                <VListItem class="px-0">
                  <template #prepend>
                    <VAvatar color="info" size="24" variant="tonal">
                      <span class="text-caption font-weight-bold">2</span>
                    </VAvatar>
                  </template>
                  <VListItemTitle class="text-body-2">ค้นหาสถานที่เพื่อเพิ่มจุดโดยอัตโนมัติ</VListItemTitle>
                </VListItem>

                <VListItem class="px-0">
                  <template #prepend>
                    <VAvatar color="info" size="24" variant="tonal">
                      <span class="text-caption font-weight-bold">3</span>
                    </VAvatar>
                  </template>
                  <VListItemTitle class="text-body-2">ลากจุดในรายการเพื่อจัดเรียงลำดับ</VListItemTitle>
                </VListItem>

                <VListItem class="px-0">
                  <template #prepend>
                    <VAvatar color="info" size="24" variant="tonal">
                      <span class="text-caption font-weight-bold">4</span>
                    </VAvatar>
                  </template>
                  <VListItemTitle class="text-body-2">กด "คำนวณเส้นทาง" เพื่อดูผลลัพธ์</VListItemTitle>
                </VListItem>
              </VList>

              <VDivider class="my-3" />

              <div class="d-flex align-center">
                <VIcon icon="ri-keyboard-line" size="18" class="mr-2 text-info" />
                <div class="text-caption text-grey-darken-1">
                  <strong>Ctrl+Z</strong> ย้อนกลับ • <strong>Ctrl+Y</strong> ทำซ้ำ
                </div>
              </div>
            </VCardText>
          </VCard>
        </VCol>
      </VRow>
    </VCardText>
  </VCard>

  <!-- Snackbar -->
  <VSnackbar v-model="snackbar.show" :color="snackbar.color" :timeout="3000" location="bottom right" class="mb-4">
    <div class="d-flex align-center">
      <VIcon :icon="snackbar.color === 'success' ? 'ri-checkbox-circle-line' :
        snackbar.color === 'error' ? 'ri-error-warning-line' :
          snackbar.color === 'warning' ? 'ri-alert-line' : 'ri-information-line'" class="mr-2" />
      {{ snackbar.message }}
    </div>
    <template #actions>
      <VBtn color="white" variant="text" icon="ri-close-line" size="small" @click="snackbar.show = false" />
    </template>
  </VSnackbar>
</template>

<script lang="ts">
import L from 'leaflet'
import 'leaflet/dist/leaflet.css'
import 'leaflet-routing-machine'
import '@/assets/css/map.css'

// Types
interface MapPoint {
  id: number
  lat: number
  lng: number
  name: string
  marker: any
  color?: string
}

interface RouteSegment {
  from: any
  to: any
  distance: number
}

interface HistoryState {
  points: any[]
  routeSegments: any[]
  totalDistance: number
}

interface SnackbarState {
  show: boolean
  message: string
  color: string
}

export default {
  name: 'MapPage',

  data() {
    return {
      // Map refs
      mapContainer: null as HTMLDivElement | null,
      map: null as any,

      // Search
      searchQuery: '',
      searchResults: [] as any[],
      isSearching: false,
      showSearchResults: false,

      // Points and routes
      points: [] as any[],
      routeSegments: [] as any[],
      totalDistance: 0,
      routingControl: null as any,
      routePolylines: [] as any[],

      // UI state
      isCalculatingRoute: false,
      draggedItem: null as number | null,
      mapStyle: 'streets' as 'streets' | 'satellite' | 'dark',
      showTravelStats: false,
      estimatedTime: 0,
      selectedPoint: null as any,

      // Snackbar
      snackbar: {
        show: false,
        message: '',
        color: 'info',
      } as SnackbarState,

      // Undo/Redo
      history: [] as HistoryState[],
      historyIndex: -1,
      canUndo: false,
      canRedo: false,

      // Constants
      pointColors: ['#696CFF', '#FF3E1D', '#FFAB00', '#71DD37', '#03C3EC', '#8789FF', '#FF654A', '#FFBC33'],

      // Map tile layers
      mapLayers: {
        streets: 'https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png',
        satellite: 'https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}',
        dark: 'https://{s}.basemaps.cartocdn.com/dark_all/{z}/{x}/{y}{r}.png',
      },
    }
  },

  computed: {
    travelStats(): { time: number; hours: number; mins: number; fuel: number } | null {
      if (this.totalDistance === 0) return null

      // คำนวณเวลาโดยประมาณ (เร็วปานกลาง 40 km/h ในเมือง)
      const hours = this.totalDistance / 1000 / 40
      const minutes = Math.round(hours * 60)

      // คำนวณค่าน้ำมัน (สมมติรถใช้ 1 ลิตร/10 กม., น้ำมัน 35 บาท/ลิตร)
      const fuelCost = Math.round((this.totalDistance / 1000 / 10) * 35)

      return {
        time: minutes,
        hours: Math.floor(minutes / 60),
        mins: minutes % 60,
        fuel: fuelCost,
      }
    },
  },

  mounted() {
    this.fixMarkerIcons()
    // Use nextTick and setTimeout to ensure DOM is fully ready before initializing map
    this.$nextTick(() => {
      setTimeout(() => {
        this.initMap()
      }, 100)
    })
    this.saveToHistory()
    window.addEventListener('keydown', this.handleKeyPress)
  },

  beforeUnmount() {
    if (this.map) {
      this.map.remove()
    }
    window.removeEventListener('keydown', this.handleKeyPress)
  },

  methods: {
    // Fix for default marker icons
    fixMarkerIcons(): void {
      const DefaultIcon = L.icon({
        iconUrl: 'https://unpkg.com/leaflet@1.9.4/dist/images/marker-icon.png',
        iconRetinaUrl: 'https://unpkg.com/leaflet@1.9.4/dist/images/marker-icon-2x.png',
        shadowUrl: 'https://unpkg.com/leaflet@1.9.4/dist/images/marker-shadow.png',
        iconSize: [25, 41],
        iconAnchor: [12, 41],
        popupAnchor: [1, -34],
        shadowSize: [41, 41],
      })
      L.Marker.prototype.options.icon = DefaultIcon
    },

    // Create custom colored marker
    createColoredMarker(color: string, number: number): any {
      const svgIcon = `
        <svg width="32" height="45" xmlns="http://www.w3.org/2000/svg">
          <defs>
            <filter id="shadow${number}" x="-50%" y="-50%" width="200%" height="200%">
              <feGaussianBlur in="SourceAlpha" stdDeviation="2"/>
              <feOffset dx="0" dy="2" result="offsetblur"/>
              <feComponentTransfer>
                <feFuncA type="linear" slope="0.3"/>
              </feComponentTransfer>
              <feMerge>
                <feMergeNode/>
                <feMergeNode in="SourceGraphic"/>
              </feMerge>
            </filter>
          </defs>
          <path d="M16 0C7.164 0 0 7.164 0 16c0 12 16 29 16 29s16-17 16-29c0-8.836-7.164-16-16-16z" 
                fill="${color}" filter="url(#shadow${number})" stroke="white" stroke-width="2"/>
          <circle cx="16" cy="16" r="8" fill="white"/>
          <text x="16" y="21" text-anchor="middle" font-size="12" font-weight="bold" fill="${color}">${number}</text>
        </svg>
      `

      return L.divIcon({
        html: svgIcon,
        className: 'custom-marker',
        iconSize: [32, 45],
        iconAnchor: [16, 45],
        popupAnchor: [0, -45],
      })
    },

    // Show snackbar
    showSnackbar(message: string, color: string = 'info'): void {
      this.snackbar = {
        show: true,
        message,
        color,
      }
    },

    // Save state to history
    saveToHistory(): void {
      const state: HistoryState = {
        points: this.points.map((p: any) => ({
          ...p,
          marker: p.marker,
        })),
        routeSegments: [...this.routeSegments],
        totalDistance: this.totalDistance,
      }

      if (this.historyIndex < this.history.length - 1) {
        this.history = this.history.slice(0, this.historyIndex + 1)
      }

      this.history.push(state)
      this.historyIndex = this.history.length - 1

      if (this.history.length > 50) {
        this.history.shift()
        this.historyIndex--
      }

      this.updateUndoRedoButtons()
    },

    // Update undo/redo button states
    updateUndoRedoButtons(): void {
      this.canUndo = this.historyIndex > 0
      this.canRedo = this.historyIndex < this.history.length - 1
    },

    // Undo
    undo(): void {
      if (!this.canUndo) return

      this.historyIndex--
      this.restoreState(this.history[this.historyIndex])
      this.showSnackbar('ย้อนกลับเรียบร้อย', 'success')
    },

    // Redo
    redo(): void {
      if (!this.canRedo) return

      this.historyIndex++
      this.restoreState(this.history[this.historyIndex])
      this.showSnackbar('ทำซ้ำเรียบร้อย', 'success')
    },

    // Restore state from history
    restoreState(state: HistoryState): void {
      this.points.forEach((point: any) => {
        this.map?.removeLayer(point.marker)
      })

      if (this.routingControl) {
        // Check if it's a polyline (fallback) or routing control
        if (this.routingControl instanceof L.Polyline) {
          this.map?.removeLayer(this.routingControl)
        } else {
          this.map?.removeControl(this.routingControl)
        }
        this.routingControl = null
      }

      // Remove all route polylines
      this.routePolylines.forEach((polyline: any) => {
        this.map?.removeLayer(polyline)
      })
      this.routePolylines = []

      this.points = state.points.map((p: any, index: number) => {
        const color = this.pointColors[index % this.pointColors.length]
        const marker = L.marker([p.lat, p.lng], {
          draggable: true,
          icon: this.createColoredMarker(color, index + 1),
        }).addTo(this.map!)

        return { ...p, marker, color }
      })

      this.points.forEach((point: any, index: number) => {
        const popupContent = `
          <div style="min-width: 200px;">
            <h3 style="margin: 0 0 8px 0; color: ${point.color}; font-size: 16px;">
              📍 ${point.name}
            </h3>
            <div style="font-size: 12px; color: #666;">
              <p style="margin: 4px 0;"><strong>ตำแหน่ง:</strong> ${point.lat.toFixed(6)}, ${point.lng.toFixed(6)}</p>
              <p style="margin: 4px 0;"><strong>ลำดับที่:</strong> ${index + 1}</p>
            </div>
          </div>
        `
        point.marker.bindPopup(popupContent)

        point.marker.on('dragend', (e: any) => {
          const newPos = e.target.getLatLng()
          point.lat = newPos.lat
          point.lng = newPos.lng
          point.marker.setPopupContent(`
            <div style="min-width: 200px;">
              <h3 style="margin: 0 0 8px 0; color: ${point.color}; font-size: 16px;">
                📍 ${point.name}
              </h3>
              <div style="font-size: 12px; color: #666;">
                <p style="margin: 4px 0;"><strong>ตำแหน่ง:</strong> ${newPos.lat.toFixed(6)}, ${newPos.lng.toFixed(6)}</p>
                <p style="margin: 4px 0;"><strong>ลำดับที่:</strong> ${index + 1}</p>
              </div>
            </div>
          `)
          this.calculateDistances()
          this.saveToHistory()
        })

        point.marker.on('click', () => {
          this.selectedPoint = point
        })
      })

      this.routeSegments = state.routeSegments
      this.totalDistance = state.totalDistance

      this.updateUndoRedoButtons()
    },

    // Initialize map
    initMap(): void {
      try {
        console.log('initMap called, mapContainer:', this.mapContainer)
        
        // Try to find the container by query selector if ref is not set
        if (!this.mapContainer) {
          const container = document.querySelector('.map-container') as HTMLDivElement
          if (container) {
            this.mapContainer = container
            console.log('Found map container via querySelector:', container)
          } else {
            console.error('Map container not found via ref or querySelector')
            console.error('Available elements with map-container class:', document.querySelectorAll('.map-container'))
            this.showSnackbar('ไม่พบ container สำหรับแผนที่', 'error')
            return
          }
        }

        // Check if container has dimensions
        const rect = this.mapContainer.getBoundingClientRect()
        console.log('Container dimensions:', rect)
        
        if (rect.width === 0 || rect.height === 0) {
          console.error('Map container has no dimensions:', rect)
          this.showSnackbar('Container แผนที่ไม่มีขนาด', 'error')
          return
        }

        console.log('Initializing map with container:', this.mapContainer)

        this.map = L.map(this.mapContainer, {
          zoomControl: false,
        }).setView([13.7563, 100.5018], 12)

        // Add zoom control to top right
        L.control.zoom({ position: 'topright' }).addTo(this.map)

        L.tileLayer(this.mapLayers[this.mapStyle], {
          attribution: '&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors',
          maxZoom: 19,
        }).addTo(this.map)

        this.map.on('click', async (e: any) => {
          const { lat, lng } = e.latlng
          await this.addPoint(lat, lng)
        })

        console.log('Map initialized successfully')
      } catch (error) {
        console.error('Error initializing map:', error)
        this.showSnackbar('เกิดข้อผิดพลาดในการโหลดแผนที่', 'error')
      }
    },

    // Change map style
    changeMapStyle(style: 'streets' | 'satellite' | 'dark'): void {
      this.mapStyle = style

      if (this.map) {
        this.map.eachLayer((layer: any) => {
          if (layer instanceof L.TileLayer) {
            this.map?.removeLayer(layer)
          }
        })

        L.tileLayer(this.mapLayers[style], {
          attribution: '&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors',
          maxZoom: 19,
        }).addTo(this.map)
      }

      this.showSnackbar(`เปลี่ยนรูปแบบแผนที่เป็น ${style === 'streets' ? 'ถนน' : style === 'satellite' ? 'ดาวเทียม' : 'โหมดมืด'}`, 'success')
    },

    // Search location using Nominatim API
    async searchLocation(): Promise<void> {
      if (!this.searchQuery.trim()) {
        this.searchResults = []
        this.showSearchResults = false
        return
      }

      this.isSearching = true

      try {
        const response = await fetch(
          `https://nominatim.openstreetmap.org/search?format=json&q=${encodeURIComponent(this.searchQuery)}&limit=5&addressdetails=1`
        )
        const data = await response.json()
        this.searchResults = data
        this.showSearchResults = true

        if (data.length === 0) {
          this.showSnackbar('ไม่พบสถานที่ที่ค้นหา', 'warning')
        }
      } catch (error) {
        console.error('Search error:', error)
        this.showSnackbar('เกิดข้อผิดพลาดในการค้นหา', 'error')
      } finally {
        this.isSearching = false
      }
    },

    // Select search result
    async selectSearchResult(result: any): Promise<void> {
      const lat = parseFloat(result.lat)
      const lng = parseFloat(result.lon)

      if (this.map) {
        this.map.setView([lat, lng], 16)
      }

      let pointName = result.display_name
      if (result.address) {
        const parts = []
        if (result.address.road) parts.push(result.address.road)
        if (result.address.city || result.address.town || result.address.village) {
          parts.push(result.address.city || result.address.town || result.address.village)
        }
        if (result.address.country) parts.push(result.address.country)
        if (parts.length > 0) pointName = parts.join(', ')
      }

      await this.addPoint(lat, lng, pointName)
      this.searchQuery = ''
      this.searchResults = []
      this.showSearchResults = false
      this.showSnackbar('เพิ่มจุดเรียบร้อย', 'success')
    },

    // Add point to map
    async addPoint(lat: number, lng: number, name?: string): Promise<void> {
      if (!this.map) return

      const pointName = name || `จุดที่ ${this.points.length + 1}`
      const color = this.pointColors[this.points.length % this.pointColors.length]

      const marker = L.marker([lat, lng], {
        draggable: true,
        icon: this.createColoredMarker(color, this.points.length + 1),
      }).addTo(this.map)

      const point: any = {
        id: Date.now(),
        lat,
        lng,
        name: pointName,
        marker,
        color,
      }

      const popupContent = `
        <div style="min-width: 200px;">
          <h3 style="margin: 0 0 8px 0; color: ${color}; font-size: 16px;">
            📍 ${pointName}
          </h3>
          <div style="font-size: 12px; color: #666;">
            <p style="margin: 4px 0;"><strong>ตำแหน่ง:</strong> ${lat.toFixed(6)}, ${lng.toFixed(6)}</p>
            <p style="margin: 4px 0;"><strong>ลำดับที่:</strong> ${this.points.length + 1}</p>
          </div>
        </div>
      `
      marker.bindPopup(popupContent)

      marker.on('dragend', (e: any) => {
        const newPos = e.target.getLatLng()
        point.lat = newPos.lat
        point.lng = newPos.lng
        marker.setPopupContent(`
          <div style="min-width: 200px;">
            <h3 style="margin: 0 0 8px 0; color: ${color}; font-size: 16px;">
              📍 ${pointName}
            </h3>
            <div style="font-size: 12px; color: #666;">
              <p style="margin: 4px 0;"><strong>ตำแหน่ง:</strong> ${newPos.lat.toFixed(6)}, ${newPos.lng.toFixed(6)}</p>
              <p style="margin: 4px 0;"><strong>ลำดับที่:</strong> ${this.points.indexOf(point) + 1}</p>
            </div>
          </div>
        `)
        this.calculateDistances()
        this.saveToHistory()
      })

      marker.on('click', () => {
        this.selectedPoint = point
      })

      this.points.push(point)
      this.calculateDistances()
      this.saveToHistory()
    },

    // Remove point
    removePoint(pointId: number): void {
      const pointIndex = this.points.findIndex((p: any) => p.id === pointId)
      if (pointIndex !== -1) {
        const point = this.points[pointIndex]
        this.map?.removeLayer(point.marker)
        this.points.splice(pointIndex, 1)

        // Update markers with new numbers
        this.updateMarkerNumbers()

        this.calculateDistances()
        this.saveToHistory()
        this.showSnackbar('ลบจุดเรียบร้อย', 'success')

        if (this.selectedPoint?.id === pointId) {
          this.selectedPoint = null
        }
      }
    },

    // Update marker numbers after reordering
    updateMarkerNumbers(): void {
      this.points.forEach((point: any, index: number) => {
        const color = this.pointColors[index % this.pointColors.length]
        point.color = color
        point.marker.setIcon(this.createColoredMarker(color, index + 1))

        const popupContent = `
          <div style="min-width: 200px;">
            <h3 style="margin: 0 0 8px 0; color: ${color}; font-size: 16px;">
              📍 ${point.name}
            </h3>
            <div style="font-size: 12px; color: #666;">
              <p style="margin: 4px 0;"><strong>ตำแหน่ง:</strong> ${point.lat.toFixed(6)}, ${point.lng.toFixed(6)}</p>
              <p style="margin: 4px 0;"><strong>ลำดับที่:</strong> ${index + 1}</p>
            </div>
          </div>
        `
        point.marker.setPopupContent(popupContent)
      })
    },

    // Drag and drop handlers
    onDragStart(index: number): void {
      this.draggedItem = index
    },

    onDragOver(event: DragEvent): void {
      event.preventDefault()
    },

    onDrop(index: number): void {
      if (this.draggedItem === null || this.draggedItem === index) return

      const item = this.points.splice(this.draggedItem!, 1)[0]
      this.points.splice(index, 0, item)

      this.draggedItem = null

      // Update markers with new numbers
      this.updateMarkerNumbers()

      this.calculateDistances()
      this.saveToHistory()
      this.showSnackbar('จัดเรียงจุดเรียบร้อย', 'success')
    },

    // Calculate distances between consecutive points
    calculateDistances(): void {
      this.routeSegments = []
      this.totalDistance = 0

      for (let i = 0; i < this.points.length - 1; i++) {
        const from = this.points[i] as any
        const to = this.points[i + 1] as any
        const distance = this.map?.distance([from.lat, from.lng], [to.lat, to.lng]) || 0

        this.routeSegments.push({
          from,
          to,
          distance,
        })

        this.totalDistance += distance
      }
    },

    // Calculate optimal route using routing machine
    calculateOptimalRoute(): void {
      if (this.points.length < 2) {
        this.showSnackbar('กรุณาเพิ่มจุดอย่างน้อย 2 จุด', 'warning')
        return
      }

      this.isCalculatingRoute = true

      if (this.routingControl) {
        this.map?.removeControl(this.routingControl)
      }

      // Remove existing polylines
      this.routePolylines.forEach((polyline: any) => {
        this.map?.removeLayer(polyline)
      })
      this.routePolylines = []

      const waypoints = this.points.map((p: any) => L.latLng(p.lat, p.lng))

      // Set timeout for routing request
      const routingTimeout = setTimeout(() => {
        if (this.isCalculatingRoute) {
          console.warn('Routing request timeout, falling back to direct distance calculation')
          this.fallbackToDirectDistance()
        }
      }, 15000) // 15 seconds timeout

      this.routingControl = (L as any).Routing.control({
        waypoints,
        routeWhileDragging: false,
        showAlternatives: false,
        lineOptions: {
          styles: [{ color: '#696CFF', weight: 6, opacity: 0.8 }],
          extendToWaypoints: true,
          missingRouteTolerance: 0,
        },
        createMarker: () => null,
        router: (L as any).Routing.osrmv1({
          serviceUrl: 'https://router.project-osrm.org/route/v1',
        }),
        draggableWaypoints: false,
        addWaypoints: false,
        show: false,
      }).addTo(this.map!)

      this.routingControl.on('routesfound', (e: any) => {
        clearTimeout(routingTimeout)
        const routes = e.routes
        if (routes && routes.length > 0) {
          const bestRoute = routes[0]
          const routeDistance = bestRoute.summary.totalDistance
          this.totalDistance = routeDistance

          this.routeSegments = []

          // Remove default routing line and create colored segments
          if (this.routingControl) {
            this.map?.removeControl(this.routingControl)
            this.routingControl = null
          }

          // Use actual route coordinates from OSRM
          if (bestRoute.coordinates && bestRoute.coordinates.length > 0) {
            // Decode encoded polyline if needed
            const routeCoordinates = bestRoute.coordinates.map((coord: any) => [coord.lat, coord.lng])

            // Create colored segments for each route segment
            if (bestRoute.waypoints && bestRoute.waypoints.length > 1) {
              for (let i = 0; i < bestRoute.waypoints.length - 1; i++) {
                const wp1 = bestRoute.waypoints[i]
                const wp2 = bestRoute.waypoints[i + 1]

                // Find coordinates between these two waypoints
                const segmentCoordinates = []
                let foundStart = false
                let foundEnd = false

                for (let j = 0; j < routeCoordinates.length; j++) {
                  const coord = routeCoordinates[j]
                  const distToWp1 = Math.sqrt(Math.pow(coord[0] - wp1.latLng.lat, 2) + Math.pow(coord[1] - wp1.latLng.lng, 2))
                  const distToWp2 = Math.sqrt(Math.pow(coord[0] - wp2.latLng.lat, 2) + Math.pow(coord[1] - wp2.latLng.lng, 2))

                  if (distToWp1 < 0.0001) {
                    foundStart = true
                  }

                  if (foundStart) {
                    segmentCoordinates.push(coord)
                  }

                  if (distToWp2 < 0.0001) {
                    foundEnd = true
                    break
                  }
                }

                // Create polyline for this segment with the color of the starting point
                if (segmentCoordinates.length > 0) {
                  const segmentPolyline = L.polyline(segmentCoordinates, {
                    color: (this.points[i] as any).color,
                    weight: 6,
                    opacity: 0.8,
                  }).addTo(this.map!)
                  this.routePolylines.push(segmentPolyline)
                }

                const segmentDistance = this.map?.distance(
                  [wp1.latLng.lat, wp1.latLng.lng],
                  [wp2.latLng.lat, wp2.latLng.lng]
                ) || 0

                this.routeSegments.push({
                  from: this.points[i] as any,
                  to: this.points[i + 1] as any,
                  distance: segmentDistance,
                })
              }
            } else {
              // Fallback: create single polyline if no waypoints
              const fullRoutePolyline = L.polyline(routeCoordinates, {
                color: '#696CFF',
                weight: 6,
                opacity: 0.8,
              }).addTo(this.map!)
              this.routePolylines.push(fullRoutePolyline)
            }
          } else {
            // Fallback to direct lines if no coordinates available
            for (let i = 0; i < this.points.length - 1; i++) {
              const from = this.points[i] as any
              const to = this.points[i + 1] as any
              const distance = this.map?.distance([from.lat, from.lng], [to.lat, to.lng]) || 0

              this.routeSegments.push({
                from,
                to,
                distance,
              })

              // Create colored polyline for this segment
              const segmentPolyline = L.polyline(
                [[from.lat, from.lng], [to.lat, to.lng]],
                {
                  color: from.color,
                  weight: 6,
                  opacity: 0.8,
                }
              ).addTo(this.map!)
              this.routePolylines.push(segmentPolyline)
            }
          }

          this.showSnackbar('คำนวณเส้นทางเรียบร้อย', 'success')
          this.showTravelStats = true
        }
        this.isCalculatingRoute = false
      })

      this.routingControl.on('routingerror', (e: any) => {
        clearTimeout(routingTimeout)
        console.error('Routing error:', e)
        // Fallback to direct distance calculation
        this.fallbackToDirectDistance()
      })
    },

    // Fallback function to use direct distance calculation
    fallbackToDirectDistance(): void {
      if (this.routingControl) {
        this.map?.removeControl(this.routingControl)
        this.routingControl = null
      }

      // Remove existing polylines
      this.routePolylines.forEach((polyline: any) => {
        this.map?.removeLayer(polyline)
      })
      this.routePolylines = []

      // Draw colored direct lines between points
      for (let i = 0; i < this.points.length - 1; i++) {
        const from = this.points[i] as any
        const to = this.points[i + 1] as any

        const segmentPolyline = L.polyline(
          [[from.lat, from.lng], [to.lat, to.lng]],
          {
            color: from.color,
            weight: 6,
            opacity: 0.8,
            dashArray: '10, 10',
          }
        ).addTo(this.map!)
        this.routePolylines.push(segmentPolyline)
      }

      // Calculate distances
      this.calculateDistances()

      this.showSnackbar('ใช้การคำนวณระยะทางโดยตรง (เนื่องจากไม่สามารถเชื่อมต่อ routing service)', 'info')
      this.showTravelStats = true
      this.isCalculatingRoute = false
    },

    // Clear all points and routes
    clearAll(): void {
      this.points.forEach((point: any) => {
        this.map?.removeLayer(point.marker)
      })

      if (this.routingControl) {
        // Check if it's a polyline (fallback) or routing control
        if (this.routingControl instanceof L.Polyline) {
          this.map?.removeLayer(this.routingControl)
        } else {
          this.map?.removeControl(this.routingControl)
        }
        this.routingControl = null
      }

      // Remove all route polylines
      this.routePolylines.forEach((polyline: any) => {
        this.map?.removeLayer(polyline)
      })
      this.routePolylines = []

      this.points = []
      this.routeSegments = []
      this.totalDistance = 0
      this.selectedPoint = null
      this.showTravelStats = false
      this.saveToHistory()
      this.showSnackbar('ล้างข้อมูลทั้งหมดเรียบร้อย', 'success')
    },

    // Fit map to show all points
    fitBounds(): void {
      if (this.points.length === 0) return

      const bounds = L.latLngBounds(this.points.map((p: any) => [p.lat, p.lng]))
      this.map?.fitBounds(bounds, { padding: [50, 50] })
      this.showSnackbar('ปรับมุมมองแผนที่เรียบร้อย', 'success')
    },

    // Export route as JSON
    exportRoute(): void {
      const routeData = {
        points: this.points.map((p: any) => ({
          name: p.name,
          lat: p.lat,
          lng: p.lng,
        })),
        totalDistance: this.totalDistance,
        segments: this.routeSegments.map((s: any) => ({
          from: s.from.name,
          to: s.to.name,
          distance: s.distance,
        })),
        stats: this.travelStats,
      }

      const dataStr = JSON.stringify(routeData, null, 2)
      const dataBlob = new Blob([dataStr], { type: 'application/json' })
      const url = URL.createObjectURL(dataBlob)
      const link = document.createElement('a')
      link.href = url
      link.download = `route-${new Date().getTime()}.json`
      link.click()
      URL.revokeObjectURL(url)

      this.showSnackbar('ส่งออกเส้นทางเรียบร้อย', 'success')
    },

    // Format distance
    formatDistance(meters: number): string {
      if (meters < 1000) {
        return `${meters.toFixed(0)} เมตร`
      }
      return `${(meters / 1000).toFixed(2)} กิโลเมตร`
    },

    // Get address type icon
    getAddressIcon(result: any): string {
      if (result.type === 'amenity') return 'ri-building-line'
      if (result.type === 'shop') return 'ri-store-2-line'
      if (result.type === 'tourism') return 'ri-landscape-line'
      if (result.type === 'highway') return 'ri-road-map-line'
      return 'ri-map-pin-line'
    },

    // Keyboard shortcuts
    handleKeyPress(e: KeyboardEvent): void {
      if (e.ctrlKey || e.metaKey) {
        if (e.key === 'z') {
          e.preventDefault()
          this.undo()
        } else if (e.key === 'y') {
          e.preventDefault()
          this.redo()
        }
      }
    },
  },
}
</script>

<style scoped>
@import "@/assets/css/map.css";
</style>
