[Supervised Word Mover's Distance](https://papers.nips.cc/paper/6139-supervised-word-movers-distance.pdf)

#### 1. What is the task tackled in this paper ? 

- Text classification task based on document distances with an inherent metric. 

#### 2. What is the research question in this paper ? 

- The document metric used in previous works are known as Wasserstein, but it can only deal with the unsupervised task, **lack a mechanism to incorporate supervision** when available. 

#### 3. How to solve it/what is the approach of this paper ?

- Use the two linear transformations to represent the difference when classifying different labels. 
  - One is used to transform word embedding, which word meaning in different classification tasks is different. 
  - The other one is beside the intuition that different classification tasks and data sets may value words differently. 
