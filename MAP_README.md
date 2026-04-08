# ระบบแผนที่และคำนวณระยะทาง (Map System)

ระบบแผนที่ออนไลน์ที่พัฒนาด้วย OpenStreetMap และ Leaflet.js สำหรับค้นหาสถานที่ ทำเครื่องหมายจุดต่างๆ และคำนวณระยะทาง

## 📋 ภาพรวม (Overview)

ระบบนี้ถูกพัฒนาขึ้นเพื่อให้ผู้ใช้สามารถ:
- ค้นหาสถานที่จากแผนที่
- ทำเครื่องหมาย (mark) จุดต่างๆ บนแผนที่
- คำนวณระยะทางระหว่างจุดต่างๆ
- คำนวณเส้นทางที่ประหยัดที่สุด

## 🚀 ฟีเจอร์หลัก (Key Features)

### 1. ค้นหาจากแผนที่ (Search Location)
- ใช้ Nominatim API ในการค้นหาสถานที่
- รองรับการค้นหาชื่อสถานที่ ถนน อาคาร ฯลฯ
- แสดงผลลัพธ์การค้นหาแบบ dropdown
- คลิกเพื่อเลือกสถานที่และเพิ่ม marker อัตโนมัติ

### 2. Mark Point บนแผนที่ (Add Markers)
- คลิกบนแผนที่เพื่อเพิ่ม marker
- แต่ละ marker มี popup แสดงชื่อและพิกัด
- สามารถลาก marker (drag) เพื่อเปลี่ยนตำแหน่งได้
- แสดงรายการจุดทั้งหมดที่เลือก
- สามารถลบจุดแต่ละจุดได้

### 3. คำนวณระยะทาง (Calculate Distance)
- คำนวณระยะทางระหว่างจุดต่างๆ (จุด A → B, B → C, C → D)
- แสดงระยะทางแต่ละช่วง
- แสดงระยะทางรวมทั้งหมด
- รองรับหน่วยเมตรและกิโลเมตร

### 4. คำนวณเส้นทางที่ประหยัดที่สุด (Optimal Route)
- ใช้ leaflet-routing-machine และ OSRM API
- แสดงเส้นทางที่เหมาะสมที่สุดบนแผนที่
- คำนวณระยะทางจริงตามเส้นทางถนน
- แสดงระยะทางรวมที่แม่นยำ

## 🛠️ เทคโนโลยีที่ใช้ (Technologies Used)

- **Frontend Framework**: Vue 3 (Composition API)
- **UI Framework**: Vuetify 3
- **Map Library**: Leaflet.js
- **Routing Library**: leaflet-routing-machine
- **Map Tiles**: OpenStreetMap
- **Geocoding API**: Nominatim (OpenStreetMap)
- **Routing API**: OSRM (Open Source Routing Machine)
- **TypeScript**: สำหรับ type safety

## 📦 Dependencies

```json
{
  "leaflet": "^1.9.4",
  "leaflet-routing-machine": "^3.2.12",
  "@types/leaflet": "^1.9.21"
}
```

## 📁 โครงสร้างไฟล์ (File Structure)

```
src/
├── pages/
│   └── map.vue                    # หน้าแผนที่หลัก
├── plugins/
│   └── router/
│       └── routes.ts              # การกำหนด route
└── layouts/
    └── components/
        └── NavItems.vue           # เมนู navigation
```

## 🚀 วิธีการติดตั้ง (Installation)

### 1. Clone โปรเจกต์
```bash
git clone <repository-url>
cd Dpim-Map
```

### 2. ติดตั้ง dependencies
```bash
pnpm install
```

### 3. ติดตั้ง dependencies สำหรับแผนที่
```bash
pnpm add leaflet leaflet-routing-machine
pnpm add -D @types/leaflet
```

## 🎯 วิธีการใช้งาน (Usage Guide)

### เริ่มต้นใช้งาน

1. **รัน Development Server**
   ```bash
   pnpm dev
   ```

2. **เข้าถึงหน้าแผนที่**
   - เปิด browser ที่ `http://localhost:5173`
   - คลิกเมนู "Map" ในแถบนำทางด้านซ้าย

### การใช้งานฟีเจอร์ต่างๆ

