#### 1. What is the task tackled in this paper? 

- entity alignment

#### 2. What is the research question in this paper? 

- Previous work can only use the alignment information of two-graphs,  cannot make full use of multi-graphs(>2). 

- High cost when aligning between N graphs in previous work, in which order is O(N!). 

#### 3. How to solve it/what is the approach of this paper?

- Use relational inference model to train embeddings of N knowledge graphs. Each of them can be regarded as an empirical distribution on its own probability space. 

- Calculate barycenter of the N empirical distributions with the supervision information by seed alignment entities.

- Predict alignment entities based on transformation cost between target KGs and  barycenter. 

#### 4.  Summary & Questions

##### 1) Summary

- It's a pipeline model, because alignment loss is independent of relational inference loss. 

- I think using the first motivation(in section2) as the motivation is better than high computation cost.

##### 2) Questions

- How to alignment entities between one knowledge embedding space and barycenter?  -> I will try to design a plan to solve this question before the end of today. 

- **Just an opinion:** I think it may be unsatisfactory using Wasserstein distance as alignment loss function. Because it has no constraint on embedding space. 

-  Anyway, The next step is to do an experiment to verify the effect. 
