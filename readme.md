# Parallel Logistic Regression using Data Parallel Gradient Descent

##  Overview

This project implements **Logistic Regression from scratch** and parallelizes it using **Data Parallel Gradient Descent** using Python multiprocessing.

The objective is to evaluate:

- Training Time  
- Speedup  
- Efficiency  
- Communication Cost  
- Accuracy  

---

##  Parallelization Strategy

- Dataset divided into multiple partitions  
- Each worker computes partial gradient  
- Master process averages gradients  
- Global weight update performed  

This follows a **data parallelism model**.

---

##  Experimental Results

**Sequential Time:** 2.43 sec  
**Accuracy:** 79.21%

### Parallel Results

| Workers | Time (sec) | Speedup | Efficiency |
|----------|------------|----------|------------|
| 1 | 30.47 | 0.0798 | 0.0798 |
| 2 | 21.18 | 0.1148 | 0.0574 |
| 4 | 14.31 | 0.1699 | 0.0425 |
| 8 | 19.28 | 0.1261 | 0.0158 |

---

##  Communication Cost

Communication cost increases linearly with the number of workers.

Example:

- 1 worker → 20,000 bytes  
- 8 workers → 160,000 bytes  

---

##  Observations

- Accuracy remains constant across workers  
- Speedup improves until 4 workers  
- 8 workers reduces performance  
- Efficiency decreases with increasing workers  
- Overhead dominates computation  

---

##  Technologies Used

- Python  
- NumPy  
- Scikit-learn  
- Matplotlib  
- Multiprocessing  

---

##  How to Run

1. Open in Google Colab  
2. Install dependencies  
3. Run all cells  

---

##  Key Learning

This project demonstrates:

- Trade-off between computation and communication  
- Practical limits of parallel ML training  
- Impact of multiprocessing overhead  
- Amdahl’s Law in real systems  
