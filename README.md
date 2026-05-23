# Klasifikasi Gambar — Notebook (FER_2023)

Deskripsi
 - Notebook untuk tugas *Klasifikasi Gambar* (modul "Belajar Fundamental Deep Learning" — Dicoding). Meliputi pra-pemrosesan, augmentasi, pembangunan model CNN, pelatihan, evaluasi, dan konversi model (SavedModel / TFLite / TFJS).

Penulis
 - Muhammad Azrial Mahesha — muhammadazrialm23@gmail.com

Requirements
 - Lihat `requirements.txt` di folder proyek.
 - Instal lokal: `pip install -r requirements.txt`

Lingkungan yang Direkomendasikan
 - Python 3.8 — 3.10 (beberapa kombinasi TF/NumPy bisa sensitif pada 3.11+).
 - Untuk training lebih cepat gunakan GPU (Colab atau mesin lokal dengan driver CUDA yang sesuai).

Menjalankan (lokal)
 1. Buat virtual environment dan aktifkan:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1   # PowerShell
```

2. Instal dependensi:

```bash
pip install -r requirements.txt
```

3. Buka `Notebook.ipynb` di Jupyter/VS Code dan jalankan sel dari atas ke bawah.

Menjalankan di Google Colab (direkomendasikan untuk GPU)
 - Set runtime: `Runtime -> Change runtime type -> Hardware accelerator: GPU`.
 - Mount Google Drive (opsional):

```python
from google.colab import drive
drive.mount('/content/drive')
```

 - Contoh instal dependency di Colab (jalankan di sel pertama):

```bash
!pip install -q numpy pandas matplotlib seaborn scikit-learn scikit-image opencv-python Pillow tqdm h5py protobuf \
    tensorflow==2.21.0 tensorflowjs==4.22.0
```

 - Contoh ambil dataset dari Kaggle (opsional):

```bash
!pip install -q kaggle
!kaggle datasets download -d msambare/fer2013
!unzip -q fer2013.zip
```

Data
 - Notebook mengharapkan struktur dataset di `expression/dataset/` atau `Dataset-Final/train` dan `Dataset-Final/test` sesuai sel pembagian data di notebook.

Hasil Output
 - Model tersimpan di `saved_model/`, `tflite/`, dan `keras_model.keras` (lihat sel konversi model).
 - File label untuk TFLite: `tflite/label.txt`.

Catatan
 - Jika mengubah versi TensorFlow di Colab, restart runtime agar perubahan diterapkan.
 - Beberapa paket (mis. `tensorflowjs`, `tensorflow-decision-forests`) dapat memerlukan versi Python/paket khusus; lihat sel konversi di notebook untuk detail.

Kontak
 - Email: muhammadazrialm23@gmail.com
