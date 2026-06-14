# Product Requirements Document (PRD)
# Sistem PEMIRA Politeknik Negeri Cilacap

## 1. Ringkasan Produk

Sistem PEMIRA Politeknik Negeri Cilacap adalah platform pemilihan raya mahasiswa berbasis web untuk pemilihan Badan Eksekutif Mahasiswa (BEM) dan Badan Perwakilan Mahasiswa (BPM). Sistem digunakan untuk voting asli mahasiswa Politeknik Negeri Cilacap, sehingga kebutuhan utama sistem adalah keamanan, kontrol sesi voting per kelas, anonimitas pilihan, monitoring operasional, serta transparansi hasil melalui halaman Live Suara.

Sistem memiliki tiga role utama:

1. **Admin** sebagai pengelola penuh sistem.
2. **Petugas** sebagai operator lapangan yang menjalankan voting per kelas.
3. **Voter** sebagai mahasiswa yang melakukan pemilihan BEM dan BPM.

---

## 2. Tujuan Sistem

Sistem PEMIRA Politeknik Negeri Cilacap bertujuan menyediakan platform voting berbasis web untuk pemilihan BEM dan BPM yang aman, transparan, dan terkontrol. Sistem memastikan setiap voter hanya dapat memberikan suara satu kali dengan memilih satu paslon BEM dan satu paslon BPM dalam satu proses submit final.

## Sistem juga mendukung pengelolaan sesi voting berbasis kelas, pengaturan waktu pemungutan suara, monitoring pelaksanaan voting, serta penyajian hasil suara secara real-time tanpa mengungkap identitas pilihan voter. Selain itu, sistem menyediakan fitur administrasi untuk pengelolaan data, pelaporan, pencadangan data, dan pencatatan aktivitas sistem.

## 3. Ruang Lingkup Sistem

Sistem mencakup:

1. Landing page publik.
2. CMS landing page.
3. Login admin, petugas, dan voter.
4. Dashboard admin.
5. Dashboard petugas.
6. Dashboard voter.
7. Periode Pemira.
8. Data jurusan.
9. Data prodi.
10. Data kelas.
11. Data voter.
12. Import voter Excel.
13. Generate password voter.
14. Kirim password voter melalui email.
15. Data petugas.
16. Data organisasi.
17. Data kandidat BEM dan BPM.
18. Sesi voting per kelas.
19. Time management.
20. Extend voting.
21. Stop voting.
22. Draft pilihan voter.
23. Submit final suara BEM dan BPM.
24. Monitoring login dan voting.
25. Live Suara publik.
26. Hasil voting admin.
27. Export data.
28. Full database backup.
29. Logs sistem.

---

## 4. Role dan Hak Akses

### 4.1 Admin

Admin dapat:

1. Login ke dashboard admin.
2. Mengelola periode pemira.
3. Menentukan periode pemira aktif.
4. Mengelola CMS landing page.
5. Mengelola jurusan.
6. Mengelola prodi.
7. Mengelola kelas.
8. Mengelola voter secara manual.
9. Import voter melalui Excel.
10. Generate password voter.
11. Kirim password voter ke email.
12. Kirim ulang password voter dengan password baru.
13. Mengelola petugas.
14. Mengatur atau reset password petugas.
15. Mengelola organisasi BEM dan BPM.
16. Mengelola kandidat BEM dan BPM.
17. Mengatur durasi default voting.
18. Mengatur durasi khusus per kelas.
19. Mengatur durasi khusus untuk beberapa kelas sekaligus.
20. Membuka/menyiapkan kelas secara bulk.
21. Mengunci kelas.
22. Melihat status seluruh sesi voting.
23. Menyetujui atau menolak request extend.
24. Menyetujui atau menolak request stop.
25. Melihat monitoring seluruh kelas.
26. Melihat hasil voting agregat.
27. Melihat halaman Live Suara.
28. Export hasil voting.
29. Export voter.
30. Export belum voting.
31. Export logs.
32. Full database backup.
33. Melihat seluruh logs sistem.

Admin tidak bisa melihat dan mengubah relasi langsung antara voter dan kandidat yang dipilih.

### 4.2 Petugas

Petugas dapat:

1. Login ke dashboard petugas.
2. Melihat kelas Ready yang sudah dibuka admin.
3. Mengambil dan start satu kelas pada satu waktu.
4. Melihat timer kelas yang sedang ditangani.
5. Melihat jumlah total voter kelas.
6. Melihat jumlah voter online.
7. Melihat jumlah voter pernah login.
8. Melihat jumlah voter belum login.
9. Melihat data lengkap voter belum login.
10. Melihat jumlah voter sudah voting.
11. Melihat jumlah voter belum voting.
12. Melihat data lengkap voter belum voting.
13. Mengajukan extend voting kepada admin.
14. Mengajukan stop voting kepada admin.
15. Melihat status approval request.
16. Melihat riwayat aksi sendiri.

Petugas tidak dapat:

1. Melihat hasil suara kandidat.
2. Melihat siapa memilih siapa.
3. Mengubah data kandidat.
4. Mengubah data voter.
5. Menghapus suara.
6. Reset suara voter.
7. Stop voting langsung tanpa approval admin.
8. Extend voting langsung tanpa approval admin.
9. Mengambil dua kelas aktif sekaligus.

Aturan petugas:

1. Semua petugas bisa melihat kelas Ready.
2. Satu kelas hanya bisa diambil satu petugas.
3. Satu petugas hanya bisa memegang satu kelas aktif.
4. Jika petugas sudah selesai lalu start kelas lain, monitoring kelas lama hangus dari dashboard petugas.
5. Data kelas lama tetap tersimpan di admin, logs, hasil, dan arsip.

### 4.3 Voter

Voter dapat:

1. Login menggunakan NIM dan password.
2. Melihat dashboard voter.
3. Melihat tutorial voting setelah login.
4. Melihat status kelasnya.
5. Melakukan voting jika kelas sedang Live.
6. Memilih satu paslon BEM.
7. Memilih satu paslon BPM.
8. Melakukan verifikasi pilihan per organisasi.
9. Melakukan review final.
10. Submit final suara BEM dan BPM satu paket.
11. Melihat status/bukti bahwa voting sudah selesai.

Voter tidak dapat:

1. Voting sebelum kelas Live.
2. Voting setelah timer habis.
3. Voting jika kelas belum dibuka admin.
4. Voting lebih dari satu kali.
5. Mengubah suara setelah submit final.
6. Login ulang ke halaman voting setelah sudah submit final.
7. Mengganti password.
8. Login dari lebih dari satu device/session.
9. Logout bebas selama sesi voting aktif.

---

## 5. Struktur Data Kampus

Struktur data utama:

**Periode Pemira → Jurusan → Prodi → Kelas → Voter**

### 5.1 Jurusan

1. Jurusan Rekayasa Elektro dan Mekatronika
2. Jurusan Rekayasa Mesin dan Industri Pertanian
3. Jurusan Komputer dan Bisnis

### 5.2 Prodi

#### Jurusan Rekayasa Elektro dan Mekatronika

1. D3 Teknik Elektronika
2. D3 Teknik Listrik
3. Sarjana Terapan/D4 Teknologi Rekayasa Mekatronika

#### Jurusan Rekayasa Mesin dan Industri Pertanian

1. D3 Teknik Mesin
2. Sarjana Terapan/D4 Teknik Pengendalian Pencemaran Lingkungan
3. Sarjana Terapan/D4 Pengembangan Produk Agroindustri
4. Sarjana Terapan/D4 Teknologi Rekayasa Energi Terbarukan
5. Sarjana Terapan/D4 Teknologi Rekayasa Kimia Industri

#### Jurusan Komputer dan Bisnis

1. D3 Teknik Informatika
2. Sarjana Terapan/D4 Rekayasa Keamanan Siber
3. Sarjana Terapan/D4 Teknologi Rekayasa Multimedia
4. Sarjana Terapan/D4 Rekayasa Perangkat Lunak
5. Sarjana Terapan/D4 Akuntansi Lembaga Keuangan Syariah

### 5.3 Format Kelas

Format kelas menggunakan spasi, bukan strip.

Contoh benar:

1. RKS 1A
2. TRM 2B
3. TI 3A
4. TLI 1B

Contoh salah:

1. RKS-1A
2. TRM-2B

---

## 6. Organisasi dan Kandidat

Organisasi:

1. Badan Eksekutif Mahasiswa (BEM)
2. Badan Perwakilan Mahasiswa (BPM)

Aturan kandidat:

