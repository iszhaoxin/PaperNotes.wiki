[Gaussian Word Embedding with a Wasserstein Distance Loss](https://arxiv.org/abs/1808.07016)

#### 1. What is the task tackled in this paper ? 

- Word embedding with distribution. 

#### 2. What is the research question in this paper ? 

- Previous work about word embedding with Gaussian distribution takes KL-distance as loss function. 
- The shortcoming of taking KL-distance as distance measure function:
  - KL divergence is ill-defined for two very similar distributions, which is asymmetric. 
  - It is not sensitive to the distance between two distant distributions

#### 3. How to solve it/what is the approach of this paper ?

- Introduce Wasserstein as Distance loss when taking co-occurrence into account, which can fill the gap by KL-distance. 
- Not only the problem of distance measure but also in order to incorporate more information, this research uses the external information from ConceptNet. 
- Because relation in ConceptNet like "IsA" is asymmetric, so it model relations in ConceptNet with KL-distance. 



