# 🌸 Elyanna v0.2 — Local AI Companion with Vector Memory

Elyanna adalah proyek asisten AI lokal berbasis `Phi-4-mini-instruct` yang didesain untuk menjadi teman pribadi, reflektif, dan bermakna. Versi ini mampu **mengingat obrolan penting**, menggunakan **vector embedding**, serta menyimpan kenanganmu secara **lokal** di SQLite tanpa ketergantungan cloud.

---

## 🌐 Fitur Utama
- 🔒 **Lokal sepenuhnya** — tanpa koneksi ke internet
- 🧠 **Vector Memory** dengan `bge-small-en-v1.5`
- 🗃️ **SQLite storage** untuk menyimpan ribuan kenangan
- 🧾 **Prompt builder** yang menyisipkan konteks + memori
- 🧬 Siap untuk dikembangkan ke RL, Planner, ReAct, dll

---

## 🧩 Arsitektur Modular

```mermaid
graph TD
  subgraph 👤 User
    UI[User Input (CLI / Web UI)]
  end

  subgraph 🧹 Preprocessing
    Sanitize[Input Sanitizer]
    PromptBuilder[Prompt Builder]
  end

  subgraph 📚 Memory Engine
    Embedder[Vector Embedder (bge-small-en-v1.5)]
    Retriever[Memory Retriever (Cosine Similarity)]
    MemoryStore[(SQLite Memory DB)]
    AddMemory[Memory Writer]
  end

  subgraph 🧠 Phi-4 Model Engine
    Context[Context Assembler]
    Phi4[Phi-4-mini-instruct]
    Generator[Response Generator]
  end

  subgraph 💬 Output Layer
    Formatter[Response Formatter]
    Feedback[Feedback Engine (Optional RL)]
  end

  UI --> Sanitize --> PromptBuilder --> Retriever
  Retriever -->|search top-k| MemoryStore
  PromptBuilder --> Context

  UI --> Embedder --> AddMemory --> MemoryStore
  Retriever --> Context
  Context --> Phi4 --> Generator --> Formatter --> UI
  Formatter --> Feedback --> AddMemory

```