<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Welcome to the Elyanna Wiki!</h1>
<pre><code class="language-mermaid">graph TD
A[User Input] --&gt; B[Prompt Builder - Context Memory]
B --&gt; C[Phi-4-mini]
C --&gt; D[Response to User]
D --&gt; E[RL Feedback Engine]
E --&gt; F[Update Memory - Knowledge Graph]
F --&gt; B
</code></pre>
<h2>Tabel Perbandingan: Dengan dan Tanpa Vector Embedding</h2>

Aspek | Tanpa Vector Embedding | Dengan Vector Embedding (MiniLM - BGE - lainnya)
-- | -- | --
🔁 Konteks Percakapan | Terbatas pada buffer token terakhir (sliding window) | Bisa mengambil konteks dari ribuan obrolan lalu (∞ potensi)
🧠 Memori Jangka Panjang | Tidak ada, atau sangat lemah (harus disuntik manual) | Ada — sistem bisa mencari memori yang relevan secara otomatis
🧩 Respons Kontekstual | Rentan kehilangan konteks penting | Lebih personal dan terarah karena relevansi makna
📉 Skalabilitas Memori | Tidak scalable, hanya bisa menyimpan teks kasar | Scalable — bisa simpan ribuan vektor dalam FAISS - SQLite
🧪 Kemampuan Belajar Pasif | Hampir nol | Sedikit meningkat: bisa “mengingat” informasi berulang
⚙️ Kerumitan Implementasi | Sangat sederhana | Butuh pipeline tambahan (encode, store, search)
⌛ Waktu Jawaban | Lebih cepat | Tambahan waktu ~50-100ms untuk pencarian vektor
🔍 Pencarian Topik Lama | Tidak bisa | Bisa — berdasarkan kemiripan semantik, bukan kata saja
🔐 Privasi Lokal | Sama (lokal) | Sama (embedding disimpan lokal, tetap aman)
🔮 Evolusi ke RL atau Planner | Terbatas, harus disuntik manual | Siap untuk diintegrasikan ke ReAct, RLHF, atau Planner

</body></html><!--EndFragment-->
</body>
</html>