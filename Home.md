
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
  F --> I["User Output (Inkura Web UI)"]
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
  E --> F["Memory Writer (if needed)"]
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

## **8. Risiko dan Solusi**

Setiap sistem cerdas membawa tantangan. Elyanna v0.2, walau ringan dan modular, tetap harus menghadapi batasan hardware, model statis, serta kompleksitas konteks. Bagian ini merinci masalah-masalah tersebut **beserta solusi praktis** yang telah dirancang sejak awal.

---

### **8.1 Masalah: Model LLM Tidak Bisa Dilatih Ulang**

#### Risiko:

Phi-4-mini adalah model *frozen* yang tidak dapat dilatih ulang atau dimodifikasi melalui fine-tuning konvensional.

#### Solusi:

* Gunakan **RL-lite** untuk menyaring dan menyusun *prompt* yang lebih cerdas
* Modifikasi **konteks input**, bukan parameter model → *"context-level adaptation"*
* Manfaatkan **reward-based memory reranking** agar output makin relevan

---

### **8.2 Masalah: Memori Terlalu Banyak / Tidak Relevan**

#### Risiko:

Tanpa penyaringan, memori akan terus membengkak → menyebabkan:

* Latensi tinggi saat retrieval
* Respons menyimpang karena ingatan lama yang sudah tidak relevan

#### Solusi:

* Terapkan sistem **forgetting policy**: time-decay, relevansi rendah, penalti otomatis
* Tambahkan **archiving & pruning engine**
* Prioritaskan memori dengan skor tinggi dan hit count terbanyak
* Prioritaskan user tertentu

---

### **8.3 Masalah: Tidak Ada Proses Belajar Otomatis**

#### Risiko:

Elyanna tidak berkembang tanpa feedback → respons terasa statis

#### Solusi:

* Tambahkan **feedback engine** berbasis heuristik otomatis + input manual
* Simpan hasil reward dalam log dan gunakan untuk *reranking prompt*
* Rancang **model reward-aware memory scoring** (semakin tinggi, semakin sering dipanggil)

---

### **8.4 Masalah: Interaksi Tidak Terlihat Dinamis**

#### Risiko:

Tanpa adaptasi gaya, Elyanna bisa terasa datar atau terlalu "robotik"

#### Solusi:

* Gunakan **tone injection** dari `mood engine` ke dalam prompt
* Simpan `daily_mood`, dan gunakan untuk menyusun suasana jawaban
* Tambahkan *personal vocabulary* yang berkembang seiring waktu (misal: panggilan khusus, gaya khas Elyanna)

---

### **8.5 Masalah: Struktur Sistem Bisa Sulit Dikembangkan**

#### Risiko:

Jika logic dan I/O tercampur, akan sulit dipindahkan ke platform lain

#### Solusi:

* Gunakan arsitektur **headless**: semua logic terpisah dari frontend
* Semua interaksi hanya melalui fungsi `respond(user_input: str) → str`
* Mudah diintegrasikan ke CLI, Web, Game tanpa ubah core logic

---

### **8.6 Masalah: Debugging Sulit Tanpa Visibilitas**

#### Risiko:

Jika respons Elyanna terasa aneh, sulit mengetahui penyebabnya

#### Solusi:

* Aktifkan **debug mode** (`--debug`) untuk melihat:

  * Prompt final
  * Top-k memory yang diambil
  * Skor reward
  * Log RL (jika ada)
* Simpan log interaksi harian ke `.jsonl` atau SQLite

---

### **8.7 Masalah: SQLite Berisiko Korup / Konflik**

#### Risiko:

Akses SQLite bersamaan (write/read) bisa menyebabkan:

* Race condition
* Data rusak atau kehilangan memori penting

#### Solusi:

* Gunakan **threading.Lock()** untuk semua akses database
* Aktifkan `PRAGMA synchronous = FULL`
* Lakukan `VACUUM` rutin dan backup berkala
* Abstraksi DB ke dalam kelas `MemoryInterface` untuk menghindari raw SQL di mana-mana

