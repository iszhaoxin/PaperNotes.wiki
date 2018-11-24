[Learning with a Wasserstein Loss](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&ved=2ahUKEwjtsKWds-zeAhVHvrwKHfh9C6kQFjAAegQIARAB&url=https%3A%2F%2Farxiv.org%2Fabs%2F1506.05439&usg=AOvVaw0wHvrjcUhdnAhuZjZYqspg)

#### 1. What is the task tackled in this paper ? 

- Multiclass classification

#### 2. What is the research question in this paper ? 

- Output space in multiclass classification task also have some inherent structure, which can not be captured by usual loss metrics like softmax. 
- Note : the structure mentioned here is a relation between labels. For example, in imageNet, the different label have the relation between them which can be introduced in WordNet. 

#### 3. How to solve it/what is the approach of this paper ?

- Replace the final loss function with Wasserstein based on distribution but not a scalar .
- The prior knowledge of the label can be modeled by other method which is dependent on particular tasks. 