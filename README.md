#  Animal Image Classification

##  Deskripsi Proyek
Proyek ini merupakan implementasi klasifikasi gambar hewan menggunakan
Convolutional Neural Network (CNN) berbasis arsitektur Sequential.
Model dilatih untuk membedakan 3 kelas hewan: **Chicken**, **Dog**, dan **Spider**.

## Dataset
- **Sumber**  : [Animals-10 — Kaggle](https://www.kaggle.com/datasets/alessiocorrado99/animals10)
- **Total gambar** : 12.782 gambar
- **Jumlah kelas** : 3 kelas
- **Resolusi**     : Bervariasi (tidak seragam / tanpa resize paksa di sumber)

##  Kelas
- dog
- chicken
- spider

##  Pembagian Dataset
| Split      | Proporsi |
|------------|----------|
| Train      | 70%      |
| Validation | 15%      |
| Test       | 15%      |

##  Arsitektur Model
- **Tipe**         : CNN Sequential
- **Input Size**   : 160 × 160 × 3
- **Layer utama**  : Conv2D, MaxPooling2D, BatchNormalization, Dropout, Dense
- **Optimizer**    : Adam
- **Regularisasi** : BatchNorm + Dropout + L2
- **Augmentasi**   : Rotation, Zoom, Shift, Horizontal Flip

##  Hasil Akurasi
| Metrik              | Nilai   |
|---------------------|---------|
| Train Accuracy | 99.30%  |
| Val Accuracy   | 96.14%  |
| Final Test Accuracy | 96.51%  |

##  Callbacks yang Digunakan
- `EarlyStopping`
- `ModelCheckpoint`
- `ReduceLROnPlateau`
- `CSVLogger`

##  Format Model yang Disimpan
| Format       | Lokasi              | Kegunaan                          |
|--------------|---------------------|-----------------------------------|
| SavedModel   | `saved_model/`      | Deployment server / cloud         |
| TF-Lite      | `tflite/model.tflite` | Perangkat mobile / embedded     |
| TensorFlow.js| `tfjs_model/`       | Aplikasi berbasis browser / JS    |

##  Struktur Folder
```
submission/
├── saved_model/          # TensorFlow SavedModel
├── tflite/
│   ├── model.tflite      # Model TF-Lite
│   └── label.txt         # Daftar label kelas
├── tfjs_model/           # TensorFlow.js model
├── README.md
└── requirements.txt
```

##  Requirements
Lihat `requirements.txt`