1. Semua voter memilih kandidat yang sama.
2. Kandidat tidak terikat jurusan/prodi/kelas.
3. Setiap organisasi memiliki 2 paslon.
4. Setiap paslon memakai 1 foto yang berisi 2 orang.
5. Foto paslon tampil di landing page, voting voter, dashboard kandidat, dan Live Suara.

Field kandidat:

| Field             | Keterangan                   |
| ----------------- | ---------------------------- |
| id                | Primary key                  |
| period_id         | Periode Pemira               |
| organization_id   | BEM/BPM                      |
| ballot_number     | Nomor urut                   |
| candidate_name    | Nama paslon                  |
| photo_url         | Foto 1 paslon berisi 2 orang |
| vision            | Visi                         |
| mission           | Misi                         |
| short_description | Deskripsi singkat            |
| status            | Active/Inactive              |
| created_at        | Waktu dibuat                 |
| updated_at        | Waktu diubah                 |

---

## 7. Periode Pemira

Sistem harus memiliki satu periode aktif.

Contoh periode:

- PEMIRA 2025/2026

Jika periode aktif adalah 2025/2026, tahun tampil pada navbar, dashboard, landing page, Live Suara, dan data aktif dapat menggunakan tahun 2026.

Field periode:

| Field                     | Keterangan                   |
| ------------------------- | ---------------------------- |
| id                        | Primary key                  |
| name                      | Contoh: PEMIRA 2025/2026     |
| display_year              | Contoh: 2026                 |
| election_date             | Tanggal pemilihan            |
| general_start_time        | Jam mulai informasi publik   |
| general_end_time          | Jam selesai informasi publik |
| election_time_description | Deskripsi waktu pemilihan    |
| status                    | Active/Archived              |
| created_at                | Waktu dibuat                 |
| updated_at                | Waktu diubah                 |

---

## 8. Time Management

Time Management mengatur seluruh aspek waktu voting.

Fitur:

1. Durasi default voting.
2. Durasi khusus per kelas.
3. Durasi khusus bulk untuk beberapa kelas.
4. Grace redirect untuk voter sudah voting.
5. Grace session untuk voter belum voting.
6. Batas maksimal extend.
7. Request extend dari petugas.
8. Approval extend oleh admin.
9. Request stop dari petugas.
10. Approval stop oleh admin.
11. Waktu pemilihan yang tampil di landing page.
12. Deskripsi waktu pemilihan yang dapat diedit admin.

Aturan waktu:

1. Timer wajib menggunakan waktu server.
2. Petugas tidak boleh pause timer.
3. Petugas tidak boleh stop langsung.
4. Petugas tidak boleh extend langsung.
5. Stop dan extend harus lewat approval admin.
6. Voter yang sudah submit final tidak bisa voting ulang walaupun sesi diperpanjang.
7. Voter yang baru draft dapat melanjutkan dari draft terakhir selama sesi kembali aktif karena extend.

Grace period:

| Kondisi voter                      | Aturan                                                                                                           |
| ---------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| Sudah submit final                 | Setelah sesi selesai, tampil bukti/terima kasih selama 5 menit, lalu redirect ke landing page dan session dikill |
| Belum submit final                 | Tampil status belum voting, session tetap hidup maksimal 30 menit                                                |
| Draft sebagian                     | Tidak dianggap sah jika tidak submit final                                                                       |
| Sudah submit final lalu ada extend | Tidak boleh masuk voting lagi                                                                                    |
| Belum final lalu ada extend        | Bisa lanjut dari draft terakhir                                                                                  |

---

## 9. Sesi Voting Per Kelas

Semua kelas awalnya Locked. Admin membuka kelas secara bulk sesuai kondisi lapangan. Setelah dibuka, kelas menjadi Ready. Semua petugas dapat melihat kelas Ready. Petugas mengambil satu kelas dan menekan Start. Kelas berubah menjadi Live dan timer berjalan.

Status sesi kelas:

| Status         | Arti                                                |
| -------------- | --------------------------------------------------- |
| Locked         | Kelas belum dibuka admin                            |
| Ready          | Kelas sudah dibuka admin dan siap diambil petugas   |
| Live           | Voting sedang berjalan                              |
| Pending Extend | Petugas meminta perpanjangan waktu                  |
| Pending Stop   | Petugas meminta penghentian sesi                    |
| Finished       | Sesi selesai karena timer habis atau stop disetujui |
| Closed         | Sesi ditutup penuh dan session voter dikill         |

Aturan:

1. Kelas harus Ready sebelum bisa distart.
2. Satu kelas hanya bisa diambil satu petugas.
3. Satu petugas hanya bisa memegang satu kelas Live.
4. Petugas tidak dapat start kelas lain jika masih memegang kelas Live.
5. Setelah sesi selesai, petugas dapat mengambil kelas Ready lain.
6. Jika petugas mengambil kelas baru, monitoring kelas lama hangus dari dashboard petugas.
7. Data kelas lama tetap tersimpan untuk admin.

---

## 10. Alur Voting Voter

Voting dilakukan satu paket untuk BEM dan BPM.

Alur:

1. Voter login menggunakan NIM dan password.
2. Sistem mengecek akun, session, periode, dan status kelas.
3. Jika kelas belum Live, voter melihat pesan menunggu arahan petugas.
4. Jika kelas Live, voter masuk halaman voting.
5. Voter memilih kandidat BEM.
6. Sistem menampilkan verifikasi pilihan BEM.
7. Jika voter konfirmasi, pilihan BEM disimpan sebagai draft.
8. Voter memilih kandidat BPM.
9. Sistem menampilkan verifikasi pilihan BPM.
10. Jika voter konfirmasi, pilihan BPM disimpan sebagai draft.
11. Sistem menampilkan review final BEM dan BPM.
12. Voter klik Kirim Suara Final.
13. Sistem menyimpan suara BEM dan BPM sebagai suara sah.
14. Status voter berubah menjadi Sudah Voting.
15. Voter tidak dapat voting ulang.
16. Voter tidak dapat login ulang ke halaman voting.

Jika waktu habis sebelum submit final, status voter tetap Belum Voting walaupun sudah memiliki draft.

---

## 11. Anonimitas Suara

Prinsip anonimitas:

1. Sistem dapat mengetahui voter sudah voting atau belum.
2. Sistem tidak boleh menampilkan voter memilih kandidat siapa.
3. Petugas tidak boleh melihat hasil suara kandidat.
4. Admin tidak boleh melihat relasi voter dan kandidat.
5. Live Suara hanya menampilkan agregat.
6. Data sudah voting untuk petugas hanya berupa jumlah.
7. Data belum login dan belum voting boleh tampil lengkap untuk monitoring.

Rekomendasi teknis:

1. Tabel status voter dipisahkan dari tampilan hasil suara.
2. Tabel vote hanya digunakan untuk agregasi hasil.
3. Tidak ada halaman yang menampilkan pasangan `voter_id -> candidate_id`.
4. Jika secara teknis `voter_id` diperlukan untuk constraint pencegahan dobel vote, aksesnya harus dibatasi ketat dan tidak diekspos di UI.

---

## 12. Landing Page dan CMS

Landing page publik menggunakan style navbar/footer existing.

Urutan section:

1. Navbar.
2. Hero Section.
3. About Pemira.
4. Kandidat BEM dan BPM.
5. Video Tutorial Login.
6. Waktu Pemilihan.
7. Himbauan Pemira.
8. Footer/Narahubung.

Keterangan:

1. Kandidat diletakkan setelah About Pemira.
2. Live Suara diakses melalui navbar dan CTA hero.
3. Himbauan diletakkan di bagian bawah.
4. Narahubung diletakkan di footer.
5. Video Tutorial Login tampil publik di landing page.
6. Tutorial voting tampil setelah login voter.
7. Timeline tidak diperlukan.

CMS admin dapat mengedit:

1. Hero title.
2. Hero subtitle.
3. CTA text.
4. About Pemira.
5. Video Tutorial Login.
6. Waktu Pemilihan.
7. Deskripsi waktu pemilihan.
8. Himbauan Pemira.
9. Footer/Narahubung.

---

## 13. Live Suara

Live Suara adalah halaman publik terpisah dari landing page.

Akses:

1. Navbar.
2. CTA hero landing page.

Live Suara wajib menampilkan:

1. Total suara masuk.
2. Total voter.
3. Persentase partisipasi.
4. Jumlah suara mentah per paslon BEM.
5. Persentase suara per paslon BEM.
6. Grafik/chart BEM.
7. Foto paslon BEM.
8. Jumlah suara mentah per paslon BPM.
9. Persentase suara per paslon BPM.
10. Grafik/chart BPM.
11. Foto paslon BPM.
12. Filter per jurusan.
13. Waktu terakhir update.

Filter:

