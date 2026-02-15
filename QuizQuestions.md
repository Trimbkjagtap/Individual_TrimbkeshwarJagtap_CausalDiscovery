# Quiz Questions: Causal Discovery and Structure Learning

**Course:** INFO 7390 - Crash Course in Causality  
**Author:** Trimbkeshwar Jagtap 
**Total Questions:** 15  

---

## Question 1: Conceptual Understanding - DAG Basics

**Question:** What does the "A" in DAG stand for, and why is this property crucial for causal inference?

A) Accurate - because causal relationships must be precisely measured  
B) Acyclic - because no variable can cause itself through any path  
C) Asymmetric - because causation only flows in one direction  
D) Aggregated - because variables represent combined measurements  

**Correct Answer:** B

**Explanation:** "A" stands for Acyclic, meaning the graph contains no cycles (no variable can cause itself through any path). This is crucial because cycles like X → Y → X would create infinite causal regress and make causal reasoning impossible. In real-world temporal systems with feedback, we model them using time-indexed variables (e.g., X(t) → Y(t+1) → X(t+2)). Options A, C, and D are incorrect because "accurate," "asymmetric," and "aggregated" are not what DAG stands for, though causation does have directional properties.

---

## Question 2: Application - Causal Structures

**Question:** In a company, you observe that both "Employee Satisfaction" and "Productivity" are correlated. The true structure is: Salary → Employee Satisfaction AND Salary → Productivity. What causal structure is this?

A) Chain (Mediation)  
B) Fork (Common Cause)  
C) Collider (Common Effect)  
D) Independent Variables  

**Correct Answer:** B

**Explanation:** This is a Fork structure (common cause or confounding), where Salary is the common cause of both Employee Satisfaction and Productivity. In this structure, Satisfaction and Productivity are correlated not because one causes the other, but because they share a common cause (Salary). Option A (Chain) would be if Salary → Satisfaction → Productivity. Option C (Collider) would be if both caused Salary (Satisfaction → Salary ← Productivity). Option D is incorrect because the variables are not independent—they're correlated through their common cause.

---

## Question 3: Technical - d-Separation

**Question:** Given the structure X → Y ← Z, are X and Z d-separated given nothing (unconditionally)?

A) Yes, because they have no direct edge connecting them  
B) No, because they are both connected to Y  
C) Yes, because Y blocks the path between them  
D) No, because conditioning on Y would unblock the path  

**Correct Answer:** A

**Explanation:** X and Z ARE d-separated unconditionally because Y is a collider. In a collider structure (X → Y ← Z), X and Z are marginally independent (d-separated) when we don't condition on Y. However, if we condition on Y (or its descendants), X and Z become dependent (the path becomes unblocked). This is the counterintuitive property of colliders that makes them identifiable in causal discovery. Option B is incorrect because connection to Y doesn't make them dependent unless we condition on Y. Option C uses incorrect reasoning (Y doesn't "block" here—it's a collider). Option D describes what happens when we condition on Y, but the question asks about the unconditional case.

---

## Question 4: Conceptual - PC Algorithm

**Question:** The PC algorithm belongs to which category of causal discovery methods, and what is its core operation?

A) Score-based; optimizes BIC score  
B) Constraint-based; tests conditional independence  
C) Functional-based; exploits non-Gaussianity  
D) Optimization-based; minimizes prediction error  

**Correct Answer:** B

**Explanation:** The PC algorithm is a constraint-based method that uses conditional independence tests to discover causal structure. It starts with a complete graph and systematically removes edges between variables that are found to be conditionally independent given some subset of other variables, then orients edges using orientation rules (especially v-structures). Option A describes score-based methods like GES. Option C describes functional methods like LiNGAM. Option D describes general predictive modeling, not causal discovery.

---

## Question 5: Application - Sample Size

**Question:** You have 200 observations and 20 variables for causal discovery. According to best practices from the notebook, what is the assessment?

A) Excellent - n/p ratio over 100  
B) Good - meets n ≥ 10p² requirement  
C) Marginal - below recommended minimum  
D) Insufficient - need at least 1000 samples  

**Correct Answer:** C

**Explanation:** With n=200 and p=20, the n/p ratio is 10, and n = 200 is far below the recommended minimum of n ≥ 10p² = 10(20²) = 4,000. This falls into the "marginal" or "insufficient" category. While causal discovery might still be attempted, results would be unreliable with high risk of false positives and false negatives. Option A is incorrect (n/p = 10, not over 100). Option B is wrong because it doesn't meet the requirement. Option D states a specific number that's not the calculated minimum.

