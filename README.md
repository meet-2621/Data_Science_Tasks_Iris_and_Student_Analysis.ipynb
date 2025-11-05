# Data Science Tasks – Iris and Student Analysis

This project contains four data science exercises implemented using **NumPy** and **pandas** in Python.  
It demonstrates data handling, distance computation, random sampling, and statistical analysis on real and generated datasets.

---

## 📊 **Tasks Overview**

### **1. Find 5 Closest Samples (Euclidean Distance)**
- Reads the **Iris dataset** directly from the UCI Machine Learning Repository.
- Takes user input for the first four numerical features.
- Computes the **Euclidean distance** between the input and all dataset samples.
- Displays the **five closest samples** along with their **class labels**.

### **2. Find 5 Closest Samples (Manhattan Distance)**
- Uses the same dataset and user input.
- Computes the **Manhattan (L1)** distance instead of Euclidean.
- Displays the classes of the **five nearest samples** accordingly.

### **3. Student Marks Analysis**
- Creates a custom CSV file with roll numbers and marks of 5 subjects.
- Calculates:
  - Mean marks for each student  
  - Overall (total) mean of all students
- Identifies:
  - **Best case:** Highest mean marks  
  - **Average case:** Closest to total mean  
  - **Worst case:** Lowest mean marks
- Saves the data as `student_marks.csv`.

### **4. Random Sampling from Iris Dataset**
- Randomly selects 10 samples from the Iris dataset.
- Computes:
  - **Mean**
  - **Standard deviation**
  for the selected subset of data.

---

## 🧩 **Technologies Used**
- Python 3.x  
- NumPy  
- pandas  
- Jupyter Notebook  

---

## ⚙️ **How to Run**
1. Clone this repository:
   ```bash
https://github.com/meet-2621/Data_Science_Tasks_Iris_and_Student_Analysis.ipynb
Open the notebook:jupyter notebook Data_Science_Tasks_Iris_and_Student_Analysis.ipynb
Run each cell step by step to view outputs.
Enter values when prompted in the distance calculation sections.

📈 Output Summary
Task	Description	Output
1	Euclidean Distance	Classes of 5 nearest samples
2	Manhattan Distance	Classes of 5 nearest samples
3	Student Marks CSV	Roll Nos. of best, average, and worst students
4	Random Sampling	Mean & Std. Deviation of random subset
📎 Dataset Reference

Iris Dataset: UCI Machine Learning Repository(https://archive.ics.uci.edu/ml/machine-learning-databases/iris/iris.data)

👩‍💻 Author
Manmeet Kaur
MCA| Aspiring Data Scientist

⭐ If you find this project helpful, don’t forget to star the repo on GitHub!