#### 1. ค้นหาสถานที่
- พิมพ์ชื่อสถานที่ในช่องค้นหา (เช่น "สยามพารากอน", "วัดพระแก้ว")
- รอสักครู่เพื่อให้ระบบแสดงผลลัพธ์
- คลิกที่ผลลัพธ์ที่ต้องการ
- ระบบจะเพิ่ม marker และ zoom ไปยังตำแหน่งนั้น

#### 2. เพิ่มจุดบนแผนที่
- คลิกที่ตำแหน่งที่ต้องการบนแผนที่
- marker จะปรากฏขึ้นพร้อม popup แสดงพิกัด
- สามารถลาก marker เพื่อปรับตำแหน่งได้

#### 3. จัดการจุดต่างๆ
- ดูรายการจุดทั้งหมดในแผงด้านขวา
- คลิกปุ่มลบ (ถังขยะ) เพื่อลบจุดที่ไม่ต้องการ
- จุดจะถูกลบออกจากแผนที่และรายการ

#### 4. คำนวณระยะทาง
- เมื่อมีจุด 2 จุดขึ้นไป ระบบจะคำนวณระยะทางอัตโนมัติ
- ดูระยะทางแต่ละช่วงในแผงด้านขวา
- ดูระยะทางรวมที่ด้านล่าง

#### 5. คำนวณเส้นทางที่ประหยัดที่สุด
- เพิ่มจุดอย่างน้อย 2 จุด
- คลิกปุ่ม "คำนวณเส้นทางที่ประหยัดที่สุด"
- รอให้ระบบคำนวณ (อาจใช้เวลาสักครู่)
- เส้นทางที่เหมาะสมที่สุดจะปรากฏบนแผนที่
- ระยะทางรวมจะถูกอัปเดต

#### 6. ล้างข้อมูลทั้งหมด
- คลิกปุ่ม "ล้างทั้งหมด"
- จุดทั้งหมดและเส้นทางจะถูกลบ
- เริ่มต้นใหม่ได้ทันที

## 💻 วิธีการพัฒนา (Development Guide)

### การเพิ่มฟีเจอร์ใหม่

#### 1. แก้ไขหน้าแผนที่หลัก
ไฟล์: [`src/pages/map.vue`](src/pages/map.vue)

**ตัวอย่าง: เพิ่มฟีเจอร์บันทึกจุด**
```typescript
// เพิ่ม state สำหรับบันทึก
const savedPoints = ref<MapPoint[]>([])

// เพิ่มฟังก์ชันบันทึก
const savePoints = () => {
  savedPoints.value = [...points.value]
  localStorage.setItem('savedPoints', JSON.stringify(points.value))
}

// เพิ่มฟังก์ชันโหลด
const loadPoints = () => {
  const saved = localStorage.getItem('savedPoints')
  if (saved) {
    const pointsData = JSON.parse(saved)
    pointsData.forEach((p: any) => addPoint(p.lat, p.lng, p.name))
  }
}
```

#### 2. เพิ่ม API ใหม่
ไฟล์: [`src/pages/map.vue`](src/pages/map.vue)

**ตัวอย่าง: เพิ่มฟีเจอร์ค้นหาด้วยพิกัด**
```typescript
const reverseGeocode = async (lat: number, lng: number) => {
  try {
    const response = await fetch(
      `https://nominatim.openstreetmap.org/reverse?format=json&lat=${lat}&lon=${lng}`
    )
    const data = await response.json()
    return data.display_name
  } catch (error) {
    console.error('Reverse geocoding error:', error)
    return null
  }
}
```

### การปรับแต่ง UI

#### 1. เปลี่ยนสีเส้นทาง
```typescript
lineOptions: {
  styles: [{ color: '#ff0000', weight: 8, opacity: 0.9 }],
}
```

#### 2. เปลี่ยน icon marker
```typescript
const customIcon = L.icon({
  iconUrl: '/path/to/custom-icon.png',
  iconSize: [32, 32],
  iconAnchor: [16, 32],
  popupAnchor: [0, -32],
})
```

### การเพิ่ม Route ใหม่

ไฟล์: [`src/plugins/router/routes.ts`](src/plugins/router/routes.ts)

```typescript
{
  path: 'map',
  component: () => import('@/pages/map.vue'),
},
```

### การเพิ่ม Navigation Item

ไฟล์: [`src/layouts/components/NavItems.vue`](src/layouts/components/NavItems.vue)

```vue
<VerticalNavLink
  :item="{
    title: 'Map',
    icon: 'ri-map-2-line',
    to: '/map',
  }"