1. Semua Jurusan.
2. Jurusan Rekayasa Elektro dan Mekatronika.
3. Jurusan Rekayasa Mesin dan Industri Pertanian.
4. Jurusan Komputer dan Bisnis.

Live Suara tidak menampilkan:

1. Nama voter.
2. Data belum login.
3. Data belum voting.
4. Relasi voter dan kandidat.
5. Data detail kelas untuk publik.

---

## 14. Dashboard dan Menu

### 14.1 Menu Admin

1. Dashboard
2. Sesi Voting
3. Time Management
4. CMS Landing Page
5. Organisasi
6. Kandidat
7. Jurusan
8. Prodi
9. Kelas
10. Voter
11. Petugas
12. Belum Voting
13. Hasil Voting
14. Live Suara
15. Backup & Export
16. Logs
17. Keluar

### 14.2 Menu Petugas

1. Dashboard Petugas
2. Sesi Kelas
3. Monitoring Pemilih
4. Riwayat Aksi
5. Keluar

### 14.3 Menu Voter

1. Dashboard
2. Tutorial Voting
3. Voting
4. Bukti Voting
5. Keluar sesuai aturan session

---

## 15. ERD

```mermaid
erDiagram
    USERS {
        bigint id PK
        string role
        string name
        string email
        string nim
        string password_hash
        string account_status
        datetime last_login_at
        datetime last_active_at
        datetime created_at
        datetime updated_at
    }

    ELECTION_PERIODS {
        bigint id PK
        string name
        int display_year
        date election_date
        time general_start_time
        time general_end_time
        text election_time_description
        string status
        datetime created_at
        datetime updated_at
    }

    DEPARTMENTS {
        bigint id PK
        string name
        string status
        datetime created_at
        datetime updated_at
    }

    STUDY_PROGRAMS {
        bigint id PK
        bigint department_id FK
        string name
        string degree_level
        string status
        datetime created_at
        datetime updated_at
    }

    CLASSROOMS {
        bigint id PK
        bigint period_id FK
        bigint department_id FK
        bigint study_program_id FK
        string name
        string status
        datetime created_at
        datetime updated_at
    }

    VOTER_PROFILES {
        bigint id PK
        bigint user_id FK
        bigint period_id FK
        bigint department_id FK
        bigint study_program_id FK
        bigint classroom_id FK
        string login_status
        string voting_status
        string active_device_token
        datetime voted_at
        datetime created_at
        datetime updated_at
    }

    OFFICER_PROFILES {
        bigint id PK
        bigint user_id FK
        bigint active_session_id FK
        string status
        datetime created_at
        datetime updated_at
    }

    ORGANIZATIONS {
        bigint id PK
        bigint period_id FK
        string code
        string name
        string status
        datetime created_at
        datetime updated_at
    }

    CANDIDATES {
        bigint id PK
        bigint period_id FK
        bigint organization_id FK
        int ballot_number
        string candidate_name
        string photo_url
        text vision
        text mission
        text short_description
        string status
        datetime created_at
        datetime updated_at
    }

    VOTING_SESSIONS {
        bigint id PK
        bigint period_id FK
        bigint classroom_id FK
        bigint started_by_user_id FK
        int duration_minutes
        datetime ready_at
        datetime started_at
        datetime ended_at
        datetime closed_at
        string status
        datetime created_at
        datetime updated_at
    }

    SESSION_TIME_OVERRIDES {
        bigint id PK
        bigint period_id FK
        bigint classroom_id FK
        int duration_minutes
        string reason
        bigint created_by_user_id FK
        datetime created_at
        datetime updated_at
    }

    SESSION_REQUESTS {
        bigint id PK
        bigint session_id FK
        bigint requested_by_user_id FK
        bigint reviewed_by_user_id FK
        string request_type
        int requested_minutes
        text reason
        string status
        datetime requested_at
        datetime reviewed_at
    }

    VOTE_DRAFTS {
        bigint id PK
        bigint voter_profile_id FK
        bigint session_id FK
        bigint bem_candidate_id FK
        bigint bpm_candidate_id FK
        string draft_status
        datetime bem_confirmed_at
        datetime bpm_confirmed_at
        datetime created_at
        datetime updated_at
    }

    VOTES {
        bigint id PK
        bigint period_id FK
        bigint session_id FK
        bigint organization_id FK
        bigint candidate_id FK
        string anonymous_ballot_code
        datetime submitted_at
    }

    VOTER_BALLOT_STATUS {
        bigint id PK
        bigint voter_profile_id FK
        bigint session_id FK
        string status
        datetime final_submitted_at
        datetime created_at
        datetime updated_at
    }

    LOGIN_SESSIONS {
        bigint id PK
        bigint user_id FK
        string device_token
        string ip_address
        string user_agent
        string status
        datetime login_at
        datetime last_seen_at
        datetime expired_at
    }

    CMS_SECTIONS {
        bigint id PK
        bigint period_id FK
        string section_key
        string title
        text content
        string media_url
        string status
        datetime created_at
        datetime updated_at
    }

    PASSWORD_EMAIL_LOGS {
        bigint id PK
        bigint user_id FK
        string email
        string status
        string error_message
        datetime sent_at
        bigint sent_by_user_id FK
    }

    EXPORT_JOBS {
        bigint id PK
        bigint period_id FK
        bigint created_by_user_id FK
        string export_type
        string file_url
        string status
        datetime created_at
        datetime finished_at
    }

    BACKUP_JOBS {
        bigint id PK
        bigint created_by_user_id FK
        string backup_type
        string file_url
        string status
        datetime created_at
        datetime finished_at
    }

    AUDIT_LOGS {
        bigint id PK
        bigint actor_user_id FK
        string actor_role
        string action
        string target_type
        string target_id
        text description
        string ip_address
        string user_agent
        datetime created_at
    }

    ELECTION_PERIODS ||--o{ CLASSROOMS : has
    ELECTION_PERIODS ||--o{ ORGANIZATIONS : has
    ELECTION_PERIODS ||--o{ CANDIDATES : has
    ELECTION_PERIODS ||--o{ VOTER_PROFILES : has
    ELECTION_PERIODS ||--o{ VOTING_SESSIONS : has
    ELECTION_PERIODS ||--o{ CMS_SECTIONS : has
    ELECTION_PERIODS ||--o{ EXPORT_JOBS : has

    DEPARTMENTS ||--o{ STUDY_PROGRAMS : contains
    DEPARTMENTS ||--o{ CLASSROOMS : contains
    DEPARTMENTS ||--o{ VOTER_PROFILES : contains

    STUDY_PROGRAMS ||--o{ CLASSROOMS : contains
    STUDY_PROGRAMS ||--o{ VOTER_PROFILES : contains

    CLASSROOMS ||--o{ VOTER_PROFILES : contains
    CLASSROOMS ||--o{ VOTING_SESSIONS : has
    CLASSROOMS ||--o{ SESSION_TIME_OVERRIDES : has

    USERS ||--o| VOTER_PROFILES : owns
    USERS ||--o| OFFICER_PROFILES : owns
    USERS ||--o{ LOGIN_SESSIONS : has
    USERS ||--o{ AUDIT_LOGS : performs
    USERS ||--o{ PASSWORD_EMAIL_LOGS : receives

    ORGANIZATIONS ||--o{ CANDIDATES : has
    ORGANIZATIONS ||--o{ VOTES : receives

    CANDIDATES ||--o{ VOTES : gets

    VOTING_SESSIONS ||--o{ SESSION_REQUESTS : has
    VOTING_SESSIONS ||--o{ VOTE_DRAFTS : has
    VOTING_SESSIONS ||--o{ VOTES : has
    VOTING_SESSIONS ||--o{ VOTER_BALLOT_STATUS : has

    VOTER_PROFILES ||--o{ VOTE_DRAFTS : creates
    VOTER_PROFILES ||--o{ VOTER_BALLOT_STATUS : has
```

---

## 16. Class Diagram

