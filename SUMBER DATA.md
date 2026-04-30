# 📊 Panduan Sumber Data Resmi untuk Proyek WebGIS

Dokumen ini berisi daftar portal dan sumber data resmi yang dapat digunakan mahasiswa untuk mengumpulkan data spasial dalam proyek WebGIS.

---

## 🇮🇩 Portal Data Nasional Indonesia

### 1. INA-Geoportal (Badan Informasi Geospasial)

**URL:** https://tanahair.indonesia.go.id/portal-web

**Deskripsi:** Portal geospasial nasional yang dikelola oleh Badan Informasi Geospasial (BIG). Menyediakan akses terbuka terhadap data geospasial yang akurat dan terpercaya.

**Data yang tersedia:**
- Peta Rupa Bumi Indonesia (RBI) skala 1:25.000 dan 1:50.000
- Batas administrasi (provinsi, kabupaten, kecamatan, desa)
- Data tematik (transportasi, hidrologi, tutupan lahan)
- DEM (Digital Elevation Model)
- Citra satelit

**Format:** Shapefile (SHP), GeoJSON, GeoTIFF

**Cara akses:**
1. Buka https://tanahair.indonesia.go.id/portal-web/unduh
2. Daftar akun (gratis)
3. Pilih kategori data (RBI per Wilayah)
4. Unduh data sesuai kebutuhan

**Tips:** Data RBI sangat cocok untuk peta dasar dan batas administrasi.

---

### 2. Satu Data Indonesia (data.go.id)

**URL:** https://data.go.id

**Deskripsi:** Portal data terbuka nasional yang mengintegrasikan data dari berbagai kementerian dan lembaga pemerintah.

**Data yang tersedia:**
- Dataset statistik dari berbagai sektor
- Data kependudukan
- Data infrastruktur
- Data ekonomi dan sosial

**Format:** CSV, JSON, XLS

---

### 3. Badan Pusat Statistik (BPS)

**URL:** https://www.bps.go.id

**Deskripsi:** Sumber data statistik resmi Indonesia.

**Data yang tersedia:**
- Data kependudukan per wilayah
- Data ekonomi (PDRB, inflasi)
- Data infrastruktur
- Data sosial dan kesehatan

**Untuk Lampung:** https://lampung.bps.go.id

**Tips:** Data BPS sangat cocok untuk atribut non-spasial yang akan digabungkan dengan data GIS.

---

## 🗺️ Portal Data Provinsi Lampung

### 4. Satu Data Lampung (Open Data)

**URL:** https://opendata.lampungprov.go.id

**Deskripsi:** Portal data terbuka resmi Provinsi Lampung yang menyediakan akses transparan terhadap data pemerintah daerah.

**Data yang tersedia:**
- Data pembangunan daerah
- Data ekonomi dan industri
- Data kesehatan dan pendidikan
- Data infrastruktur
- Data lingkungan

**Tips:** Cari dataset dengan kata kunci sesuai tema proyek.

---

### 5. Geoportal Provinsi Lampung

**URL:** https://geoportal.lampungprov.go.id

**Deskripsi:** WebGIS Perencanaan Provinsi Lampung yang menyediakan informasi spasial komprehensif untuk perencanaan wilayah.

**Data yang tersedia:**
- Fasilitas pendidikan
- Fasilitas kesehatan
- Batas wilayah administrasi
- Data infrastruktur
- Data transportasi

**Tips:** Bisa digunakan untuk referensi dan digitasi data.

---

### 6. Satu Data Lampung (Portal Baru)

**URL:** https://data.lampungprov.go.id

**Deskripsi:** Platform visualisasi data terintegrasi untuk pengambilan kebijakan berbasis data.

**Fitur:**
- Visualisasi data interaktif
- Dataset terbuka dari OPD Lampung
- Perencanaan berbasis peta

---

## 🌍 Sumber Data Global / Open Source

### 7. OpenStreetMap (OSM)

**URL Utama:** https://www.openstreetmap.org

**Deskripsi:** Peta kolaboratif dunia yang bersifat terbuka. Data dapat digunakan secara gratis dengan atribusi.

**Cara mengunduh data OSM:**

#### A. Export Langsung (Area Kecil)
1. Buka https://www.openstreetmap.org
2. Zoom ke area yang diinginkan
3. Klik "Export" di kiri atas
4. Pilih area dengan "Manually select a different area"
5. Klik "Export"

**Batasan:** Maksimal 0.25 x 0.25 derajat koordinat

#### B. Overpass Turbo (Recommended)
**URL:** https://overpass-turbo.eu

**Keunggulan:** Bisa filter data spesifik (hanya parkir, hanya rumah sakit, dll)

**Contoh Query untuk Parkir di Bandar Lampung:**
```
[out:json][timeout:60];
area["name"="Bandar Lampung"]->.searchArea;
(
  node["amenity"="parking"](area.searchArea);
  way["amenity"="parking"](area.searchArea);
  relation["amenity"="parking"](area.searchArea);
);
out body;
>;
out skel qt;
```

**Contoh Query untuk Fasilitas Kesehatan:**
```
[out:json][timeout:60];
area["name"="Bandar Lampung"]->.searchArea;
(
  node["amenity"="hospital"](area.searchArea);
  node["amenity"="clinic"](area.searchArea);
  way["amenity"="hospital"](area.searchArea);
);
out body;
>;
out skel qt;
```

**Export Format:** GeoJSON, GPX, KML, OSM XML

#### C. Geofabrik (Data Besar)
**URL:** https://download.geofabrik.de/asia/indonesia.html

