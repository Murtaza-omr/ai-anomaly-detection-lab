# مختبر كشف الشذوذ بالذكاء الاصطناعي | AI Anomaly Detection Lab

**المبرمج مرتضى / Programmer Mortada**

## العربية
كشف شذوذ حقيقي يعمل بالكامل في متصفحك على بياناتك — مثل منصات مراقبة المصانع والبنوك ومراكز البيانات الأمريكية والأوروبية، ونادر بالعربي في الشرق الأوسط. أربع طرق حقيقية: **Isolation Forest** (120 شجرة عزل ببذرة ثابتة)، **مسافة Mahalanobis** (تراعي ارتباط الخصائص)، **kNN** (مسافة أقرب 5 جيران بعد التوحيد)، و**Robust Z** (وسيط/MAD)، أو تجميع Ensemble يدمج رتبها. لوحة تحكم حية بـ8 مؤشرات، رسم توزيع الدرجات ومخطط انتشار، أعلى السجلات الشاذة مع تفسير محسوب (أقوى انحراف بوحدة MAD)، وتقييم حقيقي Precision/Recall/F1/AUC عند وجود عمود تسمية 0/1. بياناتك لا تغادر جهازك أبداً. العيّنة التجريبية مولّدة محلياً وموسومة بوضوح للتجربة فقط.

**المعاينة:** https://murtaza-omr.github.io/ai-anomaly-detection-lab/

### طريقة الاستخدام
1. الصق CSV أو ارفعه، أو اضغط «عيّنة تجريبية موسومة» للتجربة.
2. اختر الخصائص الرقمية وعمود التسمية (اختياري، 0 = طبيعي و1 = شاذ؛ لا يدخل كخاصية أبداً منعاً للتسريب).
3. اختر الطريقة ونسبة الشذوذ المتوقعة ثم «تشغيل الكشف».
4. راجع لوحة التحكم والرسوم وأعلى السجلات مع تفسيرها.
5. صدّر النتائج CSV بالدرجات أو تقرير JSON.
6. اسأل مساعد **صابونة AI** 🔴 عن المشروع أو نتائجك الحالية.

## English
Real anomaly detection running entirely in your browser on your own data — like US/European factory, banking and data-centre monitoring platforms, rare in Arabic in the Middle East. Four real methods: **Isolation Forest** (120 isolation trees, fixed seed), **Mahalanobis distance** (correlation-aware), **kNN** (5-nearest-neighbour distance after standardisation) and **Robust Z** (median/MAD), or an Ensemble merging their ranks. Live 8-indicator dashboard, score histogram and scatter plot, top anomalous records with a computed explanation (strongest MAD deviation), and real Precision/Recall/F1/AUC when a 0/1 label column exists. Your data never leaves your device. The demo sample is generated locally and clearly labeled for trying only.

**Live preview:** https://murtaza-omr.github.io/ai-anomaly-detection-lab/

### How to use
1. Paste or upload a CSV, or press the labeled demo sample to try it.
2. Pick numeric features and the optional label column (0 = normal, 1 = anomalous; it is never used as a feature, preventing leakage).
3. Choose a method and expected anomaly rate, then Run detection.
4. Read the dashboard, charts and explained top records.
5. Export scored CSV or a JSON report.
6. Ask the **Sabouna AI** 🔴 assistant about the project or your current results.

## التواصل | Contact
- Instagram: [@hd34](https://instagram.com/hd34)
- Phone: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

© المبرمج مرتضى / Programmer Mortada