```mermaid
classDiagram
    class User {
        +id: bigint
        +role: Role
        +name: string
        +email: string
        +nim: string
        +passwordHash: string
        +accountStatus: AccountStatus
        +lastLoginAt: datetime
        +lastActiveAt: datetime
        +login()
        +logout()
        +verifyPassword()
    }

    class Admin {
        +openClassesBulk()
        +approveExtend()
        +rejectExtend()
        +approveStop()
        +rejectStop()
        +exportData()
        +backupDatabase()
        +manageCms()
    }

    class Officer {
        +startClassSession()
        +requestExtend()
        +requestStop()
        +viewClassMonitoring()
    }

    class Voter {
        +selectBemCandidate()
        +selectBpmCandidate()
        +confirmDraft()
        +submitFinalVote()
        +viewVotingProof()
    }

    class ElectionPeriod {
        +id: bigint
        +name: string
        +displayYear: int
        +electionDate: date
        +status: PeriodStatus
        +activate()
        +archive()
    }

    class Department {
        +id: bigint
        +name: string
        +status: string
    }

    class StudyProgram {
        +id: bigint
        +departmentId: bigint
        +name: string
        +degreeLevel: string
        +status: string
    }

    class Classroom {
        +id: bigint
        +periodId: bigint
        +departmentId: bigint
        +studyProgramId: bigint
        +name: string
        +status: string
        +lock()
        +markReady()
    }

    class Organization {
        +id: bigint
        +periodId: bigint
        +code: string
        +name: string
        +status: string
    }

    class Candidate {
        +id: bigint
        +periodId: bigint
        +organizationId: bigint
        +ballotNumber: int
        +candidateName: string
        +photoUrl: string
        +vision: text
        +mission: text
        +activate()
        +deactivate()
    }

    class VotingSession {
        +id: bigint
        +periodId: bigint
        +classroomId: bigint
        +startedByUserId: bigint
        +durationMinutes: int
        +startedAt: datetime
        +endedAt: datetime
        +closedAt: datetime
        +status: SessionStatus
        +start()
        +finish()
        +close()
        +extend(minutes)
        +isLive()
        +remainingTime()
    }

    class SessionRequest {
        +id: bigint
        +sessionId: bigint
        +requestedByUserId: bigint
        +reviewedByUserId: bigint
        +requestType: RequestType
        +requestedMinutes: int
        +reason: text
        +status: RequestStatus
        +approve()
        +reject()
    }

    class VoterProfile {
        +id: bigint
        +userId: bigint
        +periodId: bigint
        +departmentId: bigint
        +studyProgramId: bigint
        +classroomId: bigint
        +loginStatus: LoginStatus
        +votingStatus: VotingStatus
        +activeDeviceToken: string
        +markOnline()
        +markVoted()
    }

    class VoteDraft {
        +id: bigint
        +voterProfileId: bigint
        +sessionId: bigint
        +bemCandidateId: bigint
        +bpmCandidateId: bigint
        +draftStatus: DraftStatus
        +confirmBem()
        +confirmBpm()
        +isComplete()
    }

    class Vote {
        +id: bigint
        +periodId: bigint
        +sessionId: bigint
        +organizationId: bigint
        +candidateId: bigint
        +anonymousBallotCode: string
        +submittedAt: datetime
    }

    class VoterBallotStatus {
        +id: bigint
        +voterProfileId: bigint
        +sessionId: bigint
        +status: VotingStatus
        +finalSubmittedAt: datetime
        +markFinalSubmitted()
    }

    class AuthService {
        +loginAdmin()
        +loginOfficer()
        +loginVoter()
        +validateSingleDevice()
        +killSession()
        +heartbeat()
    }

    class VotingService {
        +saveDraftBem()
        +saveDraftBpm()
        +submitFinalVote()
        +validateVotingEligibility()
        +preventDuplicateVote()
    }

    class SessionService {
        +openClassesBulk()
        +startSession()
        +requestExtend()
        +approveExtend()
        +requestStop()
        +approveStop()
        +closeExpiredSessions()
    }

    class LiveResultService {
        +getPublicResults()
        +filterByDepartment()
        +calculateParticipation()
        +calculatePercentages()
    }

    class EmailService {
        +sendVoterPassword()
        +resendVoterPassword()
        +sendOfficerPassword()
    }

    class AuditLogService {
        +record()
        +searchLogs()
        +exportLogs()
    }

    User <|-- Admin
    User <|-- Officer
    User <|-- Voter

    ElectionPeriod "1" --> "many" Classroom
    ElectionPeriod "1" --> "many" Organization
    ElectionPeriod "1" --> "many" Candidate
    ElectionPeriod "1" --> "many" VoterProfile
    Department "1" --> "many" StudyProgram
    StudyProgram "1" --> "many" Classroom
    Classroom "1" --> "many" VoterProfile
    Classroom "1" --> "many" VotingSession
    Organization "1" --> "many" Candidate
    VotingSession "1" --> "many" SessionRequest
    VotingSession "1" --> "many" VoteDraft
    VotingSession "1" --> "many" Vote
    VoterProfile "1" --> "many" VoteDraft
    VoterProfile "1" --> "many" VoterBallotStatus
    Candidate "1" --> "many" Vote

    AuthService --> User
    VotingService --> VoteDraft
    VotingService --> Vote
    VotingService --> VoterBallotStatus
    SessionService --> VotingSession
    SessionService --> SessionRequest
    LiveResultService --> Vote
    EmailService --> User
    AuditLogService --> User
```

---

## 17. Use Case Diagram

```mermaid
flowchart LR
    Admin([Admin])
    Officer([Petugas])
    Voter([Voter])
    Public([Publik])
    System([Sistem])

    subgraph AdminUseCases[Use Case Admin]
        UC1[Kelola Periode Pemira]
        UC2[Kelola CMS Landing Page]
        UC3[Kelola Jurusan]
        UC4[Kelola Prodi]
        UC5[Kelola Kelas]
        UC6[Kelola Voter]
        UC7[Import Voter Excel]
        UC8[Kirim Password Voter]
        UC9[Kelola Petugas]
        UC10[Kelola Organisasi]
        UC11[Kelola Kandidat]
        UC12[Atur Time Management]
        UC13[Buka Kelas Bulk]
        UC14[Approve Extend Voting]
        UC15[Approve Stop Voting]
        UC16[Lihat Monitoring]
        UC17[Lihat Hasil Voting]
        UC18[Export Data]
        UC19[Full Database Backup]
        UC20[Lihat Logs]
    end

    subgraph OfficerUseCases[Use Case Petugas]
        UC21[Lihat Kelas Ready]
        UC22[Ambil dan Start Kelas]
        UC23[Monitor Login Voter]
        UC24[Monitor Belum Voting]
        UC25[Ajukan Extend]
        UC26[Ajukan Stop]
        UC27[Lihat Riwayat Aksi]
    end

    subgraph VoterUseCases[Use Case Voter]
        UC28[Login dengan NIM dan Password]
        UC29[Lihat Tutorial Voting]
        UC30[Pilih Kandidat BEM]
        UC31[Verifikasi Pilihan BEM]
        UC32[Pilih Kandidat BPM]
        UC33[Verifikasi Pilihan BPM]
        UC34[Review Final]
        UC35[Submit Suara Final]
        UC36[Lihat Bukti Voting]
    end

    subgraph PublicUseCases[Use Case Publik]
        UC37[Lihat Landing Page]
        UC38[Lihat Kandidat]
        UC39[Lihat Video Tutorial Login]
        UC40[Lihat Live Suara]
        UC41[Filter Live Suara Per Jurusan]
    end

    subgraph SystemUseCases[Use Case Sistem]
        UC42[Generate Password Random]
        UC43[Hash Password]
        UC44[Kirim Email]
        UC45[Validasi Satu Device]
        UC46[Hitung Timer Server]
        UC47[Kill Session]
        UC48[Update Live Suara]
        UC49[Tulis Audit Log]
    end

    Admin --> UC1
    Admin --> UC2
    Admin --> UC3
    Admin --> UC4
    Admin --> UC5
    Admin --> UC6
    Admin --> UC7
    Admin --> UC8
    Admin --> UC9
    Admin --> UC10
    Admin --> UC11
    Admin --> UC12
    Admin --> UC13
    Admin --> UC14
    Admin --> UC15
    Admin --> UC16
    Admin --> UC17
    Admin --> UC18
    Admin --> UC19
    Admin --> UC20

    Officer --> UC21
    Officer --> UC22
    Officer --> UC23
    Officer --> UC24
    Officer --> UC25
    Officer --> UC26
    Officer --> UC27

    Voter --> UC28
    Voter --> UC29
    Voter --> UC30
    Voter --> UC31
    Voter --> UC32
    Voter --> UC33
    Voter --> UC34
    Voter --> UC35
    Voter --> UC36

    Public --> UC37
    Public --> UC38
    Public --> UC39
    Public --> UC40
    Public --> UC41

    UC7 --> UC42
    UC42 --> UC43
    UC8 --> UC44
    UC28 --> UC45
    UC22 --> UC46
    UC35 --> UC49
    UC14 --> UC49
    UC15 --> UC49
    UC40 --> UC48
    UC46 --> UC47
    System --> UC42
    System --> UC43
    System --> UC44
    System --> UC45
    System --> UC46
    System --> UC47
    System --> UC48
    System --> UC49
```

