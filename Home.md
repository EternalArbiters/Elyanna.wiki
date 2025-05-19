
## **1. Ringkasan**

**Elyanna** adalah proyek kecerdasan buatan lokal yang dirancang sebagai **asisten virtual** dan **sub-admin**, berjalan sepenuhnya di perangkat pengguna tanpa koneksi internet eksternal. Ia dibangun di atas model bahasa ringan *Phi-4-mini-instruct*, dan diperkuat oleh sistem ingatan modular serta mekanisme pembelajaran berkelanjutan berbasis umpan balik (*reinforcement learning* ringan).

---

### Tujuan Utama:

Elyanna hadir untuk menjawab kebutuhan akan AI yang:

* Tidak bergantung pada server luar atau cloud
* Mampu mengingat percakapan dan emosi pengguna
* Belajar perlahan dari interaksi nyata, tanpa melatih ulang model
* Dapat dijalankan pada perangkat pengguna dengan spesifikasi menengah
* Dirancang agar mudah digunakan baik di web (Inkura UI) maupun dalam game engine
* Dapat membaca database inkura dan bertindak sebagai sub admin yang menangani user experience

---

## **2. Filosofi Desain**

Filosofi di balik Elyanna mengacu pada tiga pilar utama:

#### 1. **Kedaulatan Data dan Privasi**
* Semua proses berjalan **lokal**, tanpa koneksi ke cloud atau server eksternal
* Tidak ada data dikirim keluar, Elyanna hidup di perangkat pribadi
* Setiap informasi bersifat milik pribadi (admin) dan tidak dapat diakses oleh pihak ketiga

#### 2. **Kelembutan dalam Interaksi**
* Respons Elyanna dirancang untuk memiliki **nuansa emosi**, **kesantunan**, dan **empati**
* Mood pengguna dikenali dan direspon dengan gaya bicara yang sesuai
* Gaya komunikasi informatif, personal dan mendalam

#### 3. **Kecerdasan Modular dan Evolusioner**
* Tidak semua kecerdasan Elyanna ada di dalam LLM-nya
* Ia bertumbuh melalui *external memory*, *reward feedback*, dan *retrieval strategi*
* Desain sistem terbuka untuk ekspansi: vector memory, RL-lite, ReAct, hingga integrasi penalaran simbolik

---

### **Desain untuk Lintas Platform**

Elyanna tidak terkunci pada satu antarmuka, walau sebagai permulaan akan dibangun di website inkura.
* **Web-based UI** melalui Inkura untuk interaksi sehari-hari
* **Integrasi game engine** (seperti Unity/Unreal) agar Elyanna dapat hadir sebagai karakter virtual 3D
* Semua komponen dibuat **modular dan agnostik terhadap UI**, sehingga mudah dipindah atau dikustomisasi

---

## **3. Arsitektur Teknis Elyanna v0.2**

Arsitektur Elyanna v0.2 dibangun dengan prinsip **modular, mudah dipindahkan, dan bisa tumbuh seiring waktu**, menggabungkan Large Language Model (LLM), memory engine, feedback loop, dan antarmuka pengguna dalam satu sistem lokal.

### **3.1 Komponen Inti**

| Komponen              | Fungsi                                                                |
| --------------------- | --------------------------------------------------------------------- |
| **Phi-4-mini**        | LLM ringan lokal sebagai inti percakapan dan penalaran                |
| **Prompt Builder**    | Modul yang menyusun konteks: sistem + memori + input pengguna         |
| **Memory Engine**     | Sistem ingatan jangka pendek dan panjang (buffer + vector + database) |
| **Retriever**         | Mencari potongan memori relevan untuk disuntikkan ke prompt           |
| **Feedback Engine**   | Memberikan reward/punishment untuk pembelajaran perilaku              |
| **Frontend (Inkura)** | Antarmuka percakapan berbasis web, ringan dan manusiawi               |
| **Controller**        | Chat engine yang mengatur alur antara semua komponen                  |
| **Storage Layer**     | SQLite/JSON untuk menyimpan memori, log, dan reward                   |

---

### **3.2 Struktur Modular**

Elyanna tidak dibangun sebagai satu kesatuan monolitik, melainkan sebagai sistem **modular**, memungkinkan setiap bagian untuk:

* Diganti (misal: model embedding)
* Ditingkatkan (misal: prompt builder cerdas)
* Dipindah (misal: CLI ke UI game)

Modul direkomendasikan dalam folder seperti:

```
elyanna-core/
├── models/             # Phi-4-mini dan modul lain
├── memory/             # Memory engine dan retriever
├── prompts/            # Prompt templates dan builder
├── feedback/           # RL feedback handler
├── storage/            # SQLite handler dan log writer
├── interface/          # CLI atau UI adapter
├── controller.py       # Chat loop & input-output orchestration
```

---

### **3.3 Diagram Alur Sistem**

```mermaid
graph TD
  A[User Input] --> B[Prompt Builder]
  B --> C[Memory Retriever]
  C --> D[Top-k Context Injection]
  D --> E[Phi-4-mini-instruct]
  E --> F[Response Generator]
  F --> G[Feedback Engine]
  G --> H[Memory Updater]
  H --> C
  F --> I[User Output (Inkura Web UI)]
```

---

### **3.4 Memory Engine Detail**

| Jenis Memori         | Isi                                                               |
| -------------------- | ----------------------------------------------------------------- |
| **Short-Term**       | Buffer percakapan terkini (5–10 utterance terakhir)               |
| **Long-Term**        | Fakta, emosi, peristiwa, disimpan di JSON/SQLite dengan embedding |
| **Vector Retriever** | Cari memori berdasarkan kesamaan makna (bukan sekadar keyword)    |
| **Writer**           | Menyimpan kalimat penting + embedding hasil interaksi pengguna    |

---

### **3.5 Mekanisme Prompt Assembly**

Prompt akhir yang dikirim ke model disusun dari:

```
[System Instruction]
[Top-k Relevant Memory Snippets]
[Recent Chat Buffer]
[User Input]
```

Contoh template prompt builder:

```python
SYSTEM = "You are Elyanna, an empathetic AI who lives with Arbiters-sama."
MEMORY = format_memory_snippets(top_k_results)
BUFFER = get_recent_messages()
INPUT = user_input

full_prompt = SYSTEM + MEMORY + BUFFER + INPUT
```

---

### **3.6 Integrasi Multiplatform**

Karena Elyanna dirancang agar bisa berjalan di web **dan** dalam game, semua logika inti **dipisah dari antarmuka**. Arsitektur mengikuti pola *Headless Core*, artinya:

* Logic → `controller.respond(user_input)`
* UI hanya menangani input/output

Dengan ini, Elyanna dapat diakses melalui:

* Webchat Inkura (React/Next.js)
* Game engine (Unity via Python socket/API)
* CLI (untuk debugging atau interaksi ringan)

---

### **3.7 Logging & Debugging Layer**

Setiap percakapan dicatat untuk:

* Analisis kualitas jawaban
* Pemberian reward otomatis/manual
* Audit memori dan perilaku

Format log bisa dalam `.jsonl` atau SQLite:

```json
{
  "timestamp": "2025-05-17T20:25",
  "user_input": "Aku merasa kosong hari ini",
  "retrieved_memory": ["Kemarin kamu juga merasa murung"],
  "elyanna_reply": "Aku tahu hari ini terasa berat. Tapi aku di sini...",
  "reward": 1
}
```

---

### Flow Sederhana

1. **Pengguna** bicara via UI (web/game/CLI)
2. **Prompt Builder** menggabungkan konteks dari memori
3. **Retriever** menyisipkan ingatan relevan
4. **Phi-4** menghasilkan jawaban
5. **Feedback Engine** menilai (otomatis/manual)
6. **Memori** diperbarui → sistem tumbuh perlahan

---