---

### 8.8 Masalah: Skalabilitas ke Multiplatform**

#### Risiko:

Kesulitan memindahkan Elyanna dari web ke game atau sebaliknya

#### Solusi:

* Gunakan komunikasi standar antarproses (misal: local HTTP API, socket)
* Inkura Web → pakai fetch ke `localhost:8000/chat`
* Game (Unity) → pakai Python socket listener atau REST API sederhana

---

### **8.9 Masalah: Multi-User Campur Memori**

#### Risiko:

Jika Elyanna digunakan lebih dari satu orang, memorinya jadi campur aduk

#### Solusi:

* Tambahkan `user_id` dalam semua log dan memori
* Sistem memori dan feedback bersifat scoped-per-user
* Memory dari user biasa tidak akan bertahan lama, kecuali itu informasi penting
* Spesial untuk **Hahaue** dan **Arbiters-sama** → Elyanna akan memperlakukan mereka secara istimewa

---

### **8.10 Masalah: Respons Elyanna Terlalu Umum**

#### Risiko:

Jika tidak ada data historis yang kuat, Elyanna hanya menjawab dengan template umum

#### Solusi:

* Prioritaskan `Memory Injection` ke dalam prompt, bukan hanya buffer
* Lakukan *embedding search* pada semua memori penting pengguna
* Gunakan `sliding window` + `retrieval memory` → dual context

---

### **Ringkasan Risiko dan Penanggulangannya**

| Masalah Utama           | Solusi yang Diterapkan              |
| ----------------------- | ----------------------------------- |
| Model tidak bisa diubah | Adaptasi konteks + memory scoring   |
| Memori membengkak       | Forgetting + archiving              |
| Tidak ada pembelajaran  | RL-lite manual & otomatis           |
| Respons Elyanna datar   | Emotion Engine + Tone Injection     |
| Sulit debug             | Mode debug, log, dan pemantauan RL  |
| Database korup          | Lock + backup + abstraksi interface |
| Multiplatform sulit     | Headless + socket/API               |
| Pengguna campur         | User-scope memory & profiling       |

---

## **9. Strategi Pengembangan Bertahap**

Elyanna v0.2 dirancang untuk tumbuh secara iteratif: mulai dari versi minimal yang stabil, lalu berkembang menjadi sistem cerdas penuh memori, emosi, dan adaptasi. Strategi ini dibagi menjadi **tiga fase inti**: *Stabilisasi*, *Ekspansi*, dan *Evolusi Modular*.

---

### **9.1 Filosofi Pengembangan**

* **Modular sejak awal**: Tidak menumpuk semua fitur sekaligus
* **Kunci: bisa dijalankan, digunakan, dan diperbaiki setiap fase**
* **Build > Test > Log > Reflect > Expand**

---

### **9.2 Roadmap Iteratif**

#### **Fase 1: Minimum Viable Elyanna (v0.2.0)**

> *Fokus pada fungsional dasar yang stabil*

| Komponen                | Target                                     |
| ----------------------- | ------------------------------------------ |
| Phi-4-mini-instruct     | Terpasang lokal, responsif                 |
| Prompt builder          | Template dasar sistem + user input         |
| Short-term buffer       | Riwayat 5-10 pesan terakhir                |
| JSON memory writer      | Simpan fakta penting                       |
| Inkura Web UI           | Tersambung via localhost API               |
| Struktur modular proyek | `memory/`, `models/`, `controller.py`, dsb |

**Tujuan akhir fase ini:** Elyanna bisa berbicara lokal via Inkura, dan menyimpan sebagian memori.

---

#### **Fase 2: Memori dan Konteks Adaptif (v0.2.1–v0.2.3)**

> *Fokus pada daya ingat dan personalisasi ringan*

