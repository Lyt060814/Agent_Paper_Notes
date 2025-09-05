# Voyager(Procedural Memory)

Voyager(procedural memory)
VOYAGER consists of three key components: an automatic curriculum for open-ended exploration, a skill library for increasingly complex behaviors, and an iterative prompting mechanism that uses code as action space.

1. Automatic Curriculum: propose suitable tasks based on its current skill level and world state(在已有的skill和当前环境的条件下，思考可以做出什么新东西)
2. Iterative Prompting Mechanism: （类似于reflexion的paradigm）生成代码(actor) --->获取feedback(environment feedback, execution errors) --->self-verification --->improve program
3. Skill Library: storing and retrieving complex behaviors, 当program通过self-verification则commit mastered skills to memory

feedbacks: Environment feedback, Execution errors, and Self-verification for checking task success

![image.png](images/image%202.png)

skill library: key(vector database) + value(code) --> procedural memory

text-embedding-ada-002 API for text embedding.

![image.png](images/image%203.png)

Code generation:
1)Guidelines for code generation
2)retrieved relevant skills from memory
3)The generated code from the last round, environment feedback, execution errors, and critique
4)The agent’s current state, including inventory, equipment, nearby blocks and entities, biome, time, health and hunger bars, and position
*Chain-of-thought prompting to do reasoning before code generation

Algorithm:

![image.png](images/image%204.png)

Multimodal Feedback from Humans:
VOYAGER has the potential to be augmented by multimodal perception models to achieve more impressive tasks.