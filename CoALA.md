# CoALA

**Background**

Production Systems: a sets of rules

formulas(string) → conclusions (using rules) : procedure of production

control flow: determine which rules are used → algorithm

algorithm is code (consists of control flows), string is input/output

rules = preconditions + actions

**Soar Architecture - mimic human cognition**

将production rules存储在long-term memory中，根据与working memory的匹配程度获取，从而改变memory

1. Memory
    1. working memory: recent perceptual input, goals, result of reasoning
    2. long-term memory
        1. procedural: the production system itself (the sets of rules)
        2. semantic: facts about the world
        3. episodic: agent’s past behavior
2. Grounding
    
    sensors stream perceptual input into working memory
    
3. Decision making
    
    A decision loop: check preconditions against working memory, choose the best action, execute
    
    ![image.png](images/image%2012.png)
    
4. Learning
    1. facts, experiences: written to semantic/episodic memory, can be retrieved back into working memory
    2. use RL to modify weights of production rules
    3. write new productions into procedural memory

![image.png](images/image%2013.png)

two challenges of soar:

1. limited to domain described by logical predicates
2. require many pre-specified rules

how LLM meets these challenge?

1. they can operate over arbitrary text
2. they learn a distribution over productions via pre-training

**Connection between Language Model and Production System**

Language Model: probabilistic production system, from prompt to continuations

input string → distribution (prioritization of production, a simple control flow)

prompt engineering as control flow → control the output (higher quality)

变化历程：首先我们拥有了一种production技术，有input和output。于是，我们试图用control flow控制他的行为，使其变成一个能产生高质量结果，处理具体问题的机器。而当这个机器不断变得复杂时，我们需要对它进行框架的设计，而人们发现这种框架可以从人类的认知架构中类比，于是按照人类认知模拟创造了Cognitive Architecture。

**CoALA**

Agent = memory + action + decision-making

1. information storage: working and long-term memories
2. action space: internal and external actions
3. decision-making procedure: an interactive loop with planning and execution

external action: interact with external environments through grounding

internal action: interact with internal memories

1. retrieval: read from long-term memory
2. reasoning: update short-term working memory with LLM
3. learning: write to long-term memory

![image.png](images/image%2014.png)

The decision making procedure is the main loop of the agent 

In each cycle, the agent use reasoning and retrieval actions to plan (through proposal-evaluation-selection loop), and finally select a grouding or learning action (execution; affect environment or long-term memory)

memory和action space只是agent的核心组件，decision-making才是agent的真正运行逻辑（main function）

decision-making是plan and execute的结构，其是ReAct范式的完善形式，具体差异在于，planning的部分遵循proposal-evaluation-selection的循环，而ReAct只有proposal的过程

整个decision-making的过程就是通过actions和memory/environment进行交互，其中grounding和外部环境交互，其他三个和内部memory交互，而grounding和learning在execute过程中进行，因为他们改变了environment/memory，reasoning和retrieval在plan过程中进行，执行pes循环

![image.png](images/image%2015.png)

Q: LLM和stm是分开的吗？LLM也算一个组件吗？reasoning = interact with LLM = updating stm = 输入stm返回新的stm？

** LM本身是stateless的，他仅仅是一个machine/function，输入text输出text

1. Memory
    1. Working Memory - a data structure
        
        the central hub connecting different components of a language agent
        
        perceptual inputs, active knowledge (by reasoning and retrieval), previous information
        
        LLM input: synthesized from working memory (eg. prompt template + variables)
        
        LLM output: parsed back into variables, back to working memory
        
    2. Long-term Memory
        1. Episodic Memory
            
            store experience from earlier decision cycles
            
            can be retrieved into and written from working memory
            
        2. Semantic Memory
            
            store knowledge about the world and agent itself
            
        3. Procedural Memory
            
            implicit: knowledge stored in LLM weights
            
            explicit: knowledge written in the agent code
            
            1. procedures that implement actions
            2. procedures that implement decision making
            
            must be initialized by the designer
            

1. Grounding Actions
    
    execute external actions and process environmental feedback into working memory as text
    
    1. Physical Environment
    2. Dialogue with humans or other agents
        
        agents: social simulation/debate/improved safety/collabrative task solving
        
    3. Digital Environments
        
        games/ websites/ APIs/ general code execution
        
        tools: special single-use digital environments
        

