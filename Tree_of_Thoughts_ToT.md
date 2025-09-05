# Tree of Thoughts (ToT)

从人类认知学的角度，思考分为两种：

1. fast,automatic, unconscious mode（next token prediction）
2. slow, deliberate, conscious mode 

之前的研究：

problem solving = search through a tree

4 steps:

1. Thought decomposition: 

![image.png](images/image%2010.png)

1. Thought generator
    1. sample i.i.d. thoughts: 充分思考，随机生成，thoughts之间没有联系（如creative writing）
    2. propose sequential thoughts: 按照逻辑生成thoughts序列，thoughts之间有联系（如24点）
2. State evaluator
    1. value independently: 一个一个评估可行性，用于有固定结果要求的任务（24点）
    2. vote across: 选出最好的k个thoughts，用于开放性问题（creative writing）
3. Search algorithm
    1. BFS: 广度优先
    2. DFS: 深度优先

![image.png](images/image%2011.png)

thought sampling = planning

value feedback = decision making(using language model)

planning = reasoning + decision-making