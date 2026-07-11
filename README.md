# High-Efficiency Data Engineering Pipeline: Memory Optimization for Predictive Modeling

## 📈 Business Case & Project Overview
In predictive analytics, massive datasets often create significant operational bottlenecks, causing machine learning models to take days to generate predictions. To maximize business value without lowering data variance by reducing dataset size, implementing an optimized, memory-efficient storage architecture is critical.

This project outlines a proof-of-concept developed for **Training Data Ltd.**, a major online data science training provider. The objective is to optimize their largest customer dataset—containing anonymized student information—which will ultimately feed into a machine learning model predicting whether students are actively looking for a new job (`job_change`). This insight allows Training Data Ltd. to direct high-probability candidates to prospective recruiters efficiently.

### 🚀 Key Technical Achievement
* **80% Memory Reduction:** Successfully compressed the core training dataset from **2.0+ MB down to 400.2 KB** while retaining 100% data integrity and structural variance.
* **Pipeline Speedup:** Transitioning from generic data types to explicit nominal, ordinal, and downcasted numeric representations drastically reduces computational overhead for downstream model training.

---

## 🛠️ Data Architecture & Schema Rules
The pipeline transforms the raw customer data (`customer_train.csv`) according to production-grade data engineering constraints:

| Column | Data Type | Optimization Strategy | Description |
| :--- | :--- | :--- | :--- |
| **student_id** | `int32` | Downcasted from `int64` | A unique ID for each student. |
| **city** | `category` | Nominal Categorical | A code for the city the student lives in. |
| **city_development_index**| `float16` | Downcasted from `float64` | A scaled development index for the city. |
| **gender** | `category` | Nominal Categorical | The student's gender (Male, Female, Other, NaN). |
| **relevant_experience** | `bool` | Mapped & Casted to Boolean | Indicator of the student's work-relevant experience. |
| **enrolled_university** | `category (Ordered)`| Ordinal Hierarchy | The type of university course enrolled in (if any). |
| **education_level** | `category (Ordered)`| Ordinal Hierarchy | The student's education level. |
| **major_discipline** | `category` | Nominal Categorical | The educational discipline of the student. |
| **experience** | `category (Ordered)`| Ordinal Hierarchy | The student's total work experience (in years). |
| **company_size** | `category (Ordered)`| Ordinal Hierarchy | Number of employees at current employer. |
| **company_type** | `category` | Nominal Categorical | The type of company employing the student. |
| **last_new_job** | `category (Ordered)`| Ordinal Hierarchy | Years between current and previous jobs. |
| **training_hours** | `int32` | Downcasted from `int64` | The number of hours of training completed. |
| **job_change** | `bool` | Casted to Boolean | Target Variable: Looking for a job (1) or not (0). |

---

## 💻 Technical Implementation Phases

The data optimization pipeline is structured into a modular, step-by-step notebook design:

1. **Phase 1: Numeric Downcasting & Boolean Vectorization**
   * Identifies columns containing only binary states `[0, 1]` (including those with `NaN` elements) and maps them cleanly to Python `bool` types.
   * Restructures standard heavy integers to `int32` and high-precision floating points to `float16`.
2. **Phase 2: Nominal Categorical Conversions**
   * Groups high-cardinality string columns (like `city`) and transforms them into memory-mapped categories.
3. **Phase 3: Ordinal Hierarchy Design**
   * Establishes explicit string sequences using `pd.CategoricalDtype(ordered=True)` to ensure accurate relative ranking for metrics like experience levels and enterprise company scaling.
4. **Phase 4: Target Enterprise Cohort Filtering**
   * Implements strict structural filtering to extract the core strategic segment requested by analytics: *Students with 10 or more years of experience working at enterprise companies with at least 1,000 employees.*

---

## 📊 Performance Audit (Before vs. After)

```text
BEFORE OPTIMIZATION:
Data columns (total 14 columns):
dtypes: float64(2), int64(2), object(10)
memory usage: 2.0+ MB

AFTER OPTIMIZATION:
Data columns (total 14 columns):
dtypes: bool(2), category(9), float16(1), int32(2)
memory usage: 400.2 KB

### Final Pipeline Summary
* **Original Data Volume:** 19,158 rows | Memory: ~2.0+ MB
* **Optimized Data Volume:** 19,158 rows | Memory: 400.2 KB (80% efficiency gain)
* **Strategic Enterprise Cohort (Filtered):** 2,201 rows | Memory: 69.5 KB

**Conclusion:** By structuring the data pipeline to leverage precise downcasting, nominal categorical mapping, and explicit ordinal hierarchies, we have created a high-throughput, memory-optimized dataset. This framework ensures that Training Data Ltd.'s downstream machine learning models can run on a highly reasonable timescale while preserving the complete integrity of the target student profiles.