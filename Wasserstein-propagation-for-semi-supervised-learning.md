[Wasserstein propagation for semi-supervised learning](https://dl.acm.org/citation.cfm?id=3044841)

#### 1. What is the task tackled in this paper? 

- Graph-based semi-supervised learning
- For instance, traffic density prediction on a traffic network, which take histograms over the 24-hour cycle on each crossing as the target. 

#### 2. What is the research question in this paper? 

- The previous work uses KL-distance as the metric cannot capture intersections between histogram bins.
- The previous work uses tensor-product to modify the underlying graph loses probabilistic structure and tends to oversmooth. 

#### 3. How to solve it/what is the approach of this paper?

- Employ the **two-Wasserstein distance** between distributions to construct a regularizer measuring the “smoothness” of an assignment of a probability distribution to each graph node.