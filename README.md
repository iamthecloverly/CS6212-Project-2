# CS6212 - Project 2: Analysis of Pareto-Optimal Points Algorithms

**Author:** Sribalaji Annamalai Senthilkumar (G44627522)
**Date:** 10/15/2025

---

## 1. Project Overview

This project provides a comprehensive theoretical and experimental analysis of four different algorithms designed to solve the **Pareto-Optimal Points (Staircase) Problem**. Each algorithm is implemented and analyzed in its own dedicated Google Colab notebook to validate its specific time complexity.

The four algorithms analyzed are:
1.  **Iterative Search:** An $O(nh)$ greedy algorithm.
2.  **Divide and Conquer:** An $O(n \log n)$ recursive algorithm.
3.  **Output-Sensitive Algorithm:** A complex $O(n \log h)$ algorithm.
4.  **Pre-sorted Scan:** An optimal $O(n)$ algorithm for pre-sorted input.

---

## 2. How to Run the Code and Grade the Project

This project is organized into four separate Google Colab notebooks, one for each of the required algorithms. Please follow the instructions below for each part.

### General Instructions for Each Notebook:
1.  **Open the Link:** Click on the Colab link for the algorithm you wish to grade.
2.  **Run All Cells:** The easiest way to execute the analysis is to go to the menu and select **`Runtime -> Run all`**.
3.  **Review the Output:** After running, the notebook will display the complete analysis, including:
    * The implementation of the algorithm.
    * A formatted **Numerical Data Table** showing the experimental results.
    * The calculated **Scaling Constant**.
    * The final **Graph** plotting experimental runtime vs. the theoretical complexity, which visually validates the analysis.

---

### Links to Individual Algorithm Analyses

#### **Part 1: The $O(nh)$ Algorithm**
* **Description:** An iterative search algorithm.
* **Colab Link:** [https://colab.research.google.com/drive/1zARH6cV5RtFGNa5VItnLURrpGRVRFLje?usp=sharing](https://colab.research.google.com/drive/1zARH6cV5RtFGNa5VItnLURrpGRVRFLje?usp=sharing)

#### **Part 2: The $O(n \log n)$ Algorithm**
* **Description:** A recursive, divide-and-conquer algorithm.
* **Colab Link:** [https://colab.research.google.com/drive/13ZwQ7mtnchBKG0EGdyi63bKyCaD6ofV1?usp=sharing](https://colab.research.google.com/drive/13ZwQ7mtnchBKG0EGdyi63bKyCaD6ofV1?usp=sharing)

#### **Part 3: The $O(n \log h)$ Algorithm**
* **Description:** A complex, output-sensitive algorithm.
* **Colab Link:** [https://colab.research.google.com/drive/1l6sudGu2TtYzjei_gYismHCjZqVWfWU9?usp=sharing](https://colab.research.google.com/drive/1l6sudGu2TtYzjei_gYismHCjZqVWfWU9?usp=sharing)

#### **Part 4: The $O(n)$ Algorithm**
* **Description:** An optimal linear-time algorithm for pre-sorted input.
* **Colab Link:** [https://colab.research.google.com/drive/1YJj5qqXZlkGX3ocdTYCdLiTU6eMng8HV?usp=sharing](https://colab.research.google.com/drive/1YJj5qqXZlkGX3ocdTYCdLiTU6eMng8HV?usp=sharing)

---

## 3. Structure of Each Notebook

Each of the four Colab notebooks follows a consistent, report-like structure for clarity and easy grading:
* **Cell 1: Imports:** Imports all necessary libraries.
* **Cell 2: Algorithm Implementation:** Contains the fully-commented Python function for the specific algorithm.
* **Cell 3: Experimental Setup:** Contains the helper functions for generating test data and defining the test cases.
* **Cell 4: Run Experiment:** Executes the timing tests.
* **Cell 5: Output Numerical Data:** Prints the formatted results table and scaling constant.
* **Cell 6: Generate Graph:** Creates the final plot for visual analysis.