# Atribusi model 3D — Atlas 3D Onkologi & Paliatif (KEP 503), versi 2

Disusun 26 November 2026; diperbarui 27 November 2026 (warna pekat gaya atlas, paket 4a–4d) untuk Ns. Ahmad Fadhlur Rahman, M.Kep., Sp.Kep.Onk., STIKes RS Husada Jakarta.

## Sumber

Semua organ berasal dari **Human Reference Atlas 3D Reference Object Library**, NIH 3D (NIAID), lisensi **CC BY 4.0** (https://creativecommons.org/licenses/by/4.0/). Atribusi yang diminta halaman model: National Institute of Allergy and Infectious Disease (NIAID), NIH.

| Model | ID NIH 3D | Tautan | Dipakai di |
|---|---|---|---|
| Lung, Male | 3DPX-021008 | https://3d.nih.gov/entries/3DPX-021008 | Paket 1 |
| Main Bronchus, Male | 3DPX-021010 | https://3d.nih.gov/entries/3DPX-021010 | Paket 1 |
| Trachea, Male | 3DPX-021021 | https://3d.nih.gov/entries/3DPX-021021 | Paket 1 |
| Heart, Male | 3DPX-021000 | https://3d.nih.gov/entries/3DPX-021000 | Paket 1 |
| Blood Vasculature, Male | 3DPX-020997 | https://3d.nih.gov/entries/3DPX-020997 | Paket 1, 2, 3 |
| Brain, Male | 3DPX-020960 | https://3d.nih.gov/entries/3DPX-020960 | Paket 2 |
| Spinal Cord, Male | 3DPX-021018 | https://3d.nih.gov/entries/3DPX-021018 | Paket 2 |
| Pancreas, Male | 3DPX-021013 | https://3d.nih.gov/entries/3DPX-021013 | Paket 2 |
| Large Intestine, Male | 3DPX-021005 | https://3d.nih.gov/entries/3DPX-021005 | Paket 3 |
| Small Intestine, Male | 3DPX-021017 | https://3d.nih.gov/entries/3DPX-021017 | Paket 3 |
| Omentum, Male | 3DPX-023609 | https://3d.nih.gov/entries/3DPX-023609 | Paket 3 |
| Liver, Male | 3DPX-021007 | https://3d.nih.gov/entries/3DPX-021007 | Paket 3, 4a |
| Kidney, Male, Left / Right | 3DPX-021001 / 3DPX-021002 | https://3d.nih.gov/entries/3DPX-021001 ; https://3d.nih.gov/entries/3DPX-021002 | Paket 4a, 4c |
| Ureter, Male, Left / Right (termasuk pelvis & kaliks) | 3DPX-021023 / 3DPX-021024 | https://3d.nih.gov/entries/3DPX-021023 ; https://3d.nih.gov/entries/3DPX-021024 | Paket 4c |
| Urinary Bladder, Male | 3DPX-021025 | https://3d.nih.gov/entries/3DPX-021025 | Paket 4c |
| Thymus, Male | 3DPX-021020 | https://3d.nih.gov/entries/3DPX-021020 | Paket 4d |
| Spleen, Male | 3DPX-021019 | https://3d.nih.gov/entries/3DPX-021019 | Paket 4d |
| Lymph Node, Male | 3DPX-021009 | https://3d.nih.gov/entries/3DPX-021009 | Paket 4d |
| Palatine Tonsil, Male, Left / Right | 3DPX-021011 / 3DPX-021012 | https://3d.nih.gov/entries/3DPX-021011 ; https://3d.nih.gov/entries/3DPX-021012 | Paket 4d |
| Mouth, Male | 3DPX-022831 | https://3d.nih.gov/entries/3DPX-022831 | Paket 4d |
| Body, Male (hanya kulit) | 3DPX-021022 | https://3d.nih.gov/entries/3DPX-021022 | Paket 4c |

## Perubahan yang dilakukan

- Struktur kecil digabung per lobus/kelompok, jumlah poligon dikurangi (decimation), warna diganti, nama struktur diterjemahkan ke bahasa Indonesia.
- Entri "Lung, Male" (3DPX-021008) ternyata berisi geometri Visible Human **Female** (nama struktur `VH_F_...`). Model paru digeser 1,1 cm ke kiri, 3,3 cm ke atas, dan 8,4 cm ke depan agar pangkal bronkus lobarisnya bertemu ujung bronkus utama laki-laki; skala tidak diubah.
- Ditambahkan bentuk **ilustratif/skematik** buatan pengajar (bukan data pasien): pleksus seliakus, jalur nyeri viseral, tumor kolon sigmoid.
- Paket 3: hati HRA dan pembuluh hati HRA diganti dengan **hati, vena porta, vena hepatika, metastasis, dan sisa hati pascareseksi milik pasien nyata** (lihat bagian berikut). Hati HRA tetap tersedia sebagai lapisan pembanding.

## Data pasien (Paket 1 — toraks)

| Item | Keterangan |
|---|---|
| Koleksi | NSCLC-Radiogenomics, The Cancer Imaging Archive, diakses melalui NCI Imaging Data Commons |
| Pasien | R01-027, laki-laki, 76 tahun (de-identifikasi); NSCLC NOS, stadium T4, lobus kanan atas (data klinis koleksi) |
| File | (1) Segmentasi tumor oleh ahli, DICOM SEG f9fbddcf-e7a4-4dcd-96e3-d8d46414d309.dcm (7,6 MB, CC BY 3.0) — segmen berlabel "Heart" di file asli, terverifikasi sebagai tumor karena letaknya sama dengan nodul AI; (2) segmentasi paru dan nodul AI, BAMF Health AIMI annotations, f7a42495-940a-4cbc-a5de-136eba497a32.dcm (10,6 MB, CC BY 4.0) |
| Tumor | Sekitar 22 mL; kurang lebih 4,0 × 3,9 × 4,6 cm |
| Perubahan | Paru pasien (AI) disejajarkan ke paru model rujukan dengan ICP kaku + skala (skala 0,90, rotasi 7°, jarak permukaan median 5,8 mm). Tumor dipindahkan dengan rotasi dan posisi hasil penyejajaran, tetapi **ukurannya dipertahankan asli**. Hasilnya tumor menempel pada pertemuan vena brakiosefalika kanan dan vena kava superior (tumpang tindih maksimal 6 mm, dalam batas ketelitian penyejajaran), 1,5 cm dari trakea, 2,2 cm dari aorta asendens. |

**Sitasi wajib:**

- Data: Data for NSCLC Radiogenomics Collection [Data set]. The Cancer Imaging Archive. https://www.cancerimagingarchive.net/collection/nsclc-radiogenomics/ (CC BY 3.0)
- Publikasi: Bakr S, Gevaert O, Echegaray S, dkk. (2018). A radiogenomic dataset of non-small cell lung cancer. Scientific Data, 5, 180202. https://doi.org/10.1038/sdata.2018.202
- Segmentasi paru: BAMF Health AIMI annotations, NCI Imaging Data Commons (CC BY 4.0)

## Data pasien (Paket 3 — abdomen)

| Item | Keterangan |
|---|---|
| Koleksi | Colorectal-Liver-Metastases (CRLM), The Cancer Imaging Archive, diakses melalui NCI Imaging Data Commons |
| Pasien | CRLM-CT-1135, laki-laki, 61 tahun (de-identifikasi) |
| File | DICOM SEG 53aa7c1d-95ec-4618-b8c3-4934ea87cd80.dcm (10,4 MB), segmentasi manual |
| Segmen | Hati (1.540 mL), sisa hati pascareseksi (279 mL), vena hepatika, vena porta, satu metastasis (38 mL; sekitar 4 × 3,5 × 6,6 cm) |
| Lisensi | CC BY 4.0 |
| Perubahan | Mask diresampel isotropik 0,8 mm, diubah menjadi mesh (marching cubes), dihaluskan, disederhanakan; disejajarkan ke hati HRA laki-laki dengan ICP kaku + skala (skala 0,99, rotasi 8°, jarak permukaan median 6,4 mm); sisa hati digeser 1,2 mm ke dalam agar tidak berimpit dengan permukaan hati |

**Sitasi wajib (kebijakan TCIA):**

- Data: Simpson AL, Peoples J, Creasy JM, dkk. Preoperative CT and Survival Data for Patients Undergoing Resection of Colorectal Liver Metastases (Colorectal-Liver-Metastases), Version 2 [Data set]. The Cancer Imaging Archive. https://doi.org/10.7937/QXK2-QG03
- Publikasi: Simpson AL, dkk. (2024). Preoperative CT and survival data for patients undergoing resection of colorectal liver metastases. Scientific Data, 11, 172. https://doi.org/10.1038/s41597-024-02981-2
- TCIA: Clark K, dkk. (2013). The Cancer Imaging Archive (TCIA): Maintaining and Operating a Public Information Repository. Journal of Digital Imaging, 26(6), 1045–1057. https://doi.org/10.1007/s10278-013-9622-7

Data ini tidak boleh dipakai untuk mencoba mengenali atau menghubungi pasien.

## Data pasien (Paket 2 — jalur nyeri)

| Item | Keterangan |
|---|---|
| Koleksi | CPTAC-PDA Tumor Annotations (adenokarsinoma duktal pankreas), The Cancer Imaging Archive, diakses melalui NCI Imaging Data Commons |
| Pasien | C3L-05748, laki-laki, 65 tahun (de-identifikasi); lesi "Pre-Dose, PANCREAS – 1" |
| File | DICOM RTSTRUCT 2647e929-b315-407d-b3cb-d4880f5e5482.dcm (233 KB), kontur radiolog pada CT irisan 0,8 mm |
| Tumor | Sekitar 27 mL; kurang lebih 4,0 × 3,1 × 4,6 cm |
| Lisensi | CC BY 4.0 |
| Perubahan | Kontur dirasterisasi, diresampel isotropik 0,6 mm, diubah menjadi mesh dan dihaluskan. Hanya kontur tumor yang tersedia (tanpa organ pankreas pasien), sehingga tumor **ditempatkan di kaput pankreas model rujukan HRA**; ukuran dan orientasi tidak diubah. Ujung atas tumor yang datar berasal dari batas anotasi asli. |

**Sitasi wajib:**

- Data: Rozenfeld M, Jordan P. Annotations for The Clinical Proteomic Tumor Analysis Consortium Pancreatic Ductal Adenocarcinoma Collection (CPTAC-PDA-Tumor-Annotations) [Data set]. The Cancer Imaging Archive. https://doi.org/10.7937/bw9v-bx61
- TCIA: Clark K, dkk. (2013), lihat sitasi di atas.

## Teks atribusi siap tempel (slide kredit / footer)

> Model 3D: Human Reference Atlas 3D Reference Object Library, NIH 3D (NIAID), CC BY 4.0 — Lung (3DPX-021008), Main Bronchus (3DPX-021010), Trachea (3DPX-021021), Heart (3DPX-021000), Blood Vasculature (3DPX-020997), Brain (3DPX-020960), Spinal Cord (3DPX-021018), Pancreas (3DPX-021013), Large Intestine (3DPX-021005), Small Intestine (3DPX-021017), Omentum (3DPX-023609), Liver (3DPX-021007). Diubah: disederhanakan, diwarnai ulang, digabung; lesi ilustratif ditambahkan oleh pengajar.
>
> Hati dan metastasis (paket abdomen): Colorectal-Liver-Metastases, The Cancer Imaging Archive, CC BY 4.0, doi:10.7937/QXK2-QG03; pasien CRLM-CT-1135; diubah menjadi mesh dan disejajarkan ke model rujukan.
>
> Tumor paru (paket toraks): NSCLC-Radiogenomics, The Cancer Imaging Archive, CC BY 3.0; Bakr dkk. (2018) doi:10.1038/sdata.2018.202; pasien R01-027; ukuran asli, posisi dari penyejajaran paru.
>
> Tumor pankreas (paket jalur nyeri): CPTAC-PDA Tumor Annotations, The Cancer Imaging Archive, CC BY 4.0, doi:10.7937/bw9v-bx61; pasien C3L-05748; bentuk asli, posisi disesuaikan ke kaput pankreas model rujukan.

## Catatan pemakaian

- Jangan memakai logo NIH/DHHS di slide atau web (Ketentuan NIH 3D: https://3d.nih.gov/terms).
- Model untuk pendidikan, bukan untuk diagnosis atau terapi.
- Lesi rekaan yang tersisa hanya tumor kolon sigmoid; pleksus seliakus dan garis jalur nyeri tetap skematik.


## Perubahan versi 2 (27 November 2026)

- Semua paket memakai warna pekat gaya atlas anatomi (arteri merah, vena biru, saraf kuning, KGB hijau, lesi ungu), tanpa transparansi. Tombol "Tembus pandang" di web hanya membuat organ "cangkang" (paru, hati, ginjal, otak, kulit) tembus pandang bila ditekan.
- Struktur yang menutupi lesi disembunyikan sejak awal: lobus kanan atas (paket 1), belahan otak kiri (paket 2 dan 4d), hati utuh pasien (paket 3), paru kanan (paket 4b).
- Paket 4a–4d (penyakit non-kanker, Pertemuan V): organ normal HRA. Bentuk rekaan pengajar: efusi pleura, siluet kardiomegali, bula emfisema, kubah diafragma (dibentuk dari dasar paru, puncak hati, dan dasar jantung), fistula AV radiosefalika, kateter Tenckhoff dan cuff, plak kandidiasis oral, lesi toksoplasmosis, serta letak KGB (bentuk satu KGB HRA digandakan).
- Kulit lengan bawah kiri dan dinding perut diambil dari model Body, Male (3DPX-021022).

## Rujukan klinis paket 4 (terbuka, 2021–2026)

- McDonagh TA, Metra M, dkk. 2023 Focused Update of the 2021 ESC Guidelines for the diagnosis and treatment of acute and chronic heart failure. Eur Heart J. 2023;44(37):3627–39. https://doi.org/10.1093/eurheartj/ehad195
- McDonagh TA, Metra M, dkk. 2021 ESC Guidelines for the diagnosis and treatment of acute and chronic heart failure. Eur Heart J. 2021;42(36):3599–726. https://doi.org/10.1093/eurheartj/ehab368
- Global Initiative for Chronic Obstructive Lung Disease. Global Strategy for the Diagnosis, Management, and Prevention of COPD: 2026 Report. https://goldcopd.org/2026-gold-report-and-pocket-guide/
- KDIGO CKD Work Group. KDIGO 2024 Clinical Practice Guideline for the Evaluation and Management of Chronic Kidney Disease. Kidney Int. 2024;105(4S):S117–S314. https://kdigo.org/wp-content/uploads/2024/03/KDIGO-2024-CKD-Guideline.pdf
- Li PKT, Chow KM, Cho Y, dkk. ISPD peritonitis guideline recommendations: 2022 update on prevention and treatment. Perit Dial Int. 2022;42(2):110–53. https://doi.org/10.1177/08968608221080586
- World Health Organization. Consolidated guidelines on HIV prevention, testing, treatment, service delivery and monitoring. Geneva: WHO; 2021. https://www.who.int/publications/i/item/9789240031593
- World Health Organization. Identifying common opportunistic infections among people with advanced HIV disease: policy brief. Geneva: WHO; 2023. https://www.who.int/publications/i/item/9789240084957


## Perubahan versi 3 (5 Desember 2026): tekstur realistis

- Permukaan 28 organ utama (paru per lobus dan utuh, jantung dan ruang-ruangnya, septum-katup, hati, ginjal, pankreas, limpa, belahan otak) diberi tekstur realistis dengan fitur AI Texturing **Meshy AI** (https://www.meshy.ai) oleh pengajar. Bentuk, ukuran, dan posisi organ tidak berubah: tekstur dipasang pada mesh asli (NIH 3D/HRA dan data pasien TCIA) lalu dikembalikan ke koordinat semula (selisih posisi 0 mm).
- Tumor dan lesi data pasien, struktur skematik/ilustratif, area otak berkode warna, medula spinalis, pembuluh darah, tulang, dan kulit tetap memakai warna atlas agar maknanya tidak berubah.
- Tekstur dikompres ke 1024 px (WebP) agar ringan dibuka di laptop dan ponsel; viewer menambahkan cahaya lingkungan lembut hanya untuk organ bertekstur.


## Perubahan versi 4 (10 Desember 2026): struktur pendukung bertekstur dan susunan file baru

- 38 struktur pendukung kini bertekstur realistis Meshy AI (pembuluh darah toraks dan abdomen, vena porta dan hepatika, usus, omentum, hati rujukan, piramid dan pelvis ginjal, ureter, kandung kemih, lidah, mukosa mulut, gigi, mandibula, kelenjar ludah, tonsil, timus, dan trakea). Bentuk dan posisi tetap sama dengan model asli (selisih 0 mm).
- Hilus paru, trakea-karina paket toraks, bronkus utama, bronkus lobaris-segmental, dan pembuluh iliaka tetap memakai warna atlas karena file Meshy-nya berupa model baru yang bentuknya berbeda dari model asli.
- Susunan file baru: setiap paket terdiri dari berkas .gltf (struktur), .bin (geometri terkuantisasi, KHR_mesh_quantization), dan tekstur WebP bersama di folder `tekstur/`. Paket 5 tetap berkas .gltf.json lama. Berkas .gltf.json lama paket lain tidak dipakai lagi.

## Perubahan versi 5 (10 Desember 2026): seluruh model bertekstur

- Hilus paru, trakea-karina, bronkus utama, bronkus lobaris-segmental, dan pembuluh iliaka kini bertekstur Meshy AI (retekstur pada file asli, selisih posisi 0 mm).
- Tulang dan kulit bertekstur Meshy AI: vertebra servikal, lumbal L2–L4, sakrum-koksigis, tulang belakang utuh, vertebra rujukan pembanding, tulang panggul, kulit badan sisi kanan, kulit kepala (paket aromaterapi), kulit lengan bawah-tangan kiri, dan kulit dinding perut. Bentuk dan posisi sama dengan model asli; kulit dinding perut dipotong sehingga hanya menutup regio dinding perut.
- Vertebra torakal T1–T11 tetap berwarna atlas; ditambah 10 diskus intervertebralis torakal (bentuk disederhanakan, ditandai ilustratif).
- Paket 5 kini memakai susunan file baru (.gltf + dua berkas .bin). Semua berkas .gltf.json lama tidak dipakai lagi. Berkas .bin dimuat dengan penanda versi agar peramban tidak memakai salinan lama.
