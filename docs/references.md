# Academic References

This bibliography compiles the primary dataset publications, foundational Social Network Analysis (SNA) and graph-algorithm literature, and core computational libraries underlying this project.

---

## 1. Enron Email Corpus & Organizational Studies

1. **Klimt, B., & Yang, Y. (2004).** *The Enron Corpus: A New Dataset for Email Classification Research.* In Machine Learning: ECML 2004 (Lecture Notes in Computer Science, Vol. 3201, pp. 217–226). Springer. DOI: [10.1007/978-3-540-30115-8_22](https://doi.org/10.1007/978-3-540-30115-8_22)
2. **Cohen, W. W. (2015).** *Enron Email Dataset (May 7, 2015 release: `enron_mail_20150507.tar.gz`).* Carnegie Mellon University. Available at: [https://www.cs.cmu.edu/~enron/](https://www.cs.cmu.edu/~enron/)
3. **Shetty, J., & Adibi, J. (2004).** *The Enron Email Dataset Database Schema and Brief Statistical Report.* Information Sciences Institute Technical Report, University of Southern California.
4. **Diesner, J., Frantz, T. L., & Carley, K. M. (2005).** *Communication Networks from the Enron Email Corpus "It's Always About the People. Enron is no Different".* Computational & Mathematical Organization Theory, 11(3), 201–228. DOI: [10.1007/s10588-005-5377-0](https://doi.org/10.1007/s10588-005-5377-0)
5. **Chapanond, A., Krishnamoorthy, M. S., & Yener, B. (2005).** *Graph Theoretic and Spectral Analysis of Enron Email Data.* Computational & Mathematical Organization Theory, 11(3), 265–281. DOI: [10.1007/s10588-005-5381-4](https://doi.org/10.1007/s10588-005-5381-4)

---

## 2. Graph Theory, Centrality & Structural Similarity

6. **Freeman, L. C. (1977).** *A Set of Measures of Centrality Based on Betweenness.* Sociometry, 40(1), 35–41. DOI: [10.2307/3033543](https://doi.org/10.2307/3033543)
7. **Brandes, U. (2001).** *A Faster Algorithm for Betweenness Centrality.* Journal of Mathematical Sociology, 25(2), 163–177. DOI: [10.1080/0022250X.2001.9990249](https://doi.org/10.1080/0022250X.2001.9990249) *(Underlying $O(|V||E|)$ unweighted shortest-path algorithm implemented by NetworkX.)*
8. **Everett, M. G., & Borgatti, S. P. (1999).** *The Centrality of Groups and Classes.* Journal of Mathematical Sociology, 23(3), 181–201. DOI: [10.1080/0022250X.1999.9990219](https://doi.org/10.1080/0022250X.1999.9990219) *(Theoretical foundation for generalizing centrality from individuals to subgroups, relevant to Q2.2.)*
9. **Jeh, G., & Widom, J. (2002).** *SimRank: A Measure of Structural-Context Similarity.* In Proceedings of the Eighth ACM SIGKDD International Conference on Knowledge Discovery and Data Mining (KDD '02, pp. 538–543). ACM. DOI: [10.1145/775047.775126](https://doi.org/10.1145/775047.775126)
10. **Newman, M. E. J. (2010).** *Networks: An Introduction.* Oxford University Press. ISBN: 978-0-19-920665-0.
11. **Agrawal, R., & Srikant, R. (1994).** *Fast Algorithms for Mining Association Rules.* In Proceedings of the 20th International Conference on Very Large Data Bases (VLDB '94, pp. 487–499). *(Conceptual precursor to the bottom-up pair-to-triad candidate generation used in Q1.4.)*

---

## 3. Computational & Software Ecosystem

12. **Hagberg, A. A., Schult, D. A., & Swart, P. J. (2008).** *Exploring Network Structure, Dynamics, and Function using NetworkX.* In Proceedings of the 7th Python in Science Conference (SciPy 2008, pp. 11–15).
13. **McKinney, W. (2010).** *Data Structures for Statistical Computing in Python.* In Proceedings of the 9th Python in Science Conference (SciPy 2010, pp. 56–61). *(Pandas.)*
14. **Harris, C. R., et al. (2020).** *Array Programming with NumPy.* Nature, 585, 357–362. DOI: [10.1038/s41586-020-2649-2](https://doi.org/10.1038/s41586-020-2649-2)
15. **Hunter, J. D. (2007).** *Matplotlib: A 2D Graphics Environment.* Computing in Science & Engineering, 9(3), 90–95. DOI: [10.1109/MCSE.2007.55](https://doi.org/10.1109/MCSE.2007.55)
16. **Waskom, M. L. (2021).** *seaborn: Statistical Data Visualization.* Journal of Open Source Software, 6(60), 3021. DOI: [10.21105/joss.03021](https://doi.org/10.21105/joss.03021)

---

*Previous: [Reproducibility, Code Audit & Limitations](reproducibility_and_limitations.md) | Back to [Documentation Index](index.md)*