**Deskripsi:** Menyediakan extract OSM per negara/region dalam format siap pakai.

**Download untuk Indonesia:** https://download.geofabrik.de/asia/indonesia-latest.osm.pbf

**Format:** Shapefile, OSM PBF

#### D. BBBike Extract
**URL:** https://extract.bbbike.org

**Deskripsi:** Layanan extract OSM custom dengan area bebas pilih.

**Format output:** Shapefile, GeoJSON, PBF, Garmin, dan lainnya

---

### 8. Google Places API

**URL:** https://developers.google.com/maps/documentation/places/web-service

**Deskripsi:** API untuk mendapatkan data POI (Point of Interest) dengan informasi lengkap.

**Data yang tersedia:**
- Nama tempat
- Alamat lengkap
- Koordinat (lat, lng)
- Rating dan review
- Jam operasional
- Foto

**Cara akses:**
1. Buat project di Google Cloud Console
2. Enable Places API
3. Generate API Key
4. Gunakan Nearby Search atau Text Search

**Contoh Request:**
```
https://maps.googleapis.com/maps/api/place/textsearch/json?query=parkir+mall+bandar+lampung&key=YOUR_API_KEY
```

**Catatan:** Ada quota gratis per bulan, cocok untuk proyek akademis.

---

### 9. Natural Earth Data

**URL:** https://www.naturalearthdata.com

**Deskripsi:** Data vektor dan raster skala kecil untuk peta dunia.

**Data yang tersedia:**
- Batas negara
- Garis pantai
- Sungai dan danau
- Relief dan batimetri

**Format:** Shapefile, GeoTIFF

---

### 10. USGS Earth Explorer

**URL:** https://earthexplorer.usgs.gov

**Deskripsi:** Sumber citra satelit gratis (Landsat, SRTM DEM).

**Data yang tersedia:**
- Citra Landsat (30m resolution)
- SRTM DEM (30m resolution)
- ASTER DEM

---

### 11. Copernicus Open Access Hub

**URL:** https://scihub.copernicus.eu

**Deskripsi:** Citra satelit Sentinel dari European Space Agency.

**Data yang tersedia:**
- Sentinel-2 (10m multispectral)
- Sentinel-1 (SAR)

---

## 📍 API untuk Geocoding & POI

### 12. Nominatim (OpenStreetMap Geocoding)

**URL:** https://nominatim.openstreetmap.org

**Deskripsi:** Layanan geocoding gratis berbasis OSM.

**Contoh Request:**
```
https://nominatim.openstreetmap.org/search?q=Mall+Boemi+Kedaton,+Bandar+Lampung&format=json
```

**Output:** Koordinat dan informasi alamat

---

### 13. Mapbox Geocoding API

**URL:** https://docs.mapbox.com/api/search/geocoding/

**Deskripsi:** Geocoding dengan akurasi tinggi.

**Free tier:** 100,000 requests/bulan

---

## 📱 Pengumpulan Data Lapangan

### 14. KoBoToolbox

**URL:** https://www.kobotoolbox.org

**Deskripsi:** Platform survey mobile gratis untuk pengumpulan data lapangan.

**Fitur:**
- Form builder drag-and-drop
- Offline data collection
- GPS capture
- Photo capture

**Cocok untuk:** Validasi data lapangan, survey tambahan

---

### 15. ODK (Open Data Kit)

**URL:** https://getodk.org

**Deskripsi:** Tools open source untuk pengumpulan data mobile.

**Fitur:**
- Custom forms
- GPS tracking
- Offline capable

---

## 🔄 Tips Integrasi Data

### Workflow yang Disarankan

```
1. Peta Dasar (Base Map)
   └── INA-Geoportal: Batas administrasi
   └── OpenStreetMap: Jaringan jalan

2. Data Tematik Utama
   └── Google Places API: POI dengan rating
   └── OSM Overpass: Filter spesifik
   └── Survey lapangan: Validasi

3. Data Pendukung
   └── BPS: Statistik kependudukan
   └── Satu Data Lampung: Data pemerintah
   
4. Data Tambahan
   └── USGS/Copernicus: Citra satelit (jika perlu)
   └── Natural Earth: Konteks regional
```

### Checklist Sebelum Menggunakan Data

- [ ] Periksa lisensi data (boleh digunakan untuk akademis?)
- [ ] Catat sumber dan tanggal akses
- [ ] Verifikasi akurasi koordinat
- [ ] Konversi ke sistem proyeksi yang konsisten (EPSG:4326)
- [ ] Bersihkan data (hapus duplikat, isi yang kosong)

---

## 📚 Referensi Tambahan

### Tutorial QGIS
- https://docs.qgis.org/latest/en/docs/training_manual/

### Tutorial PostGIS
- https://postgis.net/workshops/postgis-intro/

### Learning OSM
- https://learnosm.org/id/

### Overpass API Language
- https://wiki.openstreetmap.org/wiki/Overpass_API/Language_Guide

---

## ⚠️ Catatan Penting

1. **Selalu cantumkan sumber data** dalam dokumentasi proyek
2. **Perhatikan lisensi** - mayoritas data pemerintah Indonesia bebas digunakan untuk keperluan non-komersial/akademis
3. **Data OSM** menggunakan lisensi ODbL - wajib atribusi
4. **Google Places API** memiliki Terms of Service yang harus dipatuhi
5. **Validasi data** sebelum digunakan - tidak semua data di internet akurat

---

*Dokumen ini disusun untuk mata kuliah Sistem Informasi Geografis (IF4051)*
*Program Studi Teknik Informatika - Institut Teknologi Sumatera*