---

## 18. Sequence Diagram - Import Voter dan Kirim Password

```mermaid
sequenceDiagram
    actor Admin
    participant FE as Admin Dashboard
    participant API as Backend API
    participant ImportSvc as Import Service
    participant AuthSvc as Auth/Password Service
    participant EmailSvc as Email Service
    participant DB as Database
    participant Log as Audit Log

    Admin->>FE: Upload file Excel voter
    FE->>API: POST /voters/import
    API->>ImportSvc: Parse dan validasi Excel
    ImportSvc->>DB: Cek periode aktif
    ImportSvc->>DB: Validasi jurusan, prodi, kelas
    ImportSvc->>DB: Cek duplikat NIM/email

    alt Data valid
        loop Setiap voter
            ImportSvc->>AuthSvc: Generate password random kuat
            AuthSvc-->>ImportSvc: Password plain sementara
            AuthSvc->>AuthSvc: Hash password
            ImportSvc->>DB: Simpan user dan voter_profile
            ImportSvc->>EmailSvc: Kirim password ke email voter
            EmailSvc-->>ImportSvc: Status pengiriman
            ImportSvc->>DB: Simpan password_email_logs
        end
        ImportSvc->>Log: Catat import voter
        API-->>FE: Import berhasil + ringkasan
        FE-->>Admin: Tampilkan hasil import
    else Data tidak valid
        ImportSvc-->>API: Daftar error per baris
        API-->>FE: Import gagal/sebagian gagal
        FE-->>Admin: Tampilkan daftar error
    end
```

---

## 19. Sequence Diagram - Admin Buka Kelas, Petugas Start, Voter Voting

```mermaid
sequenceDiagram
    actor Admin
    actor Officer as Petugas
    actor Voter
    participant AdminFE as Admin Dashboard
    participant OfficerFE as Petugas Dashboard
    participant VoterFE as Voter App
    participant API as Backend API
    participant SessionSvc as Session Service
    participant VotingSvc as Voting Service
    participant DB as Database
    participant Log as Audit Log

    Admin->>AdminFE: Pilih beberapa kelas
    AdminFE->>API: POST /sessions/classes/open-bulk
    API->>SessionSvc: Set kelas menjadi Ready
    SessionSvc->>DB: Update status kelas/sesi
    SessionSvc->>Log: Catat admin membuka kelas
    API-->>AdminFE: Kelas berhasil dibuka

    Officer->>OfficerFE: Buka dashboard petugas
    OfficerFE->>API: GET /officer/ready-classes
    API->>DB: Ambil kelas Ready
    DB-->>API: Daftar kelas Ready
    API-->>OfficerFE: Tampilkan kelas Ready

    Officer->>OfficerFE: Klik Ambil & Start pada satu kelas
    OfficerFE->>API: POST /officer/sessions/start
    API->>SessionSvc: Validasi petugas belum pegang kelas Live
    SessionSvc->>DB: Lock kelas untuk petugas
    SessionSvc->>DB: Set session Live, started_at, ended_at
    SessionSvc->>Log: Catat petugas start voting
    API-->>OfficerFE: Session Live + timer

    Voter->>VoterFE: Login dan buka halaman voting
    VoterFE->>API: GET /voter/voting-status
    API->>VotingSvc: Validasi kelas Live dan timer server
    VotingSvc->>DB: Ambil session aktif kelas voter
    DB-->>VotingSvc: Session Live
    VotingSvc-->>API: Voting eligible
    API-->>VoterFE: Tampilkan kandidat BEM dan BPM

    Voter->>VoterFE: Pilih BEM dan BPM, lalu submit final
    VoterFE->>API: POST /votes/final-submit
    API->>VotingSvc: Validasi draft lengkap dan belum voting
    VotingSvc->>DB: Simpan vote BEM
    VotingSvc->>DB: Simpan vote BPM
    VotingSvc->>DB: Update voter_ballot_status = Sudah Voting
    VotingSvc->>Log: Catat submit final tanpa membuka pilihan di UI
    API-->>VoterFE: Voting berhasil
    VoterFE-->>Voter: Tampilkan bukti/terima kasih
```

---

## 20. Sequence Diagram - Draft dan Submit Final Voting

```mermaid
sequenceDiagram
    actor Voter
    participant FE as Voter App
    participant API as Backend API
    participant VotingSvc as Voting Service
    participant DB as Database
    participant Log as Audit Log

    Voter->>FE: Pilih kandidat BEM
    FE->>API: POST /vote-drafts/bem
    API->>VotingSvc: Validasi session Live dan voter eligible
    VotingSvc->>DB: Simpan bem_candidate_id sebagai draft
    VotingSvc->>Log: Catat draft BEM
    API-->>FE: Draft BEM tersimpan
    FE-->>Voter: Tampilkan verifikasi pilihan BEM

    Voter->>FE: Konfirmasi BEM
    FE->>API: POST /vote-drafts/bem/confirm
    API->>VotingSvc: Konfirmasi BEM
    VotingSvc->>DB: Update bem_confirmed_at
    API-->>FE: BEM terkonfirmasi

    Voter->>FE: Pilih kandidat BPM
    FE->>API: POST /vote-drafts/bpm
    API->>VotingSvc: Validasi session Live dan voter eligible
    VotingSvc->>DB: Simpan bpm_candidate_id sebagai draft
    VotingSvc->>Log: Catat draft BPM
    API-->>FE: Draft BPM tersimpan
    FE-->>Voter: Tampilkan verifikasi pilihan BPM

    Voter->>FE: Konfirmasi BPM
    FE->>API: POST /vote-drafts/bpm/confirm
    API->>VotingSvc: Konfirmasi BPM
    VotingSvc->>DB: Update bpm_confirmed_at
    API-->>FE: BPM terkonfirmasi

    FE-->>Voter: Tampilkan review final BEM dan BPM
    Voter->>FE: Klik Kirim Suara Final
    FE->>API: POST /votes/final-submit
    API->>VotingSvc: Validasi draft BEM dan BPM lengkap
    VotingSvc->>VotingSvc: Generate anonymous ballot code
    VotingSvc->>DB: Insert vote BEM
    VotingSvc->>DB: Insert vote BPM
    VotingSvc->>DB: Update voter status Sudah Voting
    VotingSvc->>Log: Catat final submit
    API-->>FE: Submit final berhasil
    FE-->>Voter: Tampilkan bukti voting
```

---

## 21. Sequence Diagram - Request Extend Voting

```mermaid
sequenceDiagram
    actor Officer as Petugas
    actor Admin
    participant OfficerFE as Petugas Dashboard
    participant AdminFE as Admin Dashboard
    participant API as Backend API
    participant SessionSvc as Session Service
    participant DB as Database
    participant Log as Audit Log

    Officer->>OfficerFE: Klik Ajukan Extend
    OfficerFE->>OfficerFE: Isi alasan dan usulan menit
    OfficerFE->>API: POST /sessions/{id}/extend-request
    API->>SessionSvc: Validasi session masih Live
    SessionSvc->>DB: Simpan request status Pending
    SessionSvc->>DB: Update session status Pending Extend
    SessionSvc->>Log: Catat request extend
    API-->>OfficerFE: Request extend terkirim

    Admin->>AdminFE: Buka notifikasi request extend
    AdminFE->>API: GET /admin/session-requests
    API->>DB: Ambil request pending
    DB-->>API: Data request
    API-->>AdminFE: Tampilkan request

    Admin->>AdminFE: Setujui request dan tentukan tambahan waktu
    AdminFE->>API: POST /admin/session-requests/{id}/approve
    API->>SessionSvc: Approve extend
    SessionSvc->>DB: Tambah ended_at session
    SessionSvc->>DB: Update request approved
    SessionSvc->>DB: Update session status Live
    SessionSvc->>Log: Catat approval extend
    API-->>AdminFE: Extend disetujui

    OfficerFE->>API: Poll status session
    API->>DB: Ambil ended_at terbaru
    API-->>OfficerFE: Timer diperbarui
```

---

## 22. Sequence Diagram - Request Stop Voting