1.  Retrieval Actions
    
    reads information from long-term memories into working memory
    
    1. Voyager
        
        loads code-based skills from a skill library via dense retrieval to interact with the Minecraft world – effectively retrieving grounding procedures from a procedural memory
        
    2. Generative Agents
        
        retrieves relevant events from episodic memory via a combination of recency (rule-based), importance (reasoning-based), and relevance (embedding-based) scores
        
    3. DocPrompting
        
        proposes to leverage library documents to assist code generation, which can be seen as retrieving knowledge from semantic memory
        

1. Reasoning Actions
    
    reads from and writes to working memory
    
    summarize and distill insights about recent observation, trajectory, and information retrieved from long-term memory
    
    support learning or decision making
    

1. Learning Actions
    
    writing information to long-term memory
    
    1. Updating episodic memory with **experience**
        
        retrieved later as base for reasoning and decision-making
        
    2. Updating semantic memory with **knowledge**
    3. Updating LLM parameters (procedural memory)
        
        Fine-tuning: supervised or imitation learning, reinforcement learning from environment feedback/human feedback/AI feedback
        
    4. Updating agent code (procedural memory)
        
        我认为这里的agent code（agent的rule）包含两部分：
        
        1. 可执行的代码（各种tools）→ grounding
        2. prompt template → reasoning
        
        Q: agent code 有必要存放在一个database中吗，还是有一个文件夹就够了，可以简化retrieve的过程 A: 视情况而定
        
        1. Updating reasoning
        2. Updating grounding
        3. Updating retrieval
        4. Updating learning or decision-making

1. Decision Making
    
    choose the action to apply — main agent program
    
    planning + ececution
    
    1. Planning Stage
        
        flexibly reason and retrieve → propose, evaluate, select
        
        the sub-stages can interleave or iterate
        
        1. Proposal
            
            use reasoning and optionally retreival to sample one/more
            
        2. Evaluation
            
            different ways to select one (simulate)
            
        3. Selection
    2. Execution State
        
        execute relevant agent code to ground/learn
        

![image.png](images/image%2016.png)

**Actionable Insights**

1. Modular agents: thinking beyond monoliths
    
    agents should be structured and modular
    
    LLMs vs. code in agent design: using code sparingly to implement generic algorithms that complement LLM limitations
    
2. Agent design: thinking beyond simple reasoning
    
    Example: a personalized retail assistant
    
    helps users find relevant items based on their queries and purchasing history
    
    1. External actions: 
        1. receive user query
        2. return search results
    2. Memories:
        1. Semantic Memory: the set of items for sale
        2. Episodic Memory: prebious purchases and interactions
        3. Procedural Memory: get_user_history and query_item
        4. Working Memory: previous interactions, retrieved information, reasoning results
    3. Internal actions: 
        1. Reasoning
        2. Retrieval: all 3 memory
        3. Learning: write to episodic memory with new interactions
    4. Decision Making:
        
        Selection: 在交互期间不进行learning，因此只有一个主动action：return search results
        
        Proposal: 强制先retrieve episodic memory，之后进行reasoning + retrieving semantic memory给出几个results，再进行评估，通过则执行return操作，不通过则返回再次reason，retrieve
        
3. Structured reasoning: thinking beyond prompt engineering
    - prompt framework (eg. LangChain, LlamaIndex): define high-level sequences of reasoning steps
    - structural output parsing solutions (eg. Guidance)
    - ** define good working memory modules is important
    
4. Long-term memory: thinking beyond retrieval augmentation
    - Example: Coding Agent
        
        endowed with semantic programming knowledge in the form of manuals and textbooks
        
        generate own episodic, semantic, procedural memory
        
    - interleaving retrieval and reasoning

1. Learning: thinking beyond in-context learning or finetuning
    - Meta-learning by modifying agent code
    - fine-tuning smaller models for specific reasoning sub-tasks
    - deleting unneeded memory items for unlearning

1. Action space: thinking beyond external tools or actions
    - Tradeoff: action space vs. decision making complexities
    - Safety: eg. rm bash command

1. Decision making: thinking beyond action generation
    - languaged-based reasoning + writing and executing simulation code to evaluate
    - Extending deliberative reasoning to real-world settings
    - mechanisms to estimate the utility of planning
        
        Amortization, routing among several decision sub-procedures, updates to the decision-making procedure
        

