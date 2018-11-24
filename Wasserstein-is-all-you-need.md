[Wasserstein is all you need](https://arxiv.org/abs/1808.09663v1?utm_campaign=Deep%20Learning%20Weekly&utm_medium=email&utm_source=Revue%20newsletter)

#### 1. What is the task tackled in this paper ? 

- The representation method of unsupervised learning, which is focus on **co-occurrence information** of the entities and their context. 

#### 2. What is the research question in this paper ? 

- Point-wise embedding alone is lack of capacity to represent inherent uncertainty and polysemy in entity representation. 

#### 3. How to solve it/what is the approach of this paper ?

- Use histogram (or probability distribution) over embedding can capture more of this information.  Concretely, word representations take both of distribution and point-wise embeddings into account, and as a result, it appears to be a distribution finally. 
- The metric of distance between two-word embeddings (distributions) is Wasserstein. 