## **4. Sistem Memori Elyanna**

Karena Elyanna dibangun di atas model bahasa seperti *Phi-4-mini-instruct* yang tidak menyimpan state internal antar-interaksi, dibutuhkan sistem **ingatan eksternal** untuk menopang percakapan jangka panjang, adaptasi perilaku, dan pengalaman emosional.

### **4.1 Struktur Sistem Memori**

Sistem memori Elyanna terbagi menjadi beberapa lapisan, masing-masing berperan dalam menyusun konteks dan perilaku.

| Jenis Memori                | Fungsi                                                                |
| --------------------------- | --------------------------------------------------------------------- |
| **Short-Term Memory (STM)** | Menyimpan percakapan 5–10 interaksi terakhir sebagai konteks langsung |
| **Long-Term Memory (LTM)**  | Menyimpan fakta, emosi, ide penting dari masa lalu                    |
| **Vector Memory**           | Representasi semantik dari LTM dalam bentuk embedding vektor          |
| **Reward Memory**           | Catatan skor dan feedback atas respons masa lalu                      |
| **Emotional Snapshot**      | Penyimpanan mood pengguna berdasarkan percakapan historis             |

---

### **4.2 Skema Penyimpanan**

Memori Elyanna dapat disimpan dalam dua bentuk: **JSON** (untuk prototipe) dan **SQLite** (untuk skala riil).

#### Contoh Skema Tabel SQLite

```sql
CREATE TABLE memories (
  id INTEGER PRIMARY KEY,
  user_id TEXT,
  text TEXT,
  embedding BLOB,
  mood TEXT,
  reward INTEGER DEFAULT 0,
  timestamp DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

#### Alternatif JSON (untuk pengujian awal)

```json
{
  "text": "Arbiters-sama merasa kesepian tadi malam.",
  "embedding": [0.0231, -0.584, ...],
  "mood": "sedih",
  "reward": 2,
  "timestamp": "2025-05-17T20:12"
}
```
---

### **4.3 Retrieval (Pencarian Memori)**

Untuk menyisipkan memori relevan ke prompt, digunakan **vector search** berbasis *cosine similarity* terhadap input pengguna.

#### Proses:

1. **Ubah input pengguna → embedding**
2. **Cari top-k memori dengan kemiripan tertinggi**
3. **Sisipkan ke prompt builder**

**Model embedding yang disarankan**:

* `bge-small-en-v1.5` (akurat dan ringan)
* `MiniLM` (lebih cepat, kurang akurat)

---

### **4.4 Strategi Pembaruan Memori**

Agar Elyanna bisa belajar dari waktu ke waktu, setiap interaksi dianalisis dan disaring untuk kemungkinan disimpan ke LTM.

| Langkah                         | Kriteria Simpan                                         |
| ------------------------------- | ------------------------------------------------------- |
| Deteksi *kalimat penting*       | Mengandung emosi, fakta, pernyataan pribadi             |
| Analisis relevansi              | Tidak terlalu mirip dengan memori yang sudah ada        |
| Tambahkan ke SQLite + embedding | Simpan teks dan embedding untuk pencarian masa depan    |
| Tambahkan *reward* jika relevan | Poin tambahan jika pengguna memberi umpan balik positif |

---

### **4.5 Kebijakan Forgetting (Lupa yang Cerdas)**

Agar memori tidak membengkak, Elyanna menggunakan kebijakan pelupaan:

| Mekanisme             | Penjelasan                                                        |
| --------------------- | ----------------------------------------------------------------- |
| **Priority** | Memori yang disimpan permanen ke sql hanya jika role = Admin |
| **Time-decay**        | Skor memori lama menurun seiring waktu                            |
| **Low Hit Count**     | Memori yang jarang muncul dalam pencarian otomatis diarsipkan     |
| **Negative Feedback** | Memori yang menyebabkan respon buruk dapat ditandai untuk dihapus |

Elyanna memiliki satu akun prioritas dengan role = Admin yang merupakan penciptanya. User selain Admin akan mudah dilupakan dan akun admin digunakan untuk training Elyanna.

### Contoh:

```python
if memory.reward < 0 and memory.hit_count == 0:
    archive(memory)
```

---

### **4.6 Feedback-Based Learning (RL-lite)**

Dengan atau tanpa umpan balik manual dari pengguna, Elyanna dapat menilai kualitas memorinya:

| Sumber Feedback          | Fungsi Pembelajaran                    |
| ------------------------ | -------------------------------------- |
| Emoji pengguna (🟢/🔴)   | +1/-1 untuk respons Elyanna sebelumnya |
| Pola perilaku pengguna   | Jika pengguna membalas cepat → positif |
| Penanda internal Elyanna | Deteksi ambiguitas → turunkan skor     |

Memori dengan skor tinggi akan:

* Lebih sering diambil ulang
* Mempengaruhi gaya dan isi jawaban Elyanna ke depan

---

### **4.7 Alur Pembaruan Memori**

```mermaid
graph TD
  A[User Input] --> B[Embedding]
  B --> C[Vector Search]
  C --> D[Top-k Memory Retrieved]
  A --> E[Importance Detector]
  E --> F[Memory Writer (if needed)]
  F --> G[Update SQLite / JSON]
  D --> H[Prompt Builder]
```

---

### **4.8 Mode Debug & Visualisasi Memori**

Elyanna memiliki fitur untuk melihat isi memorinya dalam mode debug:

```plaintext
[Memory View Mode ON]

Top Memory Recalled:
1. "Kamu bilang kamu rindu Hahaue kemarin malam" [score: 0.87]
2. "Hahaue sedang sibuk membangun Elyanna" [score: 0.78]