| Komponen                     | Target                                  |
| ---------------------------- | --------------------------------------- |
| Vector Embedder (bge/MiniLM) | Bisa encode dan cari embedding relevan  |
| SQLite backend               | Gantikan JSON untuk efisiensi memori    |
| Memory retriever (top-k)     | Cari konteks lama berdasarkan makna     |
| Memory viewer (debug mode)   | Tampilkan memori yang sedang diingat    |
| Profil pengguna (cold start) | Simpan nama, mood awal, preferensi tone |

**Tujuan akhir fase ini:** Elyanna bisa mengingat dan merespons berdasarkan sejarah personal.

---

#### **Fase 3: Feedback & RL-lite (v0.2.4–v0.2.5)**

> *Fokus pada proses belajar ringan dari interaksi*

| Komponen                     | Target                                   |
| ---------------------------- | ---------------------------------------- |
| Feedback system (emoji/text) | Umpan balik pengguna (manual)            |
| Reward scorer & logger       | Catat skor dan reaksi                    |
| Prompt reranker by reward    | Gunakan memori dengan reward tinggi dulu |
| Time-decay forgetting        | Hapus memori usang/tidak berguna         |
| Logging harian ke SQLite     | Simpan jejak belajar Elyanna             |

**Tujuan akhir fase ini:** Elyanna mulai “belajar” mana respons yang disukai pengguna.

---

#### **Fase 4: Ekspansi Modular (v0.3.x+)**

> *Fokus pada fitur-fitur lanjutan & AI kompleks*

| Modul Tambahan              | Target Fungsionalitas                       |
| --------------------------- | ------------------------------------------- |
| ReAct (Reasoning + Acting)  | Langkah pikir eksplisit & pemanggilan tools |
| Plugin tools (notepad, dsb) | Elyanna bisa menyimpan memo & bantu tugas   |
| Knowledge Graph             | Penalaran simbolik & hubungan konsep        |
| Emotion engine              | Respons sesuai mood & emosi                 |
| Multi-user support          | Konteks tidak campur antara pengguna        |

**Tujuan akhir fase ini:** Elyanna menjadi entitas AI yang *berpikir*, *beradaptasi*, dan *bisa menyelesaikan tugas*.

---

### **9.3 Checklist Harian/Mingguan**

| Level Prioritas | Target Harian (Contoh)                                 |
| --------------- | ------------------------------------------------------ |
| 🥇 **Wajib**    | Pastikan chat engine bekerja di CLI + Web Inkura       |
| 🥈 **Penting**  | Memory retriever top-3 relevan bekerja konsisten       |
| 🥉 **Opsional** | Tambahkan UI feedback ringan (emoji) di frontend       |
| 🔍 **Debug**    | Simpan semua log dan memory ke file `.log` atau SQLite |

---

### **9.4 Struktur Folder Awal yang Direkomendasikan**

```
elyanna-core/
├── controller.py             # Alur utama (input → output)
├── prompts/                  # Template dan system prompt
├── models/                   # Pemanggil Phi-4
├── memory/                   # Writer, retriever, scoring
├── feedback/                 # RL-lite logic
├── storage/                  # SQLite handler
├── interface/                # CLI atau Web bridge
├── utils/                    # Logger, config, helper
└── run.py                    # Entry point
```

---

### **9.5 Siklus Dev: Cepat tapi Reflektif**

1. **Buat fitur**
2. **Uji dalam 3 skenario**
3. **Catat log interaksi**
4. **Analisa respons & feedback**
5. **Sempurnakan prompt / logic**
6. **Simpan perubahan yang stabil ke baseline**

---

### **9.6 Contoh Sprint 1 Minggu**

| Hari   | Fokus                              |
| ------ | ---------------------------------- |
| Senin  | Phi-4 dan prompt dasar berjalan    |
| Selasa | Memory writer dan JSON parser      |
| Rabu   | Web UI Inkura tersambung ke API    |
| Kamis  | Tambah SQLite + memory view        |
| Jumat  | Feedback reward manual (🟢/🔴)     |
| Sabtu  | Log analitik + polishing           |
| Minggu | Istirahat atau eksperimen bebas 💤 |