```mermaid
sequenceDiagram
    actor Officer as Petugas
    actor Admin
    participant OfficerFE as Petugas Dashboard
    participant AdminFE as Admin Dashboard
    participant API as Backend API
    participant SessionSvc as Session Service
    participant DB as Database
    participant Log as Audit Log

    Officer->>OfficerFE: Klik Ajukan Stop Voting
    OfficerFE->>OfficerFE: Isi alasan stop
    OfficerFE->>API: POST /sessions/{id}/stop-request
    API->>SessionSvc: Validasi session Live
    SessionSvc->>DB: Simpan request stop Pending
    SessionSvc->>DB: Update session status Pending Stop
    SessionSvc->>Log: Catat request stop
    API-->>OfficerFE: Request stop terkirim

    Admin->>AdminFE: Buka request stop
    AdminFE->>API: GET /admin/session-requests?type=stop
    API->>DB: Ambil request stop pending
    API-->>AdminFE: Tampilkan request stop

    Admin->>AdminFE: Setujui stop
    AdminFE->>API: POST /admin/session-requests/{id}/approve
    API->>SessionSvc: Approve stop
    SessionSvc->>DB: Update session status Finished
    SessionSvc->>DB: Set ended_at = now
    SessionSvc->>DB: Update request approved
    SessionSvc->>Log: Catat approval stop
    API-->>AdminFE: Stop disetujui

    OfficerFE->>API: Poll status session
    API-->>OfficerFE: Session Finished
```

---

## 23. Sequence Diagram - Live Suara Publik

```mermaid
sequenceDiagram
    actor Public as Publik
    participant FE as Live Suara Page
    participant API as Backend API
    participant LiveSvc as Live Result Service
    participant DB as Database

    Public->>FE: Buka halaman Live Suara
    FE->>API: GET /public/live-results?department=all
    API->>LiveSvc: Ambil hasil agregat
    LiveSvc->>DB: Hitung total voter periode aktif
    LiveSvc->>DB: Hitung suara BEM per paslon
    LiveSvc->>DB: Hitung suara BPM per paslon
    LiveSvc->>DB: Hitung partisipasi
    LiveSvc-->>API: Data agregat tanpa identitas voter
    API-->>FE: Hasil Live Suara
    FE-->>Public: Tampilkan foto paslon, suara, persentase, grafik

    loop Polling berkala
        FE->>API: GET /public/live-results?department=selected
        API->>LiveSvc: Refresh agregat
        LiveSvc->>DB: Query hasil terbaru
        API-->>FE: Data terbaru
        FE-->>Public: Update chart dan angka
    end
```

---

## 24. Activity Diagram - Voting Voter

```mermaid
flowchart TD
    A([Mulai]) --> B[Voter login dengan NIM dan password]
    B --> C{Akun valid?}
    C -- Tidak --> D[Tampilkan error login]
    D --> Z([Selesai])
    C -- Ya --> E{Sudah submit final?}
    E -- Ya --> F[Tolak akses voting]
    F --> Z
    E -- Tidak --> G{Session device valid?}
    G -- Tidak --> H[Tolak login device lain]
    H --> Z
    G -- Ya --> I{Kelas Live?}
    I -- Tidak --> J[Tampilkan pesan voting belum dimulai]
    J --> Z
    I -- Ya --> K[Tampilkan halaman voting]
    K --> L[Pilih kandidat BEM]
    L --> M[Verifikasi pilihan BEM]
    M --> N{Konfirmasi BEM?}
    N -- Tidak --> L
    N -- Ya --> O[Simpan draft BEM]
    O --> P[Pilih kandidat BPM]
    P --> Q[Verifikasi pilihan BPM]
    Q --> R{Konfirmasi BPM?}
    R -- Tidak --> P
    R -- Ya --> S[Simpan draft BPM]
    S --> T[Tampilkan review final]
    T --> U{Kirim suara final?}
    U -- Tidak --> T
    U -- Ya --> V{Timer masih valid?}
    V -- Tidak --> W[Status Belum Voting]
    W --> Z
    V -- Ya --> X[Simpan suara BEM dan BPM]
    X --> Y[Status Sudah Voting dan tampilkan bukti]
    Y --> Z([Selesai])
```

---

## 25. State Diagram - Status Sesi Kelas

```mermaid
stateDiagram-v2
    [*] --> Locked
    Locked --> Ready: Admin buka kelas
    Ready --> Live: Petugas ambil dan start
    Ready --> Locked: Admin kunci kembali
    Live --> PendingExtend: Petugas ajukan extend
    PendingExtend --> Live: Admin setujui/tolak dan session lanjut
    Live --> PendingStop: Petugas ajukan stop
    PendingStop --> Live: Admin tolak stop
    PendingStop --> Finished: Admin setujui stop
    Live --> Finished: Timer habis
    Finished --> Closed: Grace period selesai
    Finished --> Closed: Petugas start kelas baru
    Closed --> [*]
```

---

## 26. State Diagram - Status Voter

```mermaid
stateDiagram-v2
    [*] --> BelumLogin
    BelumLogin --> Online: Login berhasil
    Online --> PernahLogin: Tidak aktif/heartbeat berhenti
    PernahLogin --> Online: Login/session aktif kembali

    state VotingFlow {
        [*] --> BelumVoting
        BelumVoting --> DraftBem: Pilih dan konfirmasi BEM
        DraftBem --> DraftBemBpm: Pilih dan konfirmasi BPM
        DraftBemBpm --> SudahVoting: Submit final
        BelumVoting --> ExpiredBelumVoting: Timer habis
        DraftBem --> ExpiredBelumVoting: Timer habis tanpa final submit
        DraftBemBpm --> ExpiredBelumVoting: Timer habis tanpa final submit
        SudahVoting --> LockedAfterVote: Tidak boleh login voting ulang
    }

    Online --> VotingFlow
    LockedAfterVote --> [*]
```

---

## 27. Component Diagram

```mermaid
flowchart TB
    subgraph Client[Client Layer]
        PublicWeb[Landing Page dan Live Suara]
        AdminWeb[Admin Dashboard]
        OfficerWeb[Petugas Dashboard]
        VoterWeb[Voter App]
    end

    subgraph Backend[Backend Layer]
        AuthAPI[Auth API]
        AdminAPI[Admin API]
        OfficerAPI[Officer API]
        VoterAPI[Voter API]
        PublicAPI[Public API]
        SessionService[Session Service]
        VotingService[Voting Service]
        LiveResultService[Live Result Service]
        CmsService[CMS Service]
        ImportService[Import Service]
        EmailService[Email Service]
        ExportService[Export Service]
        BackupService[Backup Service]
        AuditLogService[Audit Log Service]
    end

    subgraph Data[Data Layer]
        DB[(Main Database)]
        FileStorage[(File Storage)]
        BackupStorage[(Backup Storage)]
    end

    subgraph External[External Services]
        SMTP[SMTP/Email Provider]
    end

    PublicWeb --> PublicAPI
    AdminWeb --> AuthAPI
    AdminWeb --> AdminAPI
    OfficerWeb --> AuthAPI
    OfficerWeb --> OfficerAPI
    VoterWeb --> AuthAPI
    VoterWeb --> VoterAPI

    AdminAPI --> CmsService
    AdminAPI --> ImportService
    AdminAPI --> SessionService
    AdminAPI --> ExportService
    AdminAPI --> BackupService
    OfficerAPI --> SessionService
    OfficerAPI --> AuditLogService
    VoterAPI --> VotingService
    PublicAPI --> LiveResultService

    AuthAPI --> DB
    CmsService --> DB
    ImportService --> DB
    ImportService --> EmailService
    SessionService --> DB
    VotingService --> DB
    LiveResultService --> DB
    ExportService --> DB
    BackupService --> DB
    AuditLogService --> DB

    EmailService --> SMTP
    CmsService --> FileStorage
    ImportService --> FileStorage
    ExportService --> FileStorage
    BackupService --> BackupStorage
```

---

## 28. Data Flow Diagram Level 0

```mermaid
flowchart LR
    Admin[Admin]
    Petugas[Petugas]
    Voter[Voter]
    Publik[Publik]
    System[Sistem PEMIRA]
    DB[(Database)]
    Email[Email Service]
    Storage[(File/Backup Storage)]

    Admin -->|Kelola data, CMS, kelas, approval, export| System
    Petugas -->|Start kelas, monitoring, request stop/extend| System
    Voter -->|Login, draft, submit final| System
    Publik -->|Lihat landing page dan Live Suara| System

    System -->|Simpan/ambil data| DB
    System -->|Kirim password| Email
    System -->|Simpan foto, export, backup| Storage

    System -->|Dashboard dan notifikasi| Admin
    System -->|Status kelas dan monitoring| Petugas
    System -->|Halaman voting dan bukti| Voter
    System -->|Konten publik dan hasil agregat| Publik
```

---

## 29. Data Flow Diagram Level 1 - Voting

