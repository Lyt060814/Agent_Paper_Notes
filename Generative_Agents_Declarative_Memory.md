# Generative Agents(declarative memory)

Generative Agents(declarative memory)
input: current env, past experiences
output: behavior

core challenge: ensure the most relevant pieces of memory are retrieved and synthesized

architecture: momery, planning, and reflection
memory stream(database) -->retrieve --> plan and react
                      |---->synthesize/reflect --> heigher level memory

![image.png](images/image%205.png)

Memory Stream: observation + reflection + plan

Retrieval Function: linear combination of recency, importance, and relevance

importance can be evaluated by language model

relevance: the cosine similarity between the memory's embedding vector and the query memory's
embedding vector.

Prompt of Importance:

![image.png](images/image%206.png)

Reflection - a secondary type of memory（感觉不够完善）
condition: the sum of the importance scores for the latest events exceeds a threshold(重要性高的事才有反思的必要，像起床刷牙这些低重要性的事情没有必要进行反思；重要的事情多起来才需要反思，如果只有很少的重要的事那只会产生幻想而非反思)
implementation: 让language model根据近100条记录生成high-level question，再将他们作为query进行retrieval, 获得最相关的几条records，再prompt生成提取见解，作为reflection存入memory stream
Tree of Reflection

![image.png](images/image%207.png)

Action paradigm(not ReAct, not CoT)
生成plan，实时记录observation，决定是否需要react，需要则重新生成后续plan，不需要则维持原plan

Planning(top-down)
plan-stored in memory stream(can be changed)
initial plan: prompt (description + previous days)
--->recursively decompose(eg. 5h -->1h -->10min)

Prompt of plan:

![image.png](images/image%208.png)

Reacting
prompt: summary description(status + observation + context from memory)
context summary: retrieved using relationship + action status
If decided: react, regenerate plan ; if reaction indicates interaction, generate dialogue
{
dialogue between A and B
generate first utterance(A) by prompting(same as before)
--->B want to react by prompting(same as before + dialoge history)--->......(until one decides to end the dialogue)
}
Prompt of Reacting:

![image.png](images/image%209.png)

Evaluation

Controlled Evaluation: 聚焦个体
Interview: maintaining self-knowledge, retrieving memory, generating plans, reacting, and reflecting

End-to-End Evaluation: 聚焦群体
让25个代理在Smallville中连续运行两天，评估群体行为的-emergent特性和长期稳定性
Measurement: information diffusion, relationship formation, and agent coordination