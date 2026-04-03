# 📚 Jurnal Summarization menggunakan mT5

Proyek ini bertujuan untuk melakukan **automatic text summarization pada jurnal ilmiah berbahasa Indonesia** menggunakan model **mT5 (Multilingual T5)**.

Model dilatih untuk menghasilkan ringkasan yang ringkas, relevan, dan tetap mempertahankan konteks ilmiah dari teks asli.

---

## 🚀 Fitur Utama

- 🔍 Preprocessing teks jurnal
- 🤖 Fine-tuning model mT5
- ✂️ Generasi ringkasan otomatis
- 🌐 Support Bahasa Indonesia

---

## 🧠 Model

Model yang digunakan:
google/mt5-small

---

## 📦 Struktur Project

- preprocessing.py
- training.py
- preprocessing.ipynb
- training.ipynb
- .gitignore
- README.md

---

## ⚙️ Cara Menjalankan

1. Install dependencies:
```python
pip install transformers datasets accelerate
```

2. Jalankan preprocessing di:


3. Training:

---

## 📥 Pretrained Model

Download model:
https://drive.google.com/
---

## 🧪 Contoh Penggunaan

```python
def summarize(text):
    input_text = "ringkas jurnal berikut: " + text
    inputs = tokenizer(input_text, return_tensors="pt", max_length=512, truncation=True)
    outputs = model.generate(**inputs, max_length=150, num_beams=4)
    return tokenizer.decode(outputs[0], skip_special_tokens=True)
```

---

## 📊 Hasil Training

Validation Loss: ~3.0

---

## ⚠️ Catatan

Dataset dan model tidak disertakan karena ukuran besar.

---

## 👨‍🎓 Tujuan

Tugas akhir NLP summarization.

---

✨ From long journals to concise insights.
