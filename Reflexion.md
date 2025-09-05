# Reflexion

Large
language model use traditional reinforcement learning to learn.
(trial-and-error)

Agent:
LLM to interact with external environment (goal driven).

ReAct: a
basic agent paradigm.

reflect on task
feedback signals, then maintain their own reflective text in an episodic memory
buffer

reflexion: trial,
error, and self-reflection

给定一个task，用react的形式解决问题，然后进行评估（外界的反馈或自己评估），再用自然语言总结写反思，把这段反思加进context，下一次就不会犯相同的错误

重点：feedback的形式，找问题写反思的能力

trajectory: sequence
of state, action, observation

完整的interaction路径

actor: ReAct or CoT,
action + observation

evaluator: give
feedback, different reward function for different type of task

self-reflection:
generate verbal reflection, given reward signal, current trajectory, and
memory(experience).

memory = context

short-term:
trajectory history

long-term: verbal
reflections

评价：初现端倪，初具人形

![image.png](images/image%201.png)