---

## Question 6: Technical - Missing Data

**Question:** In causal discovery, which type of missing data mechanism can be safely handled with listwise deletion without introducing bias?

A) MAR (Missing At Random)  
B) MNAR (Missing Not At Random)  
C) MCAR (Missing Completely At Random)  
D) All types can be safely deleted  

**Correct Answer:** C

**Explanation:** Only MCAR (Missing Completely At Random) can be safely handled with listwise deletion because the missingness is completely independent of both observed and unobserved data. With MAR (Missing At Random), deletion can introduce bias because missingness depends on observed variables. With MNAR (Missing Not At Random), deletion almost always introduces severe bias because missingness depends on the unobserved values themselves. Option D is incorrect because MAR and MNAR require more sophisticated handling like multiple imputation or modeling the missingness mechanism.

---

## Question 7: Conceptual - Markov Equivalence

**Question:** Why can't we distinguish between X → Y → Z and X ← Y → Z from observational data alone?

A) They have different conditional independencies  
B) They produce identical probability distributions  
C) One is acyclic and the other is cyclic  
D) They require different sample sizes  

**Correct Answer:** B

**Explanation:** These two structures are Markov equivalent because they entail the same set of conditional independencies and thus produce identical probability distributions over the observed variables. Both structures imply: (1) X and Z are marginally dependent, and (2) X ⊥ Z | Y. Without interventional data or additional assumptions (like time ordering or non-Gaussianity), we cannot distinguish them from observational data alone. Option A is incorrect because they have the SAME conditional independencies. Option C is wrong because both are acyclic. Option D is irrelevant to identifiability.

---

## Question 8: Application - Feature Selection

**Question:** In causal discovery, why is removing variables with low correlation to the outcome potentially dangerous?

A) It always increases computational time  
B) It may remove important confounders or mediators  
C) It violates the faithfulness assumption  
D) It makes the graph more dense  

**Correct Answer:** B

**Explanation:** Removing variables based solely on correlation with the outcome is dangerous in causal discovery because you might remove critical confounders (common causes) or mediators that are essential for recovering the true causal structure, even if they have weak direct correlation with the outcome. For example, a confounder might affect the outcome through multiple paths, or a mediator might have a weak effect but be part of a causal chain. This is a key difference between causal discovery and predictive modeling—in prediction, we can safely remove weakly predictive features, but in causal discovery, we must keep causally relevant variables. Options A, C, and D are incorrect explanations for why this is dangerous.

---

## Question 9: Technical - Collider Bias

**Question:** A university finds that among admitted students, SAT scores and athletic ability are negatively correlated, even though they're uncorrelated in the general population. What explains this?

A) Chain structure: SAT → Admission → Athletics  
B) Fork structure: Intelligence → SAT and Athletics  
C) Collider bias: SAT → Admission ← Athletics  
D) Measurement error in data collection  

**Correct Answer:** C

**Explanation:** This is a classic example of collider bias (also called Berkson's paradox or selection bias). Admission is a collider because both SAT scores and athletic ability can cause admission: SAT → Admission ← Athletics. In the general population, SAT and athletics are independent, but among admitted students (conditioning on the collider), they become negatively correlated—students admitted with lower SAT scores tend to have higher athletic ability and vice versa. Options A and B don't create this spurious negative correlation. Option D doesn't explain the systematic pattern observed.

---

## Question 10: Conceptual - Temporal Information

**Question:** In Example 2 (Marketing Attribution), temporal constraints improved causal discovery accuracy compared to Example 1 (Protein Signaling). Why?

A) Marketing has larger sample size  
B) Time ordering prevents backward causation  
C) Marketing variables are all binary  
D) Proteins have more measurement error  

**Correct Answer:** B

**Explanation:** Temporal constraints improved accuracy because time ordering provides strong prior knowledge that prevents backward causation (later events cannot cause earlier events). This dramatically reduces the search space and eliminates many spurious edges that non-temporal methods might include. In the marketing funnel, we know awareness (Week 1-2) cannot be caused by purchase (Week 6), which helps orient edges correctly. Options A and C are factually incorrect (marketing had smaller n and mixed types). Option D is not the primary factor—the key advantage was temporal information.

---

