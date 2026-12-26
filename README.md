# 🛍️ Customer Segmentation using K-Means Clustering & Silhouette Analysis
# تقسيم العملاء باستخدام خوارزمية K-Means وتحليل Silhouette Score

![Python](https://shields.io)
![Scikit-Learn](https://shields.io)
![Kaggle](https://shields.io)
![Course](https://shields.io)

---

## 📌 Project Overview | نظرة عامة على المشروع

**English:**  
This repository presents a complete end-to-end **Unsupervised Learning** workflow applied to the **Mall Customer Segmentation Dataset** on Kaggle. Moving beyond simple binary clustering, this project identifies **5 distinct customer segments** using **K-Means Clustering**, determines the optimal cluster count via the **Elbow Method**, validates clustering cohesion and separation using **Silhouette Analysis**, and performs **Sensitivity & Outlier Detection**.

**العربية:**  
يستعرض هذا المستودع تطبيقاً عملياً متكاملاً لتقنيات **التعلم غير الخاضع للإشراف (Unsupervised Learning)** على بيانات تقسيم عملاء المراكز التجارية (**Mall Customer Segmentation Dataset**) عبر منصة Kaggle. يهدف المشروع إلى تقسيم البيانات إلى **5 مجموعات متعددة (Multi-Cluster)** باستخدام خوارزمية **K-Means**، وتحديد العدد الأمثل للمجموعات عبر **طريقة الكوع (Elbow Method)**، وتقييم جودة التماسك والتباعد باستخدام **معامل Silhouette**، بالإضافة إلى تحليل حساسية التهيئة وكشف القيم الشاذة (**Outlier Detection**).

---

## 📂 Repository Structure | هيكلية المستودع

```text
├── notebooks/
│   └── kmeans-customer-segmentation.ipynb   # Main Kaggle Jupyter Notebook
├── images/
│   ├── elbow_method.png                     # WCSS vs. Number of Clusters plot
│   └── kmeans_clusters.png                  # 5 Clusters & Centroids visualization
├── data/
│   └── Mall_Customers.csv                   # Dataset (200 records, 5 features)
└── README.md                                # Bilingual Project Documentation
```

---

## 📊 Dataset Description | وصف البيانات

* **Source:** [Mall Customer Segmentation Data (Kaggle)](https://kaggle.com)
* **Size:** `200` rows × `5` columns (`0` missing values).
* **Selected Features for Clustering:**
  * `Annual Income (k$)` — الدخل السنوي للعميل (بآلاف الدولارات).
  * `Spending Score (1-100)` — مؤشر الإنفاق المخصص للعميل من 1 إلى 100.

---

## ⚙️ Methodology & Workflow | منهجية العمل والخطوات

### 1. Data Preprocessing & Feature Scaling | تجهيز البيانات وتوحيد المقاييس
* **English:** Checked data integrity (`0` null values) and applied `StandardScaler` so both features contribute equally to Euclidean distance calculations.
* **العربية:** التحقق من خلو البيانات من القيم المفقودة، وتطبيق `StandardScaler` لتوحيد مقياس الميزات نظراً لاعتماد خوارزمية K-Means على المسافة الإقليدية (Euclidean Distance).

### 2. Optimal K Selection (Elbow Method) | تحديد العدد الأمثل للمجموعات
* **English:** Computed the **Within-Cluster Sum of Squares (WCSS)** across \(K \in [1, 10]\). A sharp bend ("elbow") occurs at **K = 5**, reducing WCSS from `399.98` (K=1) down to **`65.57`** (K=5).
* **العربية:** حساب مجموع المربعات داخل المجموعة (**WCSS**) لقيم K من 1 إلى 10، حيث يظهر الانحناء بوضوح عند **K = 5** وتنخفض قيمة WCSS إلى **`65.57`**.

### 3. K-Means Clustering & Centroid Extraction | تدريب النموذج واستخراج المراكز
* **English:** Trained `KMeans(n_clusters=5, init='k-means++')` until convergence and inverse-transformed cluster centroids back to the original scale.
* **العربية:** تدريب نموذج K-Means بعدد 5 مجموعات حتى مرحلة الثبات (Convergence) وإرجاع إحداثيات المراكز (**Centroids**) إلى مقياسها الأصلي لتسهيل تفسير الشرائح.

### 4. Evaluation via Silhouette Score | تقييم الجودة باستخدام معامل Silhouette
* **English:** Evaluated cluster cohesion (a) and separation (b) using the Silhouette formula:
  \[s = \frac{b - a}{\max(a, b)}\]
* **العربية:** قياس مدى تماسك النقاط داخل مجموعتها (a) وتباعدها عن المجموعات الأخرى (b)، حيث تراوح القيمة بين -1 و +1 وكلما اقتربت من +1 دلّ ذلك على جودة تجميع أعلى.

### 5. Initialization Sensitivity & Outlier Detection | اختبار الحساسية وكشف القيم الشاذة
* **English:** Compared `random` initialization against `k-means++`, and extracted the top 5% furthest data points from their centroids as potential outliers (e.g., `CustomerID 200` with distance `1.926`).
* **العربية:** مقارنة التهيئة العشوائية مع `k-means++`، واستخراج أبعد 5% من النقاط عن مراكز مجموعاتها باعتبارها قيماً شاذة محتملة (Outliers).

---

## 📈 Experimental Results | النتائج التجريبية

### A. Identified Customer Segments (K = 5) | شرائح العملاء المستخرجة

| Cluster | Customers Count | Centroid: Income (k\$) | Centroid: Spending Score | Segment Profile (EN) | وصف الشريحة (AR) |
| :---: | :---: | :---: | :---: | :--- | :--- |
| **Cluster 0** | 81 | `55.30` | `49.52` | Average Income, Average Spending | دخل متوسط وإنفاق متوسط |
| **Cluster 1** | 39 | `86.54` | `82.13` | High Income, High Spending (VIP) | دخل مرتفع وإنفاق مرتفع (فئة مميزة) |
| **Cluster 2** | 22 | `25.73` | `79.36` | Low Income, High Spending | دخل منخفض وإنفاق مرتفع |
| **Cluster 3** | 35 | `88.20` | `17.11` | High Income, Low Spending (Careful) | دخل مرتفع وإنفاق منخفض (حذرون) |
| **Cluster 4** | 23 | `26.30` | `20.91` | Low Income, Low Spending (Sensible) | دخل منخفض وإنفاق منخفض |

### B. Silhouette Score Comparison across K | مقارنة معامل Silhouette

| Number of Clusters (K) | Average Silhouette Score | Evaluation Verdict |
| :---: | :---: | :--- |
| K = 2 | `0.3213` | Under-segmented |
| K = 3 | `0.4666` | Moderate structure |
| K = 4 | `0.4939` | Good structure |
| **K = 5 (Optimal)** | **`0.5547`** | **Highest Cohesion & Separation ✅** |
| K = 6 | `0.5399` | Slight cluster splitting |
| K = 7 | `0.5281` | Over-segmented |

---

## 🖼️ Visualizations | الرسوم البيانية للنتائج

| Elbow Method (`images/elbow_method.png`) | K-Means Clusters (`images/kmeans_clusters.png`) |
| :---: | :---: |
| ![Elbow Method](images/elbow_method.png) | ![K-Means Clusters](images/kmeans_clusters.png) |

---

## 🚀 How to Run | طريقة التشغيل

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd your-repo-name
   ```
2. **Install dependencies:**
   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn
   ```
3. **Run the Notebook:**
   Open `notebooks/kmeans-customer-segmentation.ipynb` in Jupyter Notebook or Kaggle and execute all cells sequentially.

---

## 👤 Author | إعداد الطالب
* **Name:** Yazan Zuhair Qasem — AI & Data Science Student
* **Course:** CS 522 – Selected Topics in Computer Science
