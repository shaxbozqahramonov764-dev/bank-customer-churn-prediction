# Bank mijozlarining ketishini bashorat qilish — Customer Churn

## Loyiha maqsadi
Bank mijozlarining xizmatlardan voz kechish (churn) xavfini Machine Learning yordamida baholash, klassifikatsiya modellarini taqqoslash va mijozlarni saqlab qolish bo‘yicha iqtisodiy tavsiyalar ishlab chiqish. Loyiha Mohirdev kursidagi amaliy topshiriq asosida bajarilgan.

## Ma’lumotlar to‘plami

- [Churn Modelling dataset (kurs manbasi)](https://raw.githubusercontent.com/alishermutalov/praktikum-datasets/refs/heads/praktikum/Churn_Modelling.xls)
- 10 000 ta mijoz: 7 963 ta bankda qolgan (79,63%), 2 037 ta ketgan (20,37%).
- Maqsadli ustun: `Exited` (0 — qolgan, 1 — ketgan).
- Identifikator va familiya modelga kiritilmagan.
- O‘qitish: 8 000 ta; test: 2 000 ta (407 ta ketgan).
- 10 ta boshlang‘ich belgi, One-Hot Encodingdan so‘ng 13 ta belgi.

## Bajarilgan ishlar

1. Ma’lumotlarni yuklash, statistik va vizual tahlil (EDA).
2. Keraksiz identifikatorlarni olib tashlash, stratifikatsiyalangan Train-Test Split.
3. One-Hot Encoding va StandardScaler (faqat train qismida fit).
4. Logistic Regression, SVM, Decision Tree, Random Forest va XGBoost modellarini qurish.
5. Confusion Matrix, ROC Curve va klassifikatsiya metrikalari asosida baholash.
6. Modellarni avtomatik taqqoslash, model va preprocessing obyektlarini Joblib yordamida saqlash.

## Test natijalari

| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| XGBoost | 84,50% | 66,55% | 47,91% | **55,71%** | 0,8361 |
| Random Forest | 85,50% | 74,68% | 43,49% | 54,97% | **0,8491** |
| SVM | **86,20%** | **85,03%** | 39,07% | 53,54% | 0,8284 |
| Decision Tree | 78,60% | 47,74% | **54,55%** | 50,92% | 0,6965 |
| Logistic Regression | 80,80% | 58,91% | 18,67% | 28,36% | 0,7747 |

Precision, Recall va F1-score ketgan mijozlar (1-sinf) uchun hisoblangan. Saqlangan test natijalariga ko‘ra XGBoost F1-score bo‘yicha dastlabki tanlov bo‘ldi: 407 nafar ketgan mijozdan 195 tasi aniqlandi, 212 tasi aniqlanmay qoldi, 98 ta yolg‘on ogohlantirish berildi. Random Forest ROC-AUC bo‘yicha, SVM esa Accuracy va Precision bo‘yicha yuqori natija ko‘rsatdi.

## Iqtisodiy tahlil va tavsiyalar

- Xavfi yuqori mijozlar bilan xizmat sifati va ehtiyojlari bo‘yicha individual muloqot qilish.
- Mijozni saqlab qolish takliflarining xarajati va qo‘shimcha daromadini nazoratli tajriba orqali o‘lchash.
- Noto‘g‘ri ogohlantirish va aniqlanmay qolgan mijozlarning xarajatlarini hisobga olib qaror chegarasini tanlash.

Modelning yuqori xavf deb baholashi mijozning albatta ketishini yoki taklif orqali saqlab qolinishi mumkinligini anglatmaydi.

## Ishga tushirish

```bash
pip install -r requirements.txt
jupyter notebook
```

`customer_churn.ipynb` notebookini oching va cell'larni ketma-ket bajaring. Datasetni yuklash uchun internet kerak. Repositoryda `churn_model.joblib` tayyor fayli mavjud. Notebookning yakuniy bo‘limi uni qayta yaratadi; unda tanlangan model, encoder, scaler va ustunlar tartibi saqlanadi. Joblib fayllarini faqat ishonchli manbadan, mos kutubxona versiyalarida yuklang.

## Texnologiyalar

Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, XGBoost, Joblib, Jupyter Notebook / Google Colab.

## Cheklovlar

Modelni tanlash ushbu test to‘plamidagi natijalar orqali amalga oshirilgan. Cross Validation va mustaqil tashqi validatsiya hali bajarilmagan. Decision Tree va Random Forest modellari uchun random_state belgilanmagan; qayta o‘qitish natijalari farq qilishi mumkin. Dublikat va anomaliyalar bo‘yicha chuqur tekshiruv, threshold optimallashtirish, guruhlar bo‘yicha xatolar va adolatlilik tahlili kelgusidagi ishlar hisoblanadi. Model ta’lim maqsadida yaratilgan, amaldagi bank qarorlari uchun mustaqil tekshiruv talab etiladi.

## Muallif

**Shaxboz Qahramonov** — iqtisodiyot yo‘nalishi talabasi, Data Science va Machine Learning sohasida rivojlanayotgan mutaxassis.

Loyiha korxonalarda ma’lumotlar asosida risklarni tahlil qilish va iqtisodiy qarorlarni qo‘llab-quvvatlash ko‘nikmalarini namoyish etadi.