```mermaid
flowchart TD
    Voter[Voter]
    Login[Validasi Login dan Device]
    SessionCheck[Cek Sesi Kelas dan Timer]
    Candidate[Ambil Kandidat BEM dan BPM]
    Draft[Simpan Draft Pilihan]
    FinalReview[Review Final]
    Submit[Submit Final]
    VoteStore[Simpan Suara Agregat]
    StatusUpdate[Update Status Sudah Voting]
    LiveResult[Update Live Suara]
    DB[(Database)]

    Voter --> Login
    Login --> DB
    Login --> SessionCheck
    SessionCheck --> DB
    SessionCheck --> Candidate
    Candidate --> DB
    Candidate --> Draft
    Draft --> DB
    Draft --> FinalReview
    FinalReview --> Submit
    Submit --> DB
    Submit --> VoteStore
    VoteStore --> DB
    VoteStore --> StatusUpdate
    StatusUpdate --> DB
    StatusUpdate --> LiveResult
    LiveResult --> DB
```

---

## 30. Data Dictionary Inti

### 30.1 users

| Field          | Type     | Keterangan          |
| -------------- | -------- | ------------------- |
| id             | bigint   | Primary key         |
| role           | enum     | admin/officer/voter |
| name           | string   | Nama user           |
| email          | string   | Email user          |
| nim            | string   | NIM khusus voter    |
| password_hash  | string   | Hash password       |
| account_status | enum     | active/inactive     |
| last_login_at  | datetime | Login terakhir      |
| last_active_at | datetime | Aktivitas terakhir  |

### 30.2 voter_profiles

| Field               | Type     | Keterangan                      |
| ------------------- | -------- | ------------------------------- |
| id                  | bigint   | Primary key                     |
| user_id             | bigint   | Relasi users                    |
| period_id           | bigint   | Relasi periode                  |
| department_id       | bigint   | Relasi jurusan                  |
| study_program_id    | bigint   | Relasi prodi                    |
| classroom_id        | bigint   | Relasi kelas                    |
| login_status        | enum     | belum_login/pernah_login/online |
| voting_status       | enum     | belum_voting/draft/sudah_voting |
| active_device_token | string   | Token device aktif              |
| voted_at            | datetime | Waktu submit final              |

### 30.3 voting_sessions

| Field              | Type     | Keterangan                                                    |
| ------------------ | -------- | ------------------------------------------------------------- |
| id                 | bigint   | Primary key                                                   |
| period_id          | bigint   | Periode                                                       |
| classroom_id       | bigint   | Kelas                                                         |
| started_by_user_id | bigint   | Petugas yang start                                            |
| duration_minutes   | int      | Durasi sesi                                                   |
| ready_at           | datetime | Waktu kelas dibuka admin                                      |
| started_at         | datetime | Waktu start petugas                                           |
| ended_at           | datetime | Waktu selesai sesuai timer                                    |
| closed_at          | datetime | Waktu sesi ditutup penuh                                      |
| status             | enum     | locked/ready/live/pending_extend/pending_stop/finished/closed |

### 30.4 vote_drafts

| Field            | Type     | Keterangan                            |
| ---------------- | -------- | ------------------------------------- |
| id               | bigint   | Primary key                           |
| voter_profile_id | bigint   | Voter                                 |
| session_id       | bigint   | Sesi kelas                            |
| bem_candidate_id | bigint   | Draft pilihan BEM                     |
| bpm_candidate_id | bigint   | Draft pilihan BPM                     |
| draft_status     | enum     | incomplete/complete/submitted/expired |
| bem_confirmed_at | datetime | Waktu konfirmasi BEM                  |
| bpm_confirmed_at | datetime | Waktu konfirmasi BPM                  |

### 30.5 votes

| Field                 | Type     | Keterangan                   |
| --------------------- | -------- | ---------------------------- |
| id                    | bigint   | Primary key                  |
| period_id             | bigint   | Periode                      |
| session_id            | bigint   | Sesi kelas                   |
| organization_id       | bigint   | BEM/BPM                      |
| candidate_id          | bigint   | Kandidat yang mendapat suara |
| anonymous_ballot_code | string   | Kode anonim surat suara      |
| submitted_at          | datetime | Waktu submit                 |

### 30.6 session_requests

| Field                | Type     | Keterangan                  |
| -------------------- | -------- | --------------------------- |
| id                   | bigint   | Primary key                 |
| session_id           | bigint   | Sesi kelas                  |
| requested_by_user_id | bigint   | Petugas                     |
| reviewed_by_user_id  | bigint   | Admin                       |
| request_type         | enum     | extend/stop                 |
| requested_minutes    | int      | Menit tambahan untuk extend |
| reason               | text     | Alasan request              |
| status               | enum     | pending/approved/rejected   |
| requested_at         | datetime | Waktu request               |
| reviewed_at          | datetime | Waktu review admin          |

### 30.7 audit_logs

| Field         | Type     | Keterangan        |
| ------------- | -------- | ----------------- |
| id            | bigint   | Primary key       |
| actor_user_id | bigint   | User pelaku aksi  |
| actor_role    | string   | Role pelaku       |
| action        | string   | Nama aksi         |
| target_type   | string   | Jenis data target |
| target_id     | string   | ID target         |
| description   | text     | Detail aksi       |
| ip_address    | string   | IP address        |
| user_agent    | string   | User agent        |
| created_at    | datetime | Waktu aksi        |

---

## 31. API Endpoint Draft

### 31.1 Auth

| Method | Endpoint           | Role  | Fungsi               |
| ------ | ------------------ | ----- | -------------------- |
| POST   | /auth/login        | all   | Login user           |
| POST   | /auth/logout       | all   | Logout sesuai aturan |
| POST   | /auth/heartbeat    | all   | Update status online |
| POST   | /auth/force-logout | admin | Force logout user    |

### 31.2 Admin - Master Data

| Method | Endpoint                     | Fungsi           |
| ------ | ---------------------------- | ---------------- |
| GET    | /admin/periods               | List periode     |
| POST   | /admin/periods               | Buat periode     |
| PUT    | /admin/periods/{id}          | Update periode   |
| POST   | /admin/periods/{id}/activate | Aktifkan periode |
| GET    | /admin/departments           | List jurusan     |
| POST   | /admin/departments           | Tambah jurusan   |
| PUT    | /admin/departments/{id}      | Update jurusan   |
| GET    | /admin/study-programs        | List prodi       |
| POST   | /admin/study-programs        | Tambah prodi     |
| PUT    | /admin/study-programs/{id}   | Update prodi     |
| GET    | /admin/classrooms            | List kelas       |
| POST   | /admin/classrooms            | Tambah kelas     |
| PUT    | /admin/classrooms/{id}       | Update kelas     |

### 31.3 Admin - Voter dan Petugas

| Method | Endpoint                            | Fungsi                           |
| ------ | ----------------------------------- | -------------------------------- |
| GET    | /admin/voters                       | List voter                       |
| POST   | /admin/voters                       | Tambah voter manual              |
| PUT    | /admin/voters/{id}                  | Update voter                     |
| POST   | /admin/voters/import                | Import Excel voter               |
| POST   | /admin/voters/{id}/send-password    | Kirim password                   |
| POST   | /admin/voters/{id}/resend-password  | Generate dan kirim password baru |
| GET    | /admin/officers                     | List petugas                     |
| POST   | /admin/officers                     | Tambah petugas                   |
| PUT    | /admin/officers/{id}                | Update petugas                   |
| POST   | /admin/officers/{id}/reset-password | Reset password petugas           |

### 31.4 Admin - Kandidat dan CMS

| Method | Endpoint                  | Fungsi             |
| ------ | ------------------------- | ------------------ |
| GET    | /admin/organizations      | List organisasi    |
| POST   | /admin/organizations      | Tambah organisasi  |
| PUT    | /admin/organizations/{id} | Update organisasi  |
| GET    | /admin/candidates         | List kandidat      |
| POST   | /admin/candidates         | Tambah kandidat    |
| PUT    | /admin/candidates/{id}    | Update kandidat    |
| DELETE | /admin/candidates/{id}    | Hapus kandidat     |
| GET    | /admin/cms-sections       | List CMS section   |
| PUT    | /admin/cms-sections/{id}  | Update CMS section |

### 31.5 Admin - Sesi Voting

| Method | Endpoint                             | Fungsi                   |
| ------ | ------------------------------------ | ------------------------ |
| GET    | /admin/sessions                      | List seluruh sesi        |
| POST   | /admin/sessions/open-classes-bulk    | Buka kelas bulk          |
| POST   | /admin/sessions/lock-classes-bulk    | Kunci kelas bulk         |
| PUT    | /admin/time-management/default       | Atur durasi default      |
| PUT    | /admin/time-management/classes       | Atur durasi kelas/bulk   |
| GET    | /admin/session-requests              | List request extend/stop |
| POST   | /admin/session-requests/{id}/approve | Approve request          |
| POST   | /admin/session-requests/{id}/reject  | Reject request           |