**LLMs vs VLMs: should reasoning be language-only or multimodal?** 

- **两种方法:**
    - **模块化方法 (Modular Approach):** 使用一个纯LLM作为推理核心。当需要处理图像等非文本信息时，先用一个独立的“图像描述”模型将图像转换成文本，再喂给LLM。
    - **集成化方法 (Integrated Approach):** 直接使用一个VLM作为推理核心。这个模型可以原生、直接地“看”到图像和文本，并在同一个表征空间里进行推理。
- **利弊分析:**
    - **集成化方法的优点:** 更像人类（能直接“看”到网页，而不是读HTML代码），避免了“图像转文字”过程中的信息损失。
    - **集成化方法的缺点:** tightly couples the reasoning and planning process to the model’s input modalities.（将推理和规划过程与模型的输入模态紧密耦合）。这意味着智能体更“专一化”，难以更新和适应新的领域或模态。

**Internal vs. external: what is the boundary between an agent and its environment?**

- **作者提出的判断标准: 可控性 (Controllability) 和 耦合性 (Coupling)。**
    - **可控性:** 如果某个东西是智能体可以完全控制、不被外界干扰的，那它就是**内部的**（比如一个只能由智能体自己写入的离线维基百科副本）。反之，如果它可能被别人修改（如在线维基百科），那它就是**外部的**。
    - **耦合性:** 如果智能体的几个部分（如提议和评估提示）是为彼此专门设计的、相互依赖的，那么它们是紧密耦合的，最好被看作是**同一个智能体**的组件。反之，如果它们可以独立发挥作用，那么多智能体的视角可能更合适。

**Physical vs. digital: what differences beget attention?**

- **核心差异:** 动物在物理世界里“只有一条命”，但数字环境通常允许**重置 (resets)** 和 **并行试验 (parallel trials)**。
- **对智能体设计的影响:**
    - 数字智能体可以更**大胆地探索**（比如一次性打开一百万个网页）。
    - 它们可以**自我克隆**，并行解决任务（比如派一百万个Web Agent去探索不同的网页路径）。
    - 这些特性可能会导致未来数字智能体的决策过程，与当前受人类认知（一次只能活一次）启发的决策过程**截然不同**。

**Learning vs. acting: how should agents continuously and autonomously learn?**

- **CoALA框架的观点:** 学习（Learning）和接地行动（Grounding）一样，都是决策循环产生的一个**结果行动**。智能体是有意识地**选择**将信息存入长期记忆。
- **与大多数智能体的对比:** 大多数智能体只是设定一个固定的学习计划（比如每完成一个任务就记录一次），决策过程只用来选择外部行动。
- **与生物的对比:** 生物没有这种奢侈。它们必须在生命中**权衡**学习和外部行动，**选择**何时学、学什么。
- **结论:** 更灵活的语言智能体应该遵循类似的设计，将学习与外部行动同等对待。在决策时，"学习"可以作为众多候选行动之一被提议，让智能体可以选择在“合适的时机”进行学习。

**GPT-4 vs GPT-N: how would agent design change with more powerful LLMs?**

- **历史回顾:** GPT-2需要配合强化学习；GPT-3解锁了灵活的推理；GPT-4才开始支持可靠的自我评估和自我修正。
- **未来的可能性 (思想实验):**
    - **GPT-N:** 也许未来的LLM可以在其超长的上下文中“模拟”出所有的记忆、接地、学习和决策过程，不再需要外部的CoALA代码框架。
    - **GPT-N+1:** 也许更强大的模型甚至不需要在上下文中进行显式的推理，而是可以直接在其神经网络内部“隐式地”模拟这一切，直接生成下一步行动。
- **对CoALA框架的影响:**
    - 即使在这些极端情况下，CoALA仍然可以作为一个**概念性指南**，帮助我们发现和解释LLM内部那些隐式的“电路”。
    - 在可预见的未来，LLM的进步可能会改变CoALA各组件的**相对重要性**。例如，更长的上下文窗口会降低长期记忆的重要性；更强的推理能力会使得更长远的规划成为可能。
- **结论:** LLM和智能体设计应该像芯片和计算机架构一样，走上一条**共同进化、相互促进**的道路。