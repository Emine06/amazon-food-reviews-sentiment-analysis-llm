# 🍔 Amazon Fine Food Reviews — LLM Sentiment Analysis

Zero-shot LLM kullanarak Amazon ürün yorumlarını 
Pozitif/Negatif olarak sınıflandıran bir NLP projesi.

## 🚀 Proje Özeti
Bu proje, büyük dil modelleri (LLM) ile metin sınıflandırmanın 
nasıl yapıldığını göstermek amacıyla geliştirilmiştir.
Herhangi bir model eğitimi yapılmadan, sadece prompt 
mühendisliği ile yüksek doğruluk elde edilmiştir.

## 📊 Veri Seti
[Amazon Fine Food Reviews](https://www.kaggle.com/datasets/satyabrat35/amazon-food-review-dataset)
- 568.454 yorum
- 10+ yıllık veri (1999-2012)
- Stanford SNAP formatı

## 🧪 Yöntem
### Zero-Shot Sınıflandırma
Modele hiç örnek vermeden sadece talimatla sınıflandırma yapıldı.

### Prompt Karşılaştırması
```
Prompt 1 (Direkt):
"Classify this review as Positive or Negative."

Prompt 2 (Uzman Rolü):
"You are an expert food critic with 20 years of experience.
Classify this review as Positive or Negative."

Prompt 3 (Chain of Thought):
"Analyze this food review step by step:
1. Positive aspects?
2. Negative aspects?
3. Overall sentiment?"
```

## 📈 Sonuçlar
| Prompt | Doğruluk |
|--------|----------|
| Prompt 1 — Direkt | **%95** |
| Prompt 2 — Uzman rolü | %93 |
| Prompt 3 — Chain of Thought | %93 |

## 💡 Temel Bulgular
- Türkçe etiket kullanımı doğruluğu **%45'e** düşürdü
- İngilizce etikete geçince doğruluk **%90'a** çıktı
- Direkt prompt, uzman rolü ve CoT'tan daha iyi performans gösterdi
- Küçük modellerde prompt değişikliğinin etkisi sınırlı kaldı

## 🛠️ Kurulum
```bash
pip install transformers datasets huggingface_hub pandas
```

## 📁 Dosya Yapısı
```
├── notebook.ipynb       # Ana Kaggle notebook
├── README.md            # Bu dosya
```

## 🔗 Bağlantılar
- [Kaggle Notebook](#)
- [Veri Seti](https://www.kaggle.com/datasets/satyabrat35/amazon-food-review-dataset)

## 📚 Referans
J. McAuley ve J. Leskovec. "From Amateurs to Connoisseurs: 
Modeling the Evolution of User Expertise through Online Reviews"
WWW, 2013
