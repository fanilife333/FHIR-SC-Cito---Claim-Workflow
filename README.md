# FHIR IMPLEMENTATION STUDY: SC ITERATIVA & GAWAT JANIN

## 1. Ikhtisar Proyek

Proyek ini mendokumentasikan implementasi lengkap alur klinis dan finansial untuk kasus bedah **Sectio Caesarea Cito** akibat indikasi SC Iterativa dan Gawat Janin. Implementasi ini menggunakan standar **HL7 FHIR Release 4 (R4)** dan mematuhi panduan interoperabilitas **SATUSEHAT** Indonesia.

Semua data yang tersimpan di proyek ini telah berhasil di-POST ke server FHIR dan memiliki ID Permanen yang terverifikasi, menyelesaikan siklus data dari Rekam Medis Elektronik (RME) hingga pengajuan Klaim BPJS.

## 2. Tujuan Teknis

1.  Melakukan **Mapping** data klinis (Diagnosis, Prosedur, Obat) ke FHIR Resources standar.
2.  Mendemonstrasikan transaksi data klinis secara atomik (menggunakan FHIR Bundle Transaction).
3.  Menyediakan referensi ID Permanen untuk entitas **Master Data** dan **Transaksi Klinis**.
4.  Menyelesaikan integrasi alur **Klinis** ke alur **Finansial** melalui Resource `Claim`.

## 3. Struktur Direktori

Struktur file diatur berdasarkan jenis data dan fungsinya:

| Direktori              | Jenis Data                                                                       | Resources Kunci                                                   |
| :--------------------- | :------------------------------------------------------------------------------- | :---------------------------------------------------------------- |
| **`./entities`**       | Master Data                                                                      | `Organization`, `Patient`, `Practitioner`, `RelatedPerson`        |
| **`./clinical`**       | Transaksi Klinis                                                                 | `Encounter`, `Condition`, `Procedure`, `MedicationAdministration` |
| **`./financial`**      | Transaksi Finansial                                                              | `ChargeItem`, `Claim`                                             |
| **`./document`**       | Dokumen Klinis                                                                   | `Composition`                                                     |
| **`uuid_mapping.txt`** | **Dokumen Kunci Utama:** Daftar lengkap korelasi UUID dengan ID Permanen Server. | N/A                                                               |

## 4. Kunci Akses Data Utama

Berikut adalah ID Permanen (IHS ID) yang berfungsi sebagai kunci utama untuk mengambil keseluruhan riwayat kasus ini dari server FHIR:

| Data Poin           | FHIR Resource | Keterangan                     | ID Permanen |
| :------------------ | :------------ | :----------------------------- | :---------- |
| **Ringkasan Kasus** | `Composition` | Dokumen Ringkasan Medis Pulang | `51559834`  |
| **Pengajuan Klaim** | `Claim`       | Klaim Rawat Inap BPJS          | `51570495`  |
| **Episode Rawat**   | `Encounter`   | Kunjungan Rawat Inap SC        | `51559825`  |
| **Pasien Ibu**      | `Patient`     | Ny. Siti Aminah                | `51468381`  |

---

_Proyek ini merupakan referensi implementasi HL7 FHIR R4 di Indonesia._