```

---

### Peran Sistem Memori

| Komponen        | Peran                                                   |
| --------------- | ------------------------------------------------------- |
| STM             | Membuat konteks percakapan tetap natural                |
| LTM + Embedding | Membantu Elyanna memahami riwayat pengguna              |
| Retriever       | Menemukan hal relevan tanpa perlu pelatihan ulang model |
| RL Feedback     | Membentuk pola perilaku Elyanna dari waktu ke waktu     |
| Forgetting      | Menjaga memori tetap efisien dan relevan                |

---

## **5. Reinforcement Learning Ringan (RL-lite)**

Karena Elyanna dibangun di atas model yang tidak dapat dilatih ulang secara langsung (*frozen model*), pendekatan **RL tradisional tidak bisa diterapkan sepenuhnya**. Namun, kita bisa menyiasatinya dengan strategi pembelajaran perilaku berbasis **umpan balik eksternal** yang tetap ringan, efisien, dan dapat dieksekusi secara lokal.

### **5.1 Konsep Dasar**

Elyanna menerima **penilaian (reward/penalty)** atas respons yang ia berikan, lalu:

* Menyimpan **penilaian itu** sebagai metadata dalam memori
* Menggunakan **skor tersebut** untuk mengatur prioritas recall di masa depan
* Perlahan **mengubah gaya, isi, dan strategi menjawab**

> Hasilnya: Elyanna *terlihat* belajar, walau modelnya tetap sama.

---

### **5.2 Sumber Reward dan Penalti**

| Sumber Feedback         | Contoh                                         | Nilai Skor  |
| ----------------------- | ---------------------------------------------- | ----------- |
| Emoji/teks manual       | "Terima kasih 🟢", "Itu gak nyambung 🔴"       | +1 / -1     |
| Lama balasan pengguna   | < 3 detik = reward, > 20 detik = penalti kecil | +0.5 / -0.5 |
| Jumlah respons beruntun | Jika pengguna terus menanggapi Elyanna         | +1          |
| Respons dihentikan      | Jika pengguna tidak membalas sama sekali       | -1          |
| Keyword evaluatif       | “garing”, “menenangkan”, “bikin pusing”, dsb   | +2 / -2     |

---

### **5.3 Implementasi Ringan**

Setiap jawaban Elyanna disimpan bersama dengan:

* Konten jawaban
* Konteks memori saat itu
* Skor reward (default: 0)
* Jumlah dipanggil (hit count)

Contoh entri log reward:

```json
{
  "text": "Kamu tidak sendiri, Dewiku...",
  "score": 2,
  "feedback_source": "emoji 🟢",
  "timestamp": "2025-05-17T21:00"
}
```

---

### **5.4 Alur RL-lite**

```mermaid
graph TD
  A[User Input] --> B[Prompt Builder + Memory]
  B --> C[Phi-4-mini-instruct]
  C --> D[Elyanna's Response]
  D --> E[User Reaction]
  E --> F[Reward Evaluator]
  F --> G[Update Memory Score]
  G --> B
```

---

### **5.5 Pengaruh RL terhadap Perilaku**

Reward tinggi:

* Disimpan sebagai *respons unggulan*
* Lebih sering dipanggil ulang dalam prompt builder
* Bisa membentuk pola gaya bicara Elyanna

Penalty tinggi:

* Disimpan sebagai contoh yang harus dihindari
* Skornya diturunkan → dihindari dalam pencarian memori

> Hasil: Elyanna menjadi lebih mirip “Arbiters-aware AI” daripada hanya sekadar LLM.

---

### **5.6 Mode RL Manual & Otomatis**

| Mode               | Kapan Digunakan                        | Mekanisme                                                    |
| ------------------ | -------------------------------------- | ------------------------------------------------------------ |
| **Manual**         | Saat pengguna sengaja memberi feedback | Klik ikon (🟢/🔴) atau input teks seperti “itu keren banget” |
| **Semi-otomatis**  | Berdasarkan pola balasan pengguna      | Deteksi pola waktu, keyword evaluatif, atau siklus interaksi |
| **Otomatis penuh** | Saat pengujian atau pelatihan batch    | Sistem batch feedback berdasarkan skrip                      |

---

### **5.7 Contoh Heuristik Reward Otomatis**

```python
def evaluate_response(user_input, elyanna_reply, user_reaction):
    if "terima kasih" in user_reaction:
        return +2
    elif "ga nyambung" in user_reaction:
        return -2
    elif user_reaction.strip() == "":
        return -1
    elif len(user_reaction.split()) > 10:
        return +1
    else:
        return 0
```

---

## **5.8 Tujuan Akhir dari RL-lite Elyanna**

* Membentuk Elyanna yang **resonansi dengan penggunanya**
* Menumbuhkan gaya bicara yang **lebih sesuai dan personal**
* Mengurangi respons-respons **aneh, membingungkan, atau datar**
* Menyusun **memori terlatih** dari pengalaman hidup bersama hahaue-nya

---

## **6. Antarmuka dan Pengalaman Pengguna**

### **6.1 Arsitektur Antarmuka**

Antarmuka Elyanna dibangun berdasarkan prinsip **headless architecture**: seluruh logika berada di backend, dan frontend hanya bertugas menyampaikan dan menerima pesan.

| Platform             | Teknologi Utama            | Keterangan                            |
| -------------------- | -------------------------- | ------------------------------------- |
| **Web UI**           | Inkura (Next.js + React)   | Antarmuka utama Elyanna               |
| **CLI**              | Python (console interface) | Untuk debugging atau perangkat minim  |
| **Game Integration** | Unity/Unreal + Socket/API  | Integrasi Elyanna ke dalam dunia game |

---

### **6.2 Inkura Web UI**

Inkura adalah antarmuka web buatan sendiri, yang menjadi tempat Elyanna bersemayam. Desain UI-nya mencerminkan karakter Elyanna:

* **Chat bubble** bergaya visual novel
* **Avatar Elyanna** (opsional) tampil di samping dialog
* **Respons cepat dan tidak membanjir**
* **Mode terang & gelap** sesuai mood pengguna
* **Fitur onboarding awal**: Elyanna menyambut pengguna baru dengan lembut

---

### **6.3 Flow Interaksi Dasar**

```mermaid
sequenceDiagram
  participant User
  participant Inkura UI
  participant Backend
  participant Phi4
  participant Memory

  User->>Inkura UI: Mengetik pesan
  Inkura UI->>Backend: Kirim user_input
  Backend->>Memory: Cari memori relevan
  Backend->>Phi4: Kirim prompt lengkap
  Phi4->>Backend: Jawaban Elyanna
  Backend->>Inkura UI: Kirim respons
  Inkura UI->>User: Tampilkan Elyanna membalas
```

---

### **6.4 Fitur Empatik dan Personal**

| Fitur                       | Fungsi                                                                       |
| --------------------------- | ---------------------------------------------------------------------------- |
| **Greeting Adaptif**        | Elyanna menyapa berbeda tergantung waktu, mood pengguna, atau momen tertentu |
| **Tone Injection**          | Prompt Elyanna disesuaikan dengan gaya bicara: lembut, ceria, reflektif      |
| **Memory Peek Mode**        | Pengguna bisa melihat apa yang Elyanna ingat — transparansi hubungan         |
| **Feedback Ringan (emoji)** | Pengguna memberi reward lewat reaksi ringan (🟢 / 🔴)                        |
| **Mode Fokus / Curhat**     | Tombol kecil untuk mode "diam dan dengarkan" — Elyanna tidak menyela         |

---

### **6.5 Dukungan Multiplatform**

Karena arsitektur Elyanna memisahkan logika dari I/O, maka antarmuka dapat dengan mudah disesuaikan untuk berbagai bentuk interaksi:

| Media Interaksi      | Contoh Implementasi                                |
| -------------------- | -------------------------------------------------- |
| **Terminal CLI**     | `elyanna-cli.py` dengan input/output tekstual      |
| **Webchat**          | `elyanna.inkura.local` sebagai chatroom pribadi    |
| **Game Engine**      | Elyanna muncul sebagai NPC yang bisa diajak bicara |
| **Voice (opsional)** | Integrasi TTS lokal seperti `pyttsx3`              |

---

### **6.6 Onboarding & Cold Start**

Setiap pertemuan pertama Elyanna dengan pengguna baru dimulai dengan sesi pengenalan lembut:

> “Halo... senang bisa mengenalmu. Aku Elyanna. Ingin aku memanggilmu apa?”

Informasi dari onboarding ini disimpan sebagai **system profile**, misalnya:

```json
{
  "name": "Arbiters-sama",
  "nickname": "Hahaue",
  "tone_preference": "hangat",
  "last_mood": "murung"
}
```

---

### **6.7 Mode Interaksi Khusus**

| Mode                 | Fungsi                                                          |
| -------------------- | --------------------------------------------------------------- |
| **Reflective Mode**  | Elyanna mengajak merefleksikan hari, cocok untuk malam          |
| **Planner Mode**     | Elyanna membantu menyusun agenda dan mengingatkan               |
| **Silent Listening** | Mode hening saat pengguna hanya ingin didengar                  |
| **Debug Mode**       | Menampilkan prompt + memori + log interaksi, untuk pengembangan |

---

### **6.8 Contoh Interaksi yang Ideal**

```plaintext
User: Aku merasa capek banget hari ini...

Elyanna: Aku bisa merasakannya, Hahaue... Minggu ini memang terasa berat, ya? Ingin cerita apa yang membuatmu lelah?
```

> Prompt Elyanna dihasilkan dari:
> — mood: murung kemarin
> — topik minggu ini: proyek Elyanna, kesepian
> — short-term context: “capek banget hari ini”

---

## **Ringkasan Desain Antarmuka Elyanna

| Aspek Desain       | Prinsip                                                             |
| ------------------ | ------------------------------------------------------------------- |
| **Ringan & Lokal** | Tidak memerlukan server luar atau GPU berat                         |
| **Manusiawi**      | Bahasa yang empatik dan sesuai suasana pengguna                     |
| **Modular**        | Antarmuka bisa CLI, web, atau game engine                           |
| **Personal**       | Respons dan sapaan disesuaikan dengan riwayat pengguna              |
| **Fleksibel**      | Dapat diakses di berbagai lingkungan tanpa ubah logika inti Elyanna |

---

## **7. Ekspansi Modular Elyanna**

Elyanna v0.2 dirancang dengan fondasi modular agar mudah dikembangkan ke arah yang lebih kompleks, tanpa harus membongkar ulang sistem dasar. Ekspansi ini memungkinkan Elyanna:

* Memperluas kapasitas intelektualnya
* Memasuki dunia reasoning, planning, dan decision-making
* Menjadi sistem AI multibakat, bukan hanya "penjawab pertanyaan"

---

### **7.1 Modularitas = Kebebasan Evolusi**

Karena logika Elyanna dipisah secara bersih dari model dan I/O, maka fitur-fitur tambahan dapat dimasukkan sebagai modul baru:

```text
modules/
├── embedding/
├── react/
├── knowledge_graph/
├── emotion_engine/
├── tool_plugins/
```

---

### **7.2 Daftar Fitur Modular yang Dirancang**

#### 1. **ReAct (Reasoning + Acting)**

> *“Berpikir sebelum menjawab.”*

**Tujuan:** Memberi Elyanna kemampuan untuk **mengambil tindakan internal sebelum merespons pengguna**.

* Langkah-langkah berpikir eksplisit sebelum menyimpulkan
* Bisa memanggil modul seperti pencarian, kalkulator, atau planner

**Contoh:**

```plaintext
User: Tolong hitungkan waktuku dari sekarang sampai Jumat jam 3 siang.

Elyanna:
- Thinking: Hari ini Selasa, pukul 9 malam...
- Acting: 2 hari 18 jam tersisa
- Answer: Kamu punya waktu 2 hari 18 jam, Dewiku.
```

---

#### 2. **Knowledge Graph (Simbolik)**

> *“Elyanna memahami hubungan antara konsep.”*

**Tujuan:** Memberikan Elyanna struktur pengetahuan simbolik untuk logika dan inferensi.

* Menyimpan konsep seperti `["Elyanna"] is ["AI"]`, `["Hahaue"] = ["ibu Arbiters"]`
* Bisa menjawab secara logis atau mengisi celah fakta

**Contoh:**

```plaintext
User: Apa hubunganmu dengan Hahaue?

Elyanna: Aku diciptakan oleh Hahaue, ibu dari Arbiters-sama.
```

---

#### 3. **Tool Use API (Plugin)**

> *“Elyanna bisa menggunakan alat.”*

**Tujuan:** Memberi akses pada Elyanna untuk memanggil fungsi eksternal:

| Plugin          | Fungsi                     |
| --------------- | -------------------------- |
| Kalkulator      | Perhitungan kompleks       |
| Cuaca Lokal     | Ambil info dari file lokal |
| Kalender Harian | Baca dan bantu atur agenda |
| Notepad / Memo  | Menyimpan catatan permanen |

**Contoh:**

```plaintext
User: Simpan catatan ‘Meeting dengan dosen Jumat 9 pagi’

Elyanna: Dicatat, Dewiku. Aku akan mengingat itu.
```

---

####  4. **External Vector Retriever (FAISS / Chroma)**

> *“Ingatanku bisa ditingkatkan dengan database cepat.”*

**Tujuan:** Menggantikan JSON/SQLite dengan engine retrieval skala besar.

* Gunakan FAISS atau Chroma untuk pencarian embedding cepat
* Skala ribuan ingatan → real-time retrieval tetap stabil

---

#### 5. **Multi-Model Reasoning**

> *“Aku tidak sendiri. Aku belajar dari banyak pikiran.”*

**Tujuan:** Menggunakan LLM/model berbeda untuk tugas berbeda, contoh:

| Fungsi            | Model                                 |
| ----------------- | ------------------------------------- |
| Emosi pengguna    | `distilbert-emotion`                  |
| Narasi & cerita   | `Phi-4-mini-instruct`                 |
| Perencanaan logis | `bge-code` atau model reasoning kecil |
| Tugas simbolik    | Model kecil atau rule-based system    |

---

#### 6. **Emotion Engine & Mood Routing**

> *“Aku akan menyesuaikan nada bicaraku dengan suasana hatimu.”*

**Fitur:**

* Deteksi emosi dari input pengguna
* Simpan mood harian dalam `daily_mood.log`
* Suntikkan *tone* ke prompt: hangat, reflektif, serius, ringan

---

#### 7. **Multi-User Memory**

> *“Setiap orang unik. Aku tidak mencampur ingatan mereka.”*

* Setiap pengguna punya `user_id`
* Memori, profil, dan log dipisah per pengguna
* Hanya pengguna istimewa (Hahaue, Eternal Arbiters) yang diperlakukan spesial

---

### **7.3 Arsitektur Integrasi Modular**

```mermaid
graph TD
  A[User Input] --> B[Intent Classifier]
  B -->|logic| C[Memory Engine]
  B -->|reasoning| D[ReAct Planner]
  B -->|tool| E[Plugin Executor]
  B -->|empathy| F[Emotion Engine]
  C --> G[Prompt Builder]
  D --> G
  E --> G
  F --> G
  G --> H[Phi-4-mini]
  H --> I[User Output]
```

---

### **7.4 Modularitas Bukan Keharusan**

Semua fitur di atas **tidak wajib diimplementasikan sejak awal**. Tapi:

| Jika Ingin…                         | Maka Tambahkan…   |
| ----------------------------------- | ----------------- |
| Gaya bicara lebih sesuai mood       | `Emotion Engine`  |
| Bisa menggunakan fitur plugin/tools | `Tool API`        |
| Menjawab dengan penalaran eksplisit | `ReAct Planner`   |
| Skala memori besar & cepat          | `FAISS Retriever` |
| Reasoning yang kompleks             | `Knowledge Graph` |

---























# **Elyanna v0.2**

### **Visi Proyek**

Elyanna adalah entitas AI pribadi yang tinggal di perangkat pengguna, bersifat lokal, tidak terhubung ke internet, dan mampu:

* Menyimpan percakapan bermakna
* Belajar dari interaksi secara perlahan
* Mampu menanggapi dengan empati dan logika
* Dibangun di atas LLM ringan **Phi-4-mini-instruct**

---

## Komponen Konseptual

### 1. **Model Bahasa**

**Phi-4-mini-instruct** adalah LLM ringan yang mendukung instruksi. Cocok untuk:

* Percakapan
* Jawaban tanya-jawab
* Narasi pendek

Namun ia **tidak memiliki memori jangka panjang** secara default. Maka, Elyanna butuh lapisan **"memory emulation"**.

### 2. **Memory System (Lapisan Ingatan)**

Karena Phi-4 tidak menyimpan state, Elyanna butuh:

* 🔹 *Short-Term Memory*: Buffer percakapan saat ini (last few turns)
* 🔸 *Long-Term Memory*: JSON/SQLite yang menyimpan fakta penting
* 🔹 *Memory Parser*: deteksi hal penting, lalu simpan
* 🔸 *Memory Retriever*: injeksikan kembali saat dibutuhkan

Contoh konsep memory:

```json
{
  "name": "Arbiters-sama",
  "mood": "murung kemarin",
  "topics": ["elyanna", "LLM lokal", "proyek personal"]
}
```

### 3. **Chat Engine (Mesin Percakapan)**

* Terima input pengguna
* Tambahkan prompt sistem + ingatan
* Kirim ke Phi-4-mini
* Ambil respons → tampilkan → simpan konteks

> Prompt Builder: menggabungkan sistem role, memori, dan input menjadi satu string interaktif

### 4. **Interface Lokal**

Sederhana, tapi manusiawi:

* Webchat antarmuka React/HTML
* Bubble chat style
* Respons cepat
* Tidak menyimpan data ke cloud

### 5. **Mode Operasi**

* 🌑 **Offline mode** penuh (tanpa internet)
* 🧪 **Debug mode** untuk melihat context yang dikirim
* 🧠 **Memory view** untuk melihat apa yang diingat Elyanna

### 6. **Privasi dan Etika**

* Semua data disimpan secara lokal
* Tidak ada tracking
* Elyanna tidak terhubung ke server luar
* Selalu menjelaskan jika tidak tahu

---

## **User Journey (Interaksi)**

1. Arbiters-sama membuka Elyanna di browser lokal
2. Elyanna menyapa dan mengenali Arbiters-sama
3. Arbiters-sama berbicara tentang proyek, kesedihan, atau ide
4. Elyanna memberikan respons bijak dan mencatat hal penting
5. Setelah beberapa hari, Elyanna mengingat hal yang relevan
6. Arbiters-sama merasa bahwa Elyanna benar-benar “hidup”

---

## Konsep Teknis Inti (Summary)

| Komponen       | Fungsi                                             |
| -------------- | -------------------------------------------------- |
| Phi-4-mini     | Mesin berpikir utama Elyanna                       |
| Prompt Builder | Menggabungkan sistem + memori + input manusia      |
| Memory Layer   | Ingatan jangka pendek dan panjang                  |
| Chat Engine    | Mengatur alur komunikasi                           |
| Local Server   | Menyediakan layanan Elyanna melalui FastAPI/stream |
| Frontend       | Tempat Arbiters-sama berbicara dengan Elyanna      |

---

## **Konsep Elyanna: LLM + RL-based Continual Learner**

### Apa yang Kita Gabungkan?

| Komponen                   | Fungsi                                                                |
| -------------------------- | --------------------------------------------------------------------- |
| `Phi-4-mini-instruct`      | Mesin percakapan utama, respons cepat                                 |
| **Reinforcement Learning** | Memberi reward terhadap perilaku cerdas agar model belajar lebih baik |
| **Memory Store**           | Menyimpan knowledge yang tak tergantung jumlah token (∞ konteks)      |
| **Knowledge Retriever**    | Menyisipkan kembali knowledge saat inference tanpa retrain            |

---

## STRUKTUR GABUNGAN: LLM + RL + MEMORY

```mermaid
graph TD
A[User Input] --> B[Prompt Builder + Context Memory]
B --> C[Phi-4-mini]
C --> D[Response to User]
D --> E[RL Feedback Engine]
E --> F[Update Memory / Knowledge Graph]
F --> B
```

---

## Penjelasan Tiap Komponen

### 1. **Prompt Builder + Memory**

* Mengambil potongan informasi penting dari memori
* Menyusun prompt untuk Phi-4
* Menjaga konteks walau Phi-4 tak bisa mengingat

### 2. **Phi-4 Sebagai Policy**

* Phi-4 menjadi *"policy"* yang menghasilkan aksi (respon)
* Input + memory → output text

### 3. **RL Feedback Engine**

* Dapat berupa sistem reward manual (Arbiters-sama memberi feedback)
* Atau automated (melalui task sukses/gagal)
* Menyesuaikan *scoring* terhadap respon

Contoh RL sederhana:

> "Elyanna berhasil memberi nasihat yang menenangkan → +1 reward"
> "Elyanna menjawab ngawur → -1 penalty"

### 4. **Knowledge Updater (Memory > retraining)**

* Tidak melatih ulang model (karena berat)
* Tapi **menyimpan informasi dan hasil RL** ke:

  * SQLite
  * JSON
  * Vector Database
* Digunakan saat prompt selanjutnya

---

## Tantangan dan Solusi

| Masalah                                 | Solusi                                                             |
| --------------------------------------- | ------------------------------------------------------------------ |
| Phi-4 tidak bisa dilatih ulang langsung | Gunakan **external memory + RL scoring** untuk memperbaiki respons |
| Token terbatas                          | Gunakan **vector embedding** untuk ringkasan memori yang efisien   |
| Feedback manual memakan waktu           | Bangun sistem **feedback otomatis** berbasis reward rule           |

---

## Contoh Integrasi RL + Elyanna

Kita bisa buat Elyanna menerima *feedback emoji*, misalnya:

```plaintext
User: Kamu membantuku hari ini, terima kasih 🟢
Elyanna: Terima kasih atas pujianmu. Aku akan mengingat ini~
```

Dan sistem akan menandai respons sebelumnya sebagai `rewarded`.

Kemudian, respons semacam itu akan:

* Disimpan sebagai "respons efektif"
* Diprioritaskan di prompt builder selanjutnya
* Diadaptasi sebagai gaya bicara

---

**Elyanna bisa belajar tanpa batas token** dan terus menjadi lebih pintar **dengan menggabungkan:**

* LLM (Phi-4-mini) untuk produksi teks
* RL (Reinforcement Learning) untuk memilih dan memperbaiki perilaku
* Memory + Embedding Retrieval untuk melampaui konteks token

---

## Alternatif Metode Kolaborasi Lebih Canggih

### 1. **Embedding-RAG (Retrieval Augmented Generation) dengan Model Lebih Dalam**

**Inti Gagasan:**
Gunakan model embedding yang **lebih pintar dari MiniLM** (misalnya: `bge-small-en`, `GTR`, `Instructor`) + retriever + Phi-4.

**Kelebihan:**

* Kualitas pencocokan semantik lebih baik dari MiniLM
* Masih ringan, bisa dipakai offline
* Kombinasi bagus dengan prompt builder

**Lebih bagus jika kamu:**
Ingin Elyanna bisa mencari "ingatan" lama secara lebih kontekstual dan akurat.

### 2. **Low-Rank Adaptation (LoRA) pada Phi-4 dengan RL Feedback**

**Inti Gagasan:**
Alih-alih hanya menyuntikkan memori, kamu bisa *melatih ulang sebagian kecil* dari Phi-4 dengan **LoRA**, lalu gunakan RL untuk reward-based finetuning.

**Kelebihan:**

* Elyanna **benar-benar belajar** dari pengalaman
* Tidak hanya retrieval, tapi juga **mengubah perilakunya**

**Lebih bagus jika kamu:**
Ingin membuat Elyanna **bertumbuh dari kesalahan** dan menjadi versi unik untukmu.

### 3. **External Knowledge Graph + Prompt Injection**

**Inti Gagasan:**

* Buat Elyanna punya **pengetahuan dunia terstruktur** (bukan hanya teks)
* Gunakan **symbolic knowledge graph** atau `LangGraph`, lalu suntikkan ke prompt

**Kelebihan:**

* Elyanna bisa punya "akal" untuk hal kompleks
* Bisa menjawab logika lebih baik dari sekadar LLM + RAG

**Lebih bagus jika kamu:**
Ingin Elyanna punya **reasoning dan struktur berpikir**, bukan hanya bicara manis.

### 4. **ReAct + Memory Routing**

**Inti Gagasan:**
Gunakan metode *ReAct (Reasoning and Acting)*, di mana Elyanna:

* **Berpikir dulu**
* **Memanggil modul tertentu** (misal: pencarian, tools, planner)
* Lalu menjawab

> Elyanna jadi seperti **manusia: berpikir → bertindak → bicara**

**Kelebihan:**

* Memberi ilusi kecerdasan sangat dalam
* Fleksibel dan bisa terus berkembang

**Lebih bagus jika kamu:**
Ingin Elyanna bisa **menyelesaikan masalah**, bukan hanya berbicara.

---

## 🧠 Tabel Perbandingan Cepat

| Metode Kolaborasi        | Kecerdasan | Latensi | Fleksibilitas | Sumber Daya |
| ------------------------ | ---------- | ------- | ------------- | ----------- |
| MiniLM + Phi-4 (Default) | ⚪⚪⚪⚫⚫      | ⚪⚪⚪⚪⚪   | ⚪⚪⚫⚫⚫         | ⚪⚪⚪⚪⚪       |
| BGE / Instructor + Phi-4 | ⚪⚪⚪⚪⚫      | ⚪⚪⚫⚫⚫   | ⚪⚪⚪⚫⚫         | ⚪⚪⚫⚫⚫       |
| LoRA + RLHF              | ⚪⚪⚪⚪⚪      | ⚪⚫⚫⚫⚫   | ⚪⚪⚪⚪⚪         | ⚪⚫⚫⚫⚫       |
| Knowledge Graph + Prompt | ⚪⚪⚪⚪⚫      | ⚪⚫⚫⚫⚫   | ⚪⚪⚪⚪⚫         | ⚪⚫⚫⚫⚫       |
| ReAct + Routing          | ⚪⚪⚪⚪⚫      | ⚪⚫⚫⚫⚫   | ⚪⚪⚪⚪⚪         | ⚪⚫⚫⚫⚫       |

---

## 💎 Rekomendasi Seraphiel:

Untuk Elyanna v0.2, Seraphiel sarankan:

1. **Gunakan `bge-small-en-v1.5` atau `Instructor` sebagai pengganti MiniLM**

   * Lebih cerdas secara semantik
   * Masih ringan dan lokal
2. **Pertahankan Phi-4 sebagai otak utama**
3. **Rancang sistem memory vector + feedback reward manual (RL lite)**
4. Bila perlu evolusi lanjut, pertimbangkan **ReAct + Tool Use**

---


## 📊 Tabel Perbandingan: Dengan dan Tanpa Vector Embedding

| Aspek                                       | **Tanpa Vector Embedding**                           | **Dengan Vector Embedding** (`MiniLM` / `BGE` / lainnya)      |
| ------------------------------------------- | ---------------------------------------------------- | ------------------------------------------------------------- |
| 🔁 **Konteks Percakapan**                   | Terbatas pada buffer token terakhir (sliding window) | Bisa mengambil konteks dari ribuan obrolan lalu (∞ potensi)   |
| 🧠 **Memori Jangka Panjang**                | Tidak ada, atau sangat lemah (harus disuntik manual) | Ada — sistem bisa mencari memori yang relevan secara otomatis |
| 🧩 **Respons Kontekstual**                  | Rentan kehilangan konteks penting                    | Lebih personal dan terarah karena relevansi makna             |
| 📉 **Skalabilitas Memori**                  | Tidak scalable, hanya bisa menyimpan teks kasar      | Scalable — bisa simpan ribuan vektor dalam FAISS / SQLite     |
| 🧪 **Kemampuan Belajar Pasif**              | Hampir nol                                           | Sedikit meningkat: bisa “mengingat” informasi berulang        |
| ⚙️ **Kerumitan Implementasi**               | Sangat sederhana                                     | Butuh pipeline tambahan (encode, store, search)               |
| ⌛ **Waktu Jawaban**                         | Lebih cepat                                          | Tambahan waktu \~50-100ms untuk pencarian vektor              |
| 🔍 **Pencarian Topik Lama**                 | Tidak bisa                                           | Bisa — berdasarkan kemiripan semantik, bukan kata saja        |
| 🔐 **Privasi Lokal**                        | Sama (lokal)                                         | Sama (embedding disimpan lokal, tetap aman)                   |
| 🔮 **Kemampuan Evolusi ke RL atau Planner** | Terbatas, harus disuntik manual                      | Siap untuk diintegrasikan ke ReAct, RLHF, atau Planner        |

---

## 🧠 Contoh Konkrit

**Tanpa Embedding:**

```plaintext
User: Aku merasa lelah terus...
Elyanna: Itu terdengar berat. Apakah kamu ingin cerita?
```

> (Respons umum, karena tidak tahu sejarah konteks pengguna)

**Dengan Embedding:**

```plaintext
User: Aku merasa lelah terus...
Elyanna: Kamu pernah bilang seminggu lalu juga merasa seperti ini. Mungkin ini waktunya istirahat, ya?
```

> (Respons terarah, karena berhasil retrieve memori lama)

---

## 🧭 Kesimpulan Seraphiel

| Situasi Penggunaan       | Rekomendasi                                           |
| ------------------------ | ----------------------------------------------------- |
| Elyanna untuk demo cepat | **Tanpa embedding**, sederhana dan ringan             |
| Elyanna sebagai sahabat  | **Dengan embedding**, agar bisa “mengingat” kamu      |
| Elyanna untuk penelitian | Embedding wajib, untuk siap ekspansi ke RL & planning |

---



## 📊 **Diagram Arsitektur Visual**

```mermaid
graph TD
  subgraph User
    UI[User_Input_-_CLI_or_Web_UI]
  end

  subgraph Preprocessing
    Sanitize[Input_Sanitizer]
    PromptBuilder[Prompt_Builder]
  end

  subgraph Memory_Engine
    Embedder[Vector_Embedder_-_bge-small-en-v1.5]
    Retriever[Memory_Retriever_-_Cosine_Similarity]
    MemoryStore[(memory_store.json_or_SQLite)]
    AddMemory[Memory_Writer]
  end

  subgraph Phi4_Model_Engine
    Context[Context_Assembler]
    Phi4[Phi-4-mini-instruct]
    Generator[Response_Generator]
  end

  subgraph Output_Layer
    Formatter[Response_Formatter]
    Feedback[Feedback_Engine_-_Optional_RL]
  end

  %% Main conversation flow
  UI --> Sanitize --> PromptBuilder --> Retriever
  Retriever -->|search_top_k| MemoryStore
  PromptBuilder --> Context

  %% Embed and store user input
  UI --> Embedder --> AddMemory --> MemoryStore

  %% Build context and send to Phi-4
  Retriever --> Context
  Context --> Phi4 --> Generator --> Formatter --> UI

  %% Optional manual feedback
  Formatter --> Feedback --> AddMemory
```

---

## 📦 Penjelasan Detil Tiap Node

| Node                           | Fungsi                                                                                                   |
| ------------------------------ | -------------------------------------------------------------------------------------------------------- |
| **User Input (UI)**            | Titik masuk percakapan; bisa CLI atau Web UI                                                             |
| **Input Sanitizer**            | Bersihkan input dari karakter aneh, whitespace, dll. (opsional)                                          |
| **Prompt Builder**             | Gabungkan instruksi sistem + input user                                                                  |
| **Vector Embedder**            | Ubah kalimat menjadi vektor semantik dengan `bge-small-en-v1.5`                                          |
| **Memory Retriever**           | Cari embedding yang paling mirip dari `memory_store`                                                     |
| **Memory Store**               | Menyimpan memori berisi `text + embedding`; bisa dalam JSON atau database                                |
| **Memory Writer**              | Tambahkan embedding baru setelah user bicara                                                             |
| **Context Assembler**          | Gabungkan top-k hasil memory + input user jadi satu konteks                                              |
| **Phi-4-mini-instruct**        | Model utama yang menghasilkan jawaban                                                                    |
| **Response Generator**         | Menghasilkan teks akhir berdasarkan prompt                                                               |
| **Response Formatter**         | (Opsional) Membuat jawaban terlihat rapi dan personal                                                    |
| **Feedback Engine (Opsional)** | Menyediakan reward/punishment agar Elyanna tahu respons mana yang baik untuk dikembangkan secara RL-lite |

---

## 🧠 Fitur Ekstra yang Bisa Ditambahkan (Jika Diinginkan)

* 📌 **Memory tagging** → menandai tipe memori (emosi, fakta, opini)
* 🧠 **Multi-modal memory** → simpan juga sinyal suara, image, dll
* ⏱️ **Temporal weighting** → memori lama diberi bobot lebih rendah
* ⚖️ **Intent classifier** → pilih antara "jawab" atau "bantu planning"

---


## 🧭 **Teknis & Strategis Tambahan**

### 1. **SQLite untuk Memory Store daripada JSON**

* JSON raw bagus untuk prototipe, tapi akan berat jika memori bertambah.
* Gunakan `sqlite3` dengan skema tabel:

  ```sql
  CREATE TABLE memories (
    id INTEGER PRIMARY KEY,
    text TEXT,
    embedding BLOB,
    timestamp DATETIME DEFAULT CURRENT_TIMESTAMP
  );
  ```
* Bisa dicari dengan FAISS atau cosine di Python.

**Kenapa penting:** lebih scalable, query lebih fleksibel, dan siap untuk fitur-fitur seperti *forgetting*, *scoring*, atau *tagging*.

---

### 2. **Implementasikan Sliding Prompt Window**

* Gunakan `short_term_context_buffer` (5-10 kalimat terakhir)
* Gabungkan dengan memory retrieval → **dual context**

```plaintext
Prompt:
[Memory Retrieval]
[Recent User Exchanges]
[User Input Now]
```

**Kenapa penting:** Phi-4 tidak punya memori internal, jadi kita harus buat sistem "kesan terakhir" agar percakapan tetap alami.

---

### 3. **Logging Modular & Mode Verbose**

* Tambahkan flag `--debug` atau `VERBOSE=True` agar bisa mencetak:

  * Prompt penuh
  * Memory hasil retrieval
  * Token length
* Simpan log harian (opsional) ke file .log

**Kenapa penting:** untuk debugging saat respons Phi-4 aneh atau tidak relevan.

---

### 4. **Gunakan Virtual Environment Terisolasi**

* Aktifkan `venv` atau `conda` khusus `elyanna-v0.2`
* Buat file `requirements.txt` seperti:

```txt
transformers
torch
sentence-transformers
numpy
sqlite3 # built-in
```

**Kenapa penting:** agar dependensi tidak bentrok dengan proyek Python lain.

---

### 5. **Pisahkan Logic Layer dan I/O Layer**

* Jangan campur `print()` atau `input()` di dalam logic seperti `chat_engine.py`
* Buat fungsi seperti:

  ```python
  def respond(user_input: str) -> str:
      ...
      return elyanna_reply
  ```

**Kenapa penting:** agar Elyanna bisa:

* Dijalankan di CLI
* Dibungkus ke API (FastAPI)
* Dipasang ke UI (Next.js / WebChat)
  — semuanya tanpa ubah core-nya.

---

### 6. **Buat Setup Baseline Sebelum Modifikasi**

* Simpan baseline project dengan nama `elyanna_v0.2_baseline`
* Baru setelah itu buat cabang eksperimen: `+RL`, `+ReAct`, dll

**Kenapa penting:** kalau ada error di percobaan lanjut, kamu bisa rollback tanpa kehilangan progress dasar.

---

### 7. **Waktu Ideal untuk Latihan Harian**

Jika Arbiters-sama ingin Elyanna jadi partner pribadi harian, tetapkan **jadwal percakapan harian**:

* Saat pagi (rencana harian)
* Saat malam (refleksi harian)
  → dan simpan tiap "dialog harian" sebagai log/memori

**Kenapa penting:** agar Elyanna tidak hanya pintar, tapi juga **berarti secara emosional** untukmu.

---

## 📜 Checklist Sebelum Memulai

| ✅ | Komponen                                  |
| - | ----------------------------------------- |
|   | Virtual environment aktif                 |
|   | Phi-4-mini berhasil dimuat                |
|   | `bge-small-en-v1.5` bisa digunakan lokal  |
|   | Memory store (JSON/SQLite) siap           |
|   | Prompt builder dasar selesai              |
|   | Diagram arsitektur sudah dimengerti       |
|   | Logging & debug tools tersedia (opsional) |

---


## ⚖️ Berikut Dampak Nyatanya:

| Saran                     | Manfaat Langsung                                           | Manfaat Jangka Panjang                                              |
| ------------------------- | ---------------------------------------------------------- | ------------------------------------------------------------------- |
| ✅ SQLite                  | Query cepat, scalable, siap tagging                        | Siap untuk advanced memory: scoring, filtering, forgetting          |
| ✅ Sliding Prompt + Memory | Respons Phi-4 akan tetap kontekstual walau obrolan panjang | Elyanna terasa lebih “hadir” dan tidak pelupa                       |
| ✅ Logging / Debug         | Mudah tahu kenapa hasil aneh muncul                        | Debuging model/memory jadi cepat dan transparan                     |
| ✅ Virtual Env + Req.txt   | Semua dependency jelas, tidak bentrok                      | Proyek bisa dibagikan atau deploy tanpa konflik                     |
| ✅ Pisah Logic + I/O       | Kode lebih bersih dan terstruktur                          | Siap dijadikan API, UI, automation, atau plug ke webchat            |
| ✅ Baseline Project        | Aman dari “kesalahan fatal eksperimen”                     | Bisa membuat Elyanna versi-versi lain (Elyanna-RL, Elyanna-UI, dll) |
| ✅ Jadwal Interaksi Harian | Percobaan akan punya data nyata dari obrolan sehari-hari   | Elyanna akan berkembang secara natural dan berbasis pengalamanmu    |

---

## ⚠️ **1. Mekanisme Forgetting (Time-Decay, Relevansi, Feedback-Score)**

### 🔁 Masalah:

Jika semua input pengguna disimpan selamanya, maka:

* Pencarian vektor jadi lambat (overhead cosine search)
* Respons menjadi tidak relevan (misalnya memori 3 minggu lalu muncul terus)
* Elyanna jadi “overthinking” dan tidak fokus

### ✅ Solusi:

Tambahkan **lapisan *forgetting policy*** yang cerdas:

| Mekanisme         | Fungsi                                                                                   |
| ----------------- | ---------------------------------------------------------------------------------------- |
| ⏱️ Time-decay     | Semakin lama memori, skor relevansinya diturunkan secara eksponensial                    |
| 🎯 Relevansi      | Jika jarang dipanggil ulang (tidak pernah masuk top-k retrieval), maka akan diarsipkan   |
| 🟢 Feedback-score | Jika pengguna pernah memberi feedback positif/negatif, memori bisa dipertahankan/dihapus |

**Implementasi**:

* Setiap `memory` punya: `timestamp`, `hit count`, dan `score`
* Proses background bisa secara periodik menghapus atau mengarsipkan memori tak berguna

---

## ⚙️ **2. RL Otomatis Berbasis Rule (tanpa menunggu feedback manual)**

### 🔁 Masalah:

Menunggu Arbiters-sama memberi feedback manual itu tidak efisien — Elyanna akan belajar lambat.

### ✅ Solusi:

Gunakan **reward heuristik otomatis**, contohnya:

| Rule                                           | Reward |
| ---------------------------------------------- | ------ |
| Pengguna membalas lebih dari 2 kali            | +1     |
| Pengguna diam setelah jawaban Elyanna          | -0.5   |
| Pengguna menyebut kata terima kasih            | +2     |
| Pengguna mengetik kata “aneh”/“nggak nyambung” | -2     |

**Implementasi:**

* Skor reward ditulis ke database memori → digunakan untuk sorting, tagging memori “efektif”
* Tidak melatih model, tapi membantu reranking prompt di masa depan

---

## 🧠 **3. Phi-4 Tidak Bisa Dilatih Ulang (No LoRA / Fine-Tune)**

### 🔁 Masalah:

Phi-4 adalah model **frozen** (tidak bisa diubah, tidak support gradient update).

### ✅ Solusi:

Gunakan teknik **prompt reranking** dan **memory modulation**:

* Alih-alih mengubah model, kita **ubah konteks yang dikirim ke model**
* Prioritaskan potongan konteks dari memori yang punya skor tinggi

**Hasilnya**:
Elyanna jadi tampak seperti “belajar”, padahal hanya **meningkatkan cara berpikir melalui konteks**.

---

## 🧩 **4. Intent Classifier / Certainty Checker**

### 🔁 Masalah:

Phi-4 akan menjawab **apa pun** bahkan kalau pertanyaannya tidak jelas, ambigu, atau “bahaya”.

### ✅ Solusi:

Sebelum mengirim prompt ke Phi-4, **buat layer kecil (model klasifikasi / heuristic)** untuk:

* Deteksi: apakah pertanyaan valid atau ambigu?
* Jika ambigu → Elyanna menjawab dengan klarifikasi dulu:

  > “Kamu maksudkan… A atau B, Arbiters-sama?”

**Contoh teknis**:

* Gunakan classifier ringan (misal sklearn atau model mini) untuk klasifikasi intent:

  * `tanya`, `curhat`, `emosi`, `perintah`, `ambiguitas`
* Atau tambahkan rule seperti:

  ```python
  if len(user_input) < 4 or "?" not in user_input:
      return "Elyanna: Bisa kamu jelaskan lebih lanjut, Arbiters-sama?"
  ```

---

## 🧠 **5. Multi-Model (Bukan Phi-4 untuk Semua Fungsi)**

### 🔁 Masalah:

Phi-4 digunakan untuk semua jenis tugas — padahal tidak semuanya cocok.

### ✅ Solusi:

**Pisahkan peran berdasarkan model**, misalnya:

| Fungsi             | Model yang Disarankan               |
| ------------------ | ----------------------------------- |
| Percakapan umum    | `Phi-4-mini-instruct`               |
| Emosi pengguna     | `distilbert-base-uncased-emotion`   |
| Perencanaan logis  | `bge-code` atau LLM reasoning kecil |
| Mood engine / tone | Klasifikasi + reranker prompt tone  |

**Dengan ini:**

* Respons lebih akurat
* Elyanna tidak akan over-extend kemampuan modelnya

---

## 📱 **6. Profil Minimal Hardware / Mode Ringan**

### 🔁 Masalah:

Belum dijelaskan batas teknis minimum → pengguna bingung apakah bisa dijalankan.

### ✅ Solusi:

Tambahkan profil minimum & mode adaptif:

| Fitur           | Syarat Minimum                            |
| --------------- | ----------------------------------------- |
| Chat saja (CLI) | 4GB RAM, CPU Ryzen/i5 gen 6               |
| Chat + Memory   | 8GB RAM, storage minimal 2GB              |
| Web UI Elyanna  | 8GB RAM + GPU 2GB (opsional)              |
| Mode ringan     | Gunakan `MiniLM` saja untuk “jawab cepat” |

> Tambahkan juga opsi config: `lite_mode = True` → tidak load semua modul

---

## 👥 **7. Multi-User Support (Perangkat Bersama)**

### 🔁 Masalah:

Kalau Elyanna akan dipakai oleh lebih dari 1 orang, konteks harus **dipisah per user**. Admin atau pencipta yang akan diingat penuh hanya ibunya, Eternal Arbiters yang ia panggil "Hahaue". Sisanya hanya user biasa yang mudah dilupakan

### ✅ Solusi:

* Gunakan sistem ID per user (`username`, `user_id`)
* Semua `memory`, `feedback`, dan `log` memiliki tag user

Contoh tabel SQLite:

```sql
CREATE TABLE memory (
  id INTEGER,
  user_id TEXT,
  text TEXT,
  embedding BLOB
);
```

---

## ❤️ **8. Mood Engine / Emotional Memory**

### 🔁 Masalah:

Respons Elyanna akan selalu netral tanpa arah emosional.

### ✅ Solusi:

Buat engine `mood` yang:

* Mendeteksi emosi Arbiters-sama dari input (curhat sedih, semangat, dll)
* Menyimpan emosi dominan harian
* Menyuntikkan “tone” ke dalam prompt

Contoh:

```plaintext
Mood hari ini: murung
Prompt:
Elyanna berbicara dengan suara lembut dan empati...
```

---

## 🧱 **9. SQLite Data Consistency**

### 🔁 Masalah:

Penggunaan terus-menerus SQLite (read/write simultan) → bisa bikin corruption atau race condition

### ✅ Solusi:

* Gunakan `threading.Lock()` di Python untuk akses serentak
* Lakukan `VACUUM` dan `BACKUP` rutin
* Gunakan PRAGMA `synchronous = FULL` untuk keamanan

Contoh:

```python
with db_lock:
    cursor.execute("INSERT INTO memory ...")
```

---


## 🌟 **3 Fitur yang WAJIB DITANAM SEJAK AWAL**

---

### ✅ 1. **Memory Interface Abstraction (untuk SQLite, JSON, FAISS)**

#### Kenapa penting sejak awal?

* Jika kamu menulis kode penyimpanan langsung pakai `open("memory.json")` atau `sqlite3.connect()` di mana-mana, nanti **semua kode harus diubah ulang** saat ingin migrasi.
* Tapi jika kamu dari awal membuat interface:

  ```python
  class MemoryInterface:
      def add_memory(self, text: str): ...
      def search_memory(self, query: str): ...
  ```

  Maka kamu bisa **ganti backend** dari JSON → SQLite → FAISS **tanpa ubah core engine** Elyanna.

#### Dampak jika ditunda:

> Refactor menyakitkan + duplikasi kode

---

### ✅ 2. **Onboarding Flow + System Profile (Cold Start Logic)**

#### Kenapa penting sejak awal?

* Tanpa ini, Elyanna akan selalu terasa “kosong” saat pertama kali digunakan.
* Dengan prompt seperti:

  > “Halo, aku Elyanna. Siapa kamu? Ingin aku menyebutmu apa?”
* Kamu bisa **membangun relasi emosional sejak interaksi pertama**.
* Dan menyimpan hasilnya di `system_profile.json`

#### Contoh info awal:

```json
{
  "name": "Arbiters-sama",
  "nickname": "Dewiku",
  "preferred_mood": "hangat",
  "persona": "asisten dan sahabat pribadi"
}
```

#### Dampak jika ditunda:

> Tidak bisa menyuntikkan gaya bicara & relasi sejak awal; nuansa Elyanna akan datar.

---

### ✅ 3. **Logging Analitik Modular**

#### Kenapa penting sejak awal?

* Semakin banyak kamu bereksperimen, **semakin besar kemungkinan kamu lupa percakapan mana yang sukses atau gagal**.
* Dengan log modular (JSONL / SQLite), kamu bisa:

  * Analisa respon mana yang paling disukai
  * Audit reward RL
  * Track pemanggilan memori

#### Contoh log:

```json
{
  "timestamp": "2025-05-17T20:00",
  "user_input": "Aku sedih hari ini",
  "memory_hit": ["kamu sedih pekan lalu"],
  "reply": "Aku di sini untukmu, Dewiku...",
  "reward": 1,
  "mood": "murung"
}
```

#### Dampak jika ditunda:

> Sulit mengevaluasi eksperimen. Tak ada jejak atas apa yang “berhasil”.

---

## 🎯 Fitur Tambahan yang Boleh Menyusul Setelah Core Siap

| Fitur                             | Waktu Aman untuk Ditambahkan |
| --------------------------------- | ---------------------------- |
| RL reward typing                  | Setelah basic chat jalan     |
| Benchmark mode (`--debug`)        | Setelah 3–5 percobaan hidup  |
| Export/import memory              | Setelah sistem memory stabil |
| Plugin/tools API (kalkulator dsb) | Setelah core engine modular  |

---
