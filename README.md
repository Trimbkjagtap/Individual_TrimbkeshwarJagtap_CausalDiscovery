# Causal Discovery and Structure Learning with DAGs

**Author:** Trimbkeshwar Jagtap  
**Student ID:** 002054545
**Course:** INFO 7390 - Crash Course in Causality  
**Instructor:** Professor Nik Bear Brown  
**Institution:** Northeastern University  
**Program:** MS in Information Systems  
**Date:** February 2026  

---

## 📋 Project Overview

This project provides a comprehensive guide to **causal discovery**—the process of learning causal structures (Directed Acyclic Graphs) directly from observational data. Through rigorous theoretical foundations, practical implementations, and real-world examples, this work demonstrates how causal discovery enables understanding of cause-and-effect relationships beyond mere correlations.

---

## 🎯 Learning Objectives

Upon completing this project, you will understand:

1. **Theoretical Foundations:**
   - Directed Acyclic Graphs (DAGs) as representations of causality
   - d-separation and conditional independence
   - Three fundamental causal structures (chains, forks, colliders)
   - Markov equivalence and identifiability limits

2. **Algorithmic Approaches:**
   - Constraint-based methods (PC Algorithm)
   - Score-based methods (GES, Greedy Search)
   - Continuous optimization (NOTEARS-style)

3. **Data Preparation:**
   - Sample size requirements and power analysis
   - Handling missing data (MCAR, MAR, MNAR)
   - Feature selection for causal discovery
   - Encoding categorical variables
   - Measurement error considerations

4. **Practical Applications:**
   - Healthcare: Protein signaling networks
   - Business: Marketing attribution and ROI optimization

---

## 📁 Repository Structure
```
Individual_TrimbkeshwarJagtap_CausalDiscovery/
├── Causality_Notebook.ipynb          # Main Jupyter notebook
├── Example1_Dataset/
│   ├── sachs_data.csv                # Protein signaling data
│   ├── algorithm_comparison.csv      # Performance metrics
│   └── README.md                      # Example 1 documentation
├── Example2_Dataset/
│   ├── marketing_data.csv            # Marketing funnel data
│   ├── algorithm_comparison.csv      # Performance metrics
│   └── README.md                      # Example 2 documentation
├── images/                            # All visualizations
│   ├── example1_*.png                # Example 1 figures
│   ├── example2_*.png                # Example 2 figures
│   └── ...
├── QuizQuestions.md                   # 15 assessment questions
├── Video_Link.txt                     # Link to video presentation
└── README.md                          # This file
```

---

## 🚀 Quick Start

### Prerequisites
```bash
Python 3.9+
Jupyter Notebook
Required libraries: numpy, pandas, matplotlib, seaborn, networkx, scikit-learn
Optional: causal-learn, pgmpy (for advanced algorithms)
```

### Installation
```bash
# Clone or download the repository
cd Individual_TrimbkeshwarJagtap_CausalDiscovery

# Install dependencies
pip install numpy pandas matplotlib seaborn networkx scikit-learn scipy

# Launch Jupyter Notebook
jupyter notebook Causality_Notebook.ipynb
```

### Running the Notebook

1. Open `Causality_Notebook.ipynb`
2. Run cells sequentially from top to bottom
3. All data files and visualizations will be generated automatically

---

## 📊 Key Results

### Example 1: Protein Signaling Network

- **Dataset:** 3,000 cells × 11 proteins
- **Best F1 Score:** ~0.70
- **Successfully recovered:** MAPK and PI3K pathways
- **Application:** Drug target identification, personalized medicine

### Example 2: Marketing Attribution

- **Dataset:** 2,000 customers × 8 marketing channels
- **Best F1 Score:** ~0.77
- **Key Finding:** Cart optimization has 60%+ causal attribution to purchase
- **Business Impact:** 15-25% expected ROI improvement through better attribution

---

## 🎥 Video Presentation

A 3-5 minute walkthrough of the notebook is available at the link provided in `Video_Link.txt`.

The video covers:
- Project overview and motivation
- Key theoretical concepts
- Walkthrough of Example 1 and Example 2
- Main findings and practical implications

---

## 📚 Key Concepts Covered

- **Causation vs Correlation**
- **Directed Acyclic Graphs (DAGs)**
- **d-Separation and Conditional Independence**
- **PC Algorithm (Constraint-Based)**
- **Score-Based Methods (GES, Greedy Search)**
- **Markov Equivalence**
- **Data Preparation Best Practices**
- **Sample Size Requirements**
- **Missing Data Mechanisms**
- **Feature Selection for Causality**
- **Temporal Constraints in Discovery**

---

## 🏆 Assessment

Complete the 15 quiz questions in `QuizQuestions.md` to test your understanding of:
- Conceptual foundations (DAGs, d-separation, causal structures)
- Technical details (algorithms, assumptions, limitations)
- Practical applications (healthcare, business, validation)

---

## 📖 References

See the References section in the main notebook for complete citations of:
- Foundational texts (Pearl, Spirtes, Peters, etc.)
- Algorithm papers (PC, GES, NOTEARS)
- Application domains (biology, economics, marketing)
- Modern developments (deep learning + causality)

---

## 🤝 Contributions

This project was completed as part of INFO 7390 coursework at Northeastern University. The work builds upon decades of research in causal inference and structure learning.

**Special Thanks:**
- Professor Nik Bear Brown for course instruction
- Causal inference research community
- Open-source library maintainers (causal-learn, pgmpy, networkx)

---

## 📄 License

This project is licensed under the MIT License - see the notebook for details.
```
MIT License
Copyright (c) 2026 Trimbkeshwar Jagtap
```

---

## 📧 Contact

**Trimbkeshwar Jagtap**  
MS Information Systems, Northeastern University  
Expected Graduation: December 2026  

For questions or collaboration: [Your Email]

---

## 🔗 Related Resources

- [causal-learn Documentation](https://causal-learn.readthedocs.io/)
- [Brady Neal's Causal Inference Course](https://www.bradyneal.com/causal-inference-course)
- [Judea Pearl's Causal AI Lab](http://bayes.cs.ucla.edu/jp_home.html)

---

**Last Updated:** February 2026