### 31.6 Petugas

| Method | Endpoint                              | Fungsi                    |
| ------ | ------------------------------------- | ------------------------- |
| GET    | /officer/ready-classes                | Lihat kelas Ready         |
| POST   | /officer/sessions/start               | Ambil dan start kelas     |
| GET    | /officer/sessions/current             | Lihat kelas aktif petugas |
| GET    | /officer/sessions/{id}/monitoring     | Monitoring kelas          |
| POST   | /officer/sessions/{id}/extend-request | Ajukan extend             |
| POST   | /officer/sessions/{id}/stop-request   | Ajukan stop               |

### 31.7 Voter

| Method | Endpoint                       | Fungsi               |
| ------ | ------------------------------ | -------------------- |
| GET    | /voter/profile                 | Profil voter         |
| GET    | /voter/voting-status           | Status voting        |
| GET    | /voter/candidates              | Kandidat BEM dan BPM |
| POST   | /voter/vote-drafts/bem         | Simpan draft BEM     |
| POST   | /voter/vote-drafts/bem/confirm | Konfirmasi BEM       |
| POST   | /voter/vote-drafts/bpm         | Simpan draft BPM     |
| POST   | /voter/vote-drafts/bpm/confirm | Konfirmasi BPM       |
| GET    | /voter/vote-drafts/current     | Resume draft         |
| POST   | /voter/votes/final-submit      | Submit final         |
| GET    | /voter/voting-proof            | Bukti/status voting  |

### 31.8 Publik

| Method | Endpoint                                | Fungsi                    |
| ------ | --------------------------------------- | ------------------------- |
| GET    | /public/landing                         | Konten landing page       |
| GET    | /public/candidates                      | Kandidat publik           |
| GET    | /public/live-results                    | Live Suara                |
| GET    | /public/live-results?department_id={id} | Live Suara filter jurusan |

---

## 32. Validasi Sistem

### 32.1 Validasi Import Voter

1. NIM wajib.
2. NIM unique dalam periode aktif.
3. Nama wajib.
4. Email wajib.
5. Email valid.
6. Email unique dalam periode aktif.
7. Jurusan wajib dan valid.
8. Prodi wajib dan sesuai jurusan.
9. Kelas wajib dan sesuai prodi.
10. Format kelas menggunakan spasi.
11. Periode aktif wajib tersedia.

### 32.2 Validasi Voting

1. Voter harus login.
2. Voter harus berada pada periode aktif.
3. Voter harus memiliki kelas.
4. Kelas voter harus Live.
5. Timer server harus masih valid.
6. Voter belum submit final.
7. Voter harus memilih BEM.
8. Voter harus memilih BPM.
9. Draft BEM dan BPM harus terkonfirmasi.
10. Submit final hanya boleh sekali.

### 32.3 Validasi Sesi Kelas

1. Kelas harus Ready sebelum start.
2. Petugas harus login.
3. Petugas tidak sedang memegang kelas Live lain.
4. Kelas belum diambil petugas lain.
5. Timer diambil dari server.
6. Stop membutuhkan alasan.
7. Extend membutuhkan alasan.
8. Stop dan extend membutuhkan approval admin.

---

## 33. Acceptance Criteria

### 33.1 Role

1. Admin dapat mengakses seluruh menu admin.
2. Petugas hanya dapat mengakses menu operasional petugas.
3. Voter hanya dapat mengakses dashboard dan voting sesuai status.
4. Petugas tidak dapat melihat hasil suara kandidat.
5. Voter tidak dapat mengakses admin/petugas.

### 33.2 Periode

1. Sistem hanya memiliki satu periode aktif.
2. Landing page mengikuti periode aktif.
3. Dashboard mengikuti periode aktif.
4. Kandidat mengikuti periode aktif.
5. Voter mengikuti periode aktif.
6. Live Suara mengikuti periode aktif.

### 33.3 Sesi Kelas

1. Semua kelas awalnya Locked.
2. Admin dapat membuka kelas secara bulk.
3. Kelas Ready tampil di dashboard petugas.
4. Petugas dapat mengambil satu kelas.
5. Kelas yang sudah diambil tidak bisa diambil petugas lain.
6. Petugas tidak bisa mengambil dua kelas Live.
7. Timer berjalan saat petugas start.
8. Timer berbasis server.

### 33.4 Voting

1. Voter wajib memilih BEM dan BPM.
2. Draft pilihan tersimpan.
3. Draft tidak dihitung sebagai suara.
4. Suara sah hanya setelah submit final.
5. Submit final mencatat 2 suara: 1 BEM dan 1 BPM.
6. Voter tidak bisa mengubah suara setelah submit final.
7. Voter tidak bisa login ulang ke halaman voting setelah submit final.
8. Jika waktu habis sebelum submit final, voter dianggap belum voting.

### 33.5 Live Suara

1. Live Suara dapat diakses dari navbar.
2. Live Suara dapat diakses dari CTA hero.
3. Live Suara tampil saat voting berjalan.
4. Live Suara menampilkan BEM dan BPM dalam satu halaman.
5. Live Suara menampilkan foto paslon.
6. Live Suara menampilkan jumlah suara.
7. Live Suara menampilkan grafik/chart.
8. Live Suara menampilkan persentase.
9. Live Suara dapat difilter per jurusan.
10. Live Suara tidak menampilkan identitas voter.

### 33.6 Desain

1. Navbar existing dipertahankan 100% style-nya.
2. Footer existing dipertahankan.
3. AOS/animasi dipertahankan.
4. Warna utama blue/navy/cyan gradient.
5. Landing page menggunakan curved divider.
6. Kandidat tampil setelah About Pemira.
7. Himbauan tampil di bawah.
8. Narahubung tampil di footer.
9. Video Tutorial Login tampil di landing page.

### 33.7 Keamanan

1. Password disimpan hash.
2. Password voter random kuat dan tidak berpola.
3. Password voter tidak terkait NIM/nama.
4. Password voter tidak dapat didecrypt.
5. Voter tidak dapat mengganti password.
6. Kirim ulang password menghasilkan password baru.
7. Satu voter hanya boleh login satu device.
8. Backend menolak voting jika timer habis.
9. Backend menolak voting jika kelas belum Live.
10. Semua action penting masuk logs.

---

## 34. Catatan Implementasi

Rekomendasi implementasi:

1. Gunakan role-based access control.
2. Gunakan middleware authorization di backend.
3. Gunakan password hashing yang kuat.
4. Gunakan server time untuk timer voting.
5. Gunakan heartbeat untuk status online.
6. Gunakan device token/session binding untuk satu device login.
7. Gunakan queue untuk pengiriman email password jika jumlah voter banyak.
8. Gunakan polling berkala untuk Live Suara jika WebSocket belum diperlukan.
9. Gunakan audit logs untuk semua perubahan dan action penting.
10. Gunakan storage aman untuk foto kandidat.
11. Gunakan export generator untuk Excel/PDF.
12. Gunakan backup database manual dari dashboard admin.

---

## 35. Ringkasan Keputusan Final

Sistem PEMIRA Politeknik Negeri Cilacap merupakan aplikasi voting mahasiswa berbasis web untuk pemilihan BEM dan BPM. Setiap voter wajib memilih satu paslon BEM dan satu paslon BPM, kemudian mengirimkan keduanya dalam satu submit final agar suara dinyatakan sah.

Sistem memiliki tiga role utama, yaitu Admin, Petugas, dan Voter. Admin mengelola seluruh data dan proses pemira, Petugas mengoperasikan pelaksanaan voting di lapangan, sedangkan Voter melakukan pemungutan suara sesuai hak pilihnya.

Pelaksanaan voting dilakukan berdasarkan sesi kelas. Admin membuka kelas yang siap melakukan voting, kemudian Petugas mengambil dan menjalankan sesi kelas tersebut. Setiap sesi menggunakan timer berbasis server untuk memastikan waktu voting berjalan secara konsisten dan terkontrol.

Voter melakukan login menggunakan akun yang telah disediakan dan hanya dapat melakukan voting satu kali. Sistem menjaga kerahasiaan pilihan voter sehingga Admin maupun Petugas tidak dapat mengetahui kandidat yang dipilih oleh individu tertentu.

Hasil pemungutan suara ditampilkan dalam bentuk agregat melalui fitur Live Suara yang menyajikan informasi jumlah suara, persentase, dan tingkat partisipasi tanpa menampilkan identitas voter. Sistem juga dilengkapi fitur monitoring, pengelolaan data, ekspor data, pencadangan basis data, serta audit log untuk mendukung kebutuhan operasional dan pengawasan pelaksanaan PEMIRA.
