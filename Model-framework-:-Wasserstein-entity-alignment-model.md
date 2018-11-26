#### Natotion

- Knowledge Graphs: $\mathcal{G}=\{G_1,...,G_n\}$
- Embedding spaces: $\mathcal{S}=\{S_1,...,S_n\}$
- Wasserstein barycenter: $M$

#### Propose methods

##### A. Training process
1. Train knowledge embeddings space $\mathcal{S}$ of each knowledge graph $\mathcal{G}$ separately.

2. Take each embedding space as an empirical distribution over high-dimensional Euclidean space. 

3. Use neural networks to representation transformation matrix from individual network to barycenter (formal knowledge). Take entity embedding as input and output a distribution. Thus, there are n neural networks for n embedding spaces.

4. Put alignment entities list $(a_1, ..., a_k)$ into each neural network,  We can get k distributions and distance measure among them by Wasserstein loss function.  The loss can be used to minimizing the neural networks. Then the training process finish.

##### B. Prediction process

Firstly, we take query entity pairs as input to their corresponding neural works. Then, use Wasserstein distance to calculate distance between them and regard it as the socre to align two entities. 

