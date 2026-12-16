# BMM4111 Makine Öğrenmesi Dönem Projesi

Balıkesir Üniversitesi Bilgisayar Mühendisliği Bölümü dönem projesi. Aynı e-ticaret oturumu verisi üzerinde üç görev incelenir.

| Görev | Amaç |
| --- | --- |
| Sınıflandırma | Bir oturumda en az 20 ürün sayfasının ziyaret edilip edilmediğini tahmin etmek. |
| Regresyon | Ürün sayfalarında geçirilen toplam süreyi saniye cinsinden tahmin etmek. |
| Kümeleme | Oturumları gezinme özelliklerine göre gruplamak. |

## Veri kaynağı

**Online Shoppers Purchasing Intention Dataset**, [UCI Machine Learning Repository](https://doi.org/10.24432/C5F88Q). Veri seti 12.330 oturum ve 18 sütun içerir. UCI sayfasından indirilen `online_shoppers_intention.csv` dosyasını notebook ile aynı klasöre koyun.

## Gerekli dosyalar

| Dosya | İşlevi |
| --- | --- |
| `BMM4111_ML_Project.ipynb` | Veri incelemesi, model deneyleri, sonuç tabloları ve grafikler. |
| `online_shoppers_intention.csv` | Notebook’un okuduğu kaynak veri. |

Notebook ve CSV henüz GitHub’ın `main` dalında bulunmuyor. Bu dalı klonladıktan sonra notebook’un yerel kopyasını ve UCI’dan indirilen CSV’yi depo köküne ekleyin.

## Kurulum ve çalıştırma

Python 3.12 ve Jupyter kullanın. Depoyu klonlayıp bir sanal ortam oluşturun.

```bash
git clone https://github.com/ibrahimmay/bmm4111-ml-term-project.git
cd bmm4111-ml-term-project
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install "numpy==2.5.4" "pandas==3.1.1" "scipy==1.18.1" "scikit-learn==1.9.1" "matplotlib==3.11.2" "catboost==1.2.10" "notebook==7.6.5" "ipykernel==7.4.0"
```

Windows PowerShell’de sanal ortamı oluşturmak için `py -3.12 -m venv .venv`, etkinleştirmek için `.venv\Scripts\Activate.ps1` kullanın. Paket sürümleri yerel proje ortamından alınmıştır.

1. Notebook ile CSV’nin depo kökünde yan yana durduğunu kontrol edin.
2. Depo kökünde `python -m notebook BMM4111_ML_Project.ipynb` komutunu çalıştırın. Jupyter’da oluşturduğunuz Python 3.12 ortamının kernel’ini seçin.
3. **Kernel → Restart Kernel and Run All Cells** komutuyla hücreleri baştan sona çalıştırın. Sonraki bölümler, önceki hücrelerde hazırlanan girdileri ve model nesnelerini kullanır.
4. Sırasıyla veri kontrolleri, sınıflandırma, regresyon ve kümeleme çıktılarını inceleyin. Çapraz doğrulama, model taramaları ve tüm veri üzerindeki kümeleme deneyleri donanıma bağlı olarak zaman alabilir.

Sınıflandırma ve regresyon aynı eğitim/test ayrımını kullanır. Model ayarları eğitim verisindeki beş doğrulama katında karşılaştırılır. Kümelemede hedef sütunları girdi olarak kullanılmaz.