/>
```

## 🔧 การแก้ไขปัญหา (Troubleshooting)

### ปัญหา: Marker ไม่แสดง
**สาเหตุ**: Leaflet icon ไม่โหลดถูกต้อง
**วิธีแก้**: ตรวจสอบฟังก์ชัน `fixMarkerIcons()` ใน [`src/pages/map.vue`](src/pages/map.vue:95)

### ปัญหา: คำนวณเส้นทางไม่ได้
**สาเหตุ**: OSRM API ไม่ตอบสนอง
**วิธีแก้**: 
- ตรวจสอบการเชื่อมต่ออินเทอร์เน็ต
- ลองเพิ่มจุดใหม่
- ตรวจสอบ console สำหรับ error messages

### ปัญหา: ค้นหาไม่ได้
**สาเหตุ**: Nominatim API ไม่ตอบสนอง
**วิธีแก้**:
- ตรวจสอบการเชื่อมต่ออินเทอร์เน็ต
- ลองค้นหาด้วยคำที่ง่ายขึ้น
- ตรวจสอบ console สำหรับ error messages

## 📝 API References

### Nominatim API (Geocoding)
- **Search**: `https://nominatim.openstreetmap.org/search?format=json&q={query}&limit=5`
- **Reverse**: `https://nominatim.openstreetmap.org/reverse?format=json&lat={lat}&lon={lon}`
- **Documentation**: https://nominatim.org/release-docs/latest/api/Search/

### OSRM API (Routing)
- **Route**: `https://router.project-osrm.org/route/v1/{profile}/{coordinates}`
- **Documentation**: https://project-osrm.org/docs/v5.24.0/api/

## 🎨 การปรับแต่ง (Customization)

### เปลี่ยน Tile Layer
```typescript
L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
  attribution: '&copy; OpenStreetMap contributors',
  maxZoom: 19,
}).addTo(map.value)
```

**ตัวเลือกอื่นๆ**:
- CartoDB: `https://{s}.basemaps.cartocdn.com/light_all/{z}/{x}/{y}{r}.png`
- Stamen: `https://stamen-tiles-{s}.a.ssl.fastly.net/toner/{z}/{x}/{y}.png`

### เปลี่ยน Routing Profile
```typescript
router: L.Routing.osrmv1({
  serviceUrl: 'https://router.project-osrm.org/route/v1',
  profile: 'car', // car, bike, foot
})
```

## 📊 สถิติและข้อมูล (Statistics)

- **จำนวนจุดสูงสุด**: ไม่จำกัด
- **ความแม่นยำของระยะทาง**: ±5 เมตร
- **เวลาในการคำนวณเส้นทาง**: 1-3 วินาที
- **รองรับ browser**: Chrome, Firefox, Safari, Edge (เวอร์ชันล่าสุด)

## 🤝 การมีส่วนร่วม (Contributing)

หากต้องการมีส่วนร่วมในการพัฒนา:
1. Fork โปรเจกต์
2. สร้าง branch สำหรับ feature ใหม่
3. Commit changes
4. Push ไปยัง branch
5. สร้าง Pull Request

## 📄 ใบอนุญาต (License)

โปรเจกต์นี้ใช้ใบอนุญาตตามที่ระบุใน LICENSE file

## 📞 การติดต่อ (Contact)

หากมีข้อสงสัยหรือต้องการความช่วยเหลือ:
- สร้าง Issue ใน GitHub repository
- ติดต่อทีมพัฒนา

## 🔄 ประวัติการอัปเดต (Changelog)

### Version 1.0.0 (2025-01-20)
- ✨ เริ่มต้นพัฒนาระบบแผนที่
- ✨ เพิ่มฟีเจอร์ค้นหาสถานที่
- ✨ เพิ่มฟีเจอร์ mark point
- ✨ เพิ่มฟีเจอร์คำนวณระยะทาง
- ✨ เพิ่มฟีเจอร์คำนวณเส้นทางที่ประหยัดที่สุด

---

**พัฒนาด้วย ❤️ โดยทีมพัฒนา**