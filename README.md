# 🛰️ Yer-İzi CBS Backend

<p align="center">
  <img src="assets/banner.png" alt="Yer-Izi CBS Backend Banner" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Spring_Boot-3.2.0-F2F4F9?style=for-the-badge&logo=spring-boot" alt="Spring Boot">
  <img src="https://img.shields.io/badge/PostgreSQL-16-316192?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/PostGIS-3.4-1E8C45?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostGIS">
  <img src="https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 21">
  <img src="https://img.shields.io/badge/GeoJSON-333333?style=for-the-badge" alt="GeoJSON">
</p>

---

## 🌐 Overview | Genel Bakış

**TR:** Bu depo, Coğrafi Bilgi Sistemleri (CBS/GIS) mantığını ve modern Spring Boot tabanlı backend sistemlerini bir araya getiren kapsamlı bir öğrenme ve referans projesidir. Eylül 2026'ya kadar sürecek yoğun, tamamen kodlama odaklı izole bir gelişim sürecinin (**Monk Mode**) ürünlerinden biri olarak, solo bir mimari tasarımla inşa edilmiştir.

**EN:** This repository is a comprehensive learning and reference project that integrates Geographic Information Systems (GIS) logic with modern Spring Boot-based backend systems. Built as part of an intensive, coding-focused development phase (**Monk Mode**) lasting until September 2026, it features a solo-architected design.

---

## 🚀 Key Features | Temel Özellikler

- **Spatial Data Management:** Efficient handling of Point, LineString, and Polygon data using PostGIS.
- **RESTful Geo-APIs:** Serving GeoJSON features directly from Spring Boot endpoints.
- **Spatial Queries:** Implementation of `ST_Intersects`, `ST_Distance`, and other spatial functions.
- **Clean Architecture:** Domain-driven design principles for scalability and maintainability.
- **Dockerized Environment:** Pre-configured PostGIS container for instant deployment.

---

## 📐 Architecture & GIS Concepts | Mimari ve CBS Kavramları

### 1. Spatial Data Types | Uzamsal Veri Tipleri
*   **Point (Nokta):** POIs, ATM locations, centers.
*   **LineString (Çizgi):** Roads, rivers, transportation lines.
*   **Polygon (Poligon):** Buildings, parcel boundaries, lakes.
*   **GeoJSON:** Standard format for encoding geographic data structures.

### 2. Visualization Logic | Görselleştirme Mantığı
*   **Source & Layer:** Data is treated as a *Source* and rendered via a *Layer* (Mapbox, Leaflet).
*   **Styling:** Custom styling based on geometry types (e.g., `fill` for polygons, `line` for roads).
*   **Zoom Levels:** Details ranging from world-view (0) to street-detail (22).

### 3. Database Layer | Veritabanı Katmanı
*   **PostgreSQL + PostGIS:** Transforming a relational DB into a powerful spatial engine.
*   **Geometry Storage:** Storing and querying spatial data using the `geometry` type.

---

## 🧠 Technical Deep Dive | Teknik Detaylar

### PostGIS Query Examples
This project leverages advanced spatial functions. For example, to find all locations within a 5km radius:
```sql
SELECT name, ST_AsText(geometry) 
FROM locations 
WHERE ST_DWithin(geometry, ST_MakePoint(longitude, latitude)::geography, 5000);
```

### GeoJSON Structure
The backend serves responses in the standard GeoJSON format to ensure seamless integration with frontend libraries like Maplibre GL JS:
```json
{
  "type": "Feature",
  "geometry": {
    "type": "Point",
    "coordinates": [29.0, 41.0]
  },
  "properties": {
    "name": "Istanbul Center",
    "type": "City"
  }
}
```

---

## 📁 Repository Structure | Klasör Yapısı

```text
yer-izi-cbs-backend/
├── 📄 assets/              # Branding and documentation assets
├── 📄 docs/                # PostGIS installation notes & setup guides
├── 📂 data/                # Sample GeoJSON datasets for bootstrapping
├── ⚙️ sql/                 # Database migrations and PostGIS scripts
└── 🏗️ src/
    └── main/java/com/cbs/
        ├── controller/     # REST Controllers serving GeoJSON
        ├── service/        # Spatial business logic & processing
        ├── repository/     # Data Access with Spatial Query support
        └── model/          # Spatial Entity definitions (Base class)
```

---

## 🛠️ Installation & Setup | Kurulum

### Prerequisites
- **Java 21:** LTS version for modern features and performance.
- **Docker:** Recommended for the easy database setup.
- **Maven:** Build automation tool.

### Setup Steps
1. **Clone the Project:**
   ```bash
   git clone https://github.com/bahattinyunus/yer-izi-cbs-backend.git
   ```
2. **Launch Database:**
   ```bash
   docker-compose up -d
   ```
3. **Database Initialization:**
   The `postgis` extension is automatically enabled in the container, but you can verify it via:
   ```sql
   CREATE EXTENSION IF NOT EXISTS postgis;
   ```
4. **Run Application:**
   ```bash
   ./mvnw spring-boot:run
   ```

---

## 🧘‍♂️ Monk Mode Roadmap

- [x] Phase 0: Initial Design & Branding
- [x] Phase 1: Project Skeleton & Directory Structure
- [x] Phase 2: PostGIS & Hibernate Spatial Integration
- [ ] Phase 3: Spatial Repository Layer (JPA Queries)
- [ ] Phase 4: GeoJSON Feature Service Implementation
- [ ] Phase 5: Advanced Spatial Analysis (Clustering, Buffering)
- [ ] Phase 6: Documentation Expansion & Technical Writing

---

## 🤝 Contributing | Katkıda Bulunma

**TR:** Bu proje bir kişisel öğrenme yolculuğudur. Ancak, hata bildirimleri veya mimari öneriler her zaman memnuniyetle karşılanır.

**EN:** This project is a personal learning journey. However, bug reports or architectural suggestions are always welcome.

---
<p align="center">
  <i>"Precision in location, excellence in architecture."</i><br>
  <b>Yer-İzi CBS Project © 2026</b>
</p>

---

<!-- ARAT-DYNAMICS-BRAND -->
<div align="center">

<h3>🛰️ Yer-İzi CBS Backend — SİSTEM TASARIMI</h3>

<p>
  <i>Disiplinler arası sistem düşüncesi ve ileri teknoloji odağında geliştirilen proje.</i>
</p>

<p>
  <a href="https://github.com/ARAT-DYNAMICS">
    <img src="https://img.shields.io/badge/ARAT_DYNAMICS-ENGINEERING-0B1F3A?style=for-the-badge" alt="Arat Dynamics Engineering" />
  </a>
  <a href="https://github.com/bahattinyunus/yer-izi-cbs-backend#readme">
    <img src="https://img.shields.io/badge/PROJECT%20FOCUS-S%C4%B0STEM%20TASARIMI-C8102E?style=for-the-badge" alt="PROJECT FOCUS: SİSTEM TASARIMI" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/OPEN_SOURCE-ARAT_DYNAMICS-1E293B?style=for-the-badge" alt="Open source by Arat Dynamics" />
  </a>
</p>

<p>
  <strong>Building What Comes Next</strong><br/>
  <sub>Tasarım &amp; Mühendislik: <a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a> &nbsp;·&nbsp; <a href="https://github.com/bahattinyunus"><strong>Bahattin Yunus ÇETİN</strong></a></sub>
</p>

<p>
  <sub><a href="https://github.com/bahattinyunus/yer-izi-cbs-backend#readme">↑ Başa Dön</a></sub>
</p>

</div>
<!-- /ARAT-DYNAMICS-BRAND -->