## Question 11: Application - Algorithm Selection

**Question:** You have n=10,000 observations, p=50 variables, continuous data, and want the fastest causal discovery method. Which should you choose?

A) PC Algorithm with exhaustive conditioning sets  
B) GES with Bayesian score  
C) NOTEARS-style continuous optimization  
D) FCI algorithm for latent confounders  

**Correct Answer:** C

**Explanation:** NOTEARS-style continuous optimization methods are fastest for large-scale problems because they treat structure learning as a continuous optimization problem that can leverage efficient gradient-based methods (L-BFGS) and scale to thousands of variables. PC algorithm (A) is slower due to many independence tests. GES (B) is medium speed with greedy search. FCI (D) is the slowest as it handles latent confounders with additional complexity. For p=50 with good sample size and no latent confounder concerns, NOTEARS-style is optimal for speed.

---

## Question 12: Technical - Faithfulness Assumption

**Question:** The faithfulness assumption states that:

A) All researchers must report their methods honestly  
B) All causal edges must have large effect sizes  
C) All conditional independencies in data reflect d-separations in the DAG  
D) All variables must be measured without error  

**Correct Answer:** C

**Explanation:** The faithfulness assumption (also called stability) states that every conditional independence relation in the probability distribution corresponds to a d-separation in the DAG structure—there are no "accidental" independencies due to perfect cancellation of effects. This assumption is critical for constraint-based methods like PC. Violations are rare (requiring exact parameter cancellations) but theoretically possible. Options A and B are not what faithfulness means. Option D describes a measurement assumption, not faithfulness.

---

## Question 13: Application - Business Impact

**Question:** In Example 2, the causal discovery analysis identified that Cart_Adds had 60%+ attribution to Purchase. What is the main business value of this finding?

A) Proves that cart optimization is the only important factor  
B) Enables data-driven budget allocation to high-ROI activities  
C) Shows that other marketing channels are worthless  
D) Eliminates the need for A/B testing  

**Correct Answer:** B

**Explanation:** The main business value is enabling data-driven budget allocation by identifying which channels and touchpoints have the highest causal impact on purchases (high ROI), allowing companies to optimize spending. Cart_Adds having high attribution means investing in cart experience optimization will likely yield strong returns. Option A is wrong because 60% attribution doesn't mean it's the "only" factor. Option C is incorrect because other channels feed the funnel (indirect effects). Option D is wrong because A/B testing is still valuable for validation and measuring specific interventions.

---

## Question 14: Technical - Ground Truth Validation

**Question:** In both examples, we had access to ground truth. In real-world applications without ground truth, which validation approach is most reliable?

A) Choose the method with highest BIC score  
B) Use consensus edges from multiple algorithms  
C) Select the sparsest graph discovered  
D) Trust the algorithm with fastest runtime  

**Correct Answer:** B

**Explanation:** When ground truth is unknown, the most reliable validation approach is using consensus across multiple algorithms—edges discovered by multiple independent methods (PC, GES, NOTEARS, etc.) are more likely to be true causal relationships than edges found by only one method. This ensemble approach reduces method-specific biases and false positives. Option A only validates within one score-based method. Option C is wrong because sparsest ≠ most accurate (true graph might be dense). Option D is completely unrelated to accuracy—speed ≠ correctness.

---

## Question 15: Conceptual - Causal vs Predictive ML

**Question:** What is the fundamental difference between causal discovery and traditional supervised machine learning?

A) Causal discovery requires no training data  
B) Causal discovery finds which variables cause which, not just predictions  
C) Supervised ML is always more accurate  
D) Causal discovery only works with binary outcomes  

**Correct Answer:** B

**Explanation:** The fundamental difference is the goal: causal discovery aims to uncover the underlying causal structure (which variables cause which), while supervised ML aims to find patterns that enable accurate prediction of outcomes. Causal discovery asks "what causes what?" while supervised ML asks "what predicts what?" This leads to different methods, different data requirements (causal discovery often needs larger samples), and different interpretations (causal effects vs predictive associations). Options A, C, and D are incorrect characterizations of either approach.

---

## Scoring Guide

- **13-15 correct:** Excellent understanding of causal discovery
- **10-12 correct:** Good grasp of concepts, review specific topics
- **7-9 correct:** Moderate understanding, revisit theory sections
- **Below 7:** Recommend reviewing the entire notebook

---

**End of Quiz Questions**