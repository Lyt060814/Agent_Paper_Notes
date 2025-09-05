# ScienceBoard

SCIENCEBOARD: Evaluating Multimodal Autonomous Agents in Realistic Scientific Workflows

1. a realistic, multi-domain environment featuring dynamic and visually rich scientific workflows with integrated professional software, where agents can autonomously interact via different interfaces to accelerate complex research tasks and experiments
2. a challenging benchmark of 169 high-quality, rigorously validated real-world tasks curated by humans, spanning scientific-discovery workflows in domains such as biochemistry, astronomy, and geoinformatics

Computer-using agent: operate through GUI and CLI interfaces

相比于传统的应用于swe和web navigation的CUA, 更加要求demonstrate domain understanding, precise control, and multi-step reasoning

simulate human scientists operating complex tools

一个集成多个专业科学软件的ecosystem+评估piplines，支持CLI和GUI

169tasks，模拟人类科学家的日常工作

科学软件的特点：复杂的io格式

**ScienceBoard Environment**

real-world science software: manipulated through GUI and CLI

interface: developed based on Ubuntu virtual machine

![image.png](images/image%2017.png)

Observation: 

textual: a11ytree, generate structural textual representations of screenshots

（将树状结构线性化）

visual: screenshots

Goal: natural language, decomposed into sequence of actions

Unified Action Space

CLI: system-level commands in terminal and app-specific CLI or scripting mechanisms

 **Scientific Discovery Evaluation Framework**

(1) simulate scenarios where scientific software is used to solve domain-specific problems 

(2) enable agents to interact with the environment through diverse observations 

(3) ensure that agent behaviors can be rigorously evaluated

![image.png](images/image%2018.png)

1. Scientific Software Installation and Adaptation

inject a lightweight server that launches alongside the application’s main UI process to expose internal states via HTTP requests → 查询内部状态以评估

如果无法使用RESTful APIs进行远程控制，则修改源码，使得UI和内部状态都暴露出来

partial state control： initialize with specific configurations

1. Agent Interactions with the Environment

process actions and return updated states

1. Evaluation Pipeline

fine-grained evaluation based on both the correctness of key I/O during the workflow and the final state of the VM

**ScienceBoard Benchmark**

software selection: representativeness, open-source availability, a11ytree compatibility, and no requirement for user authentication

1. **生物化学（ChimeraX）**
    - 操作分子结构，理解空间构象和注释；
    - 评估 agent 的结构建模与生物分子分析能力。
2. **代数计算（KAlgebra）**
    - 执行代数表达式、绘图、符号计算；
    - 测试 agent 的数学推理与可视化理解能力。
3. **定理证明（Lean）**
    - 执行形式逻辑和自动定理证明（ATP）；
    - 评估 agent 的逻辑严密性与形式推理能力。
4. **地理信息系统（GrassGIS）**
    - 处理地理空间数据，执行水文和生态建模；
    - 测试 agent 对时空数据和地形分析的理解能力。
5. **天文学（Celestia）**
    - 模拟天文场景，追踪天体与轨道事件；
    - 评估 agent 的时空感知与宇宙知识。
6. **科研写作（TeXstudio）**
    - 撰写结构化摘要、生成图表与正式报告；
    - 测试 agent 是否能总结实验结果并形成连贯文本。
- documentation tasks are integrated with other domains to support cross-application workflows

**Task Annotation Pipeline**

![image.png](images/image%2019.png)

Configuration Function Writing: initialize the software and provide specific contexts

write a set of functions for each software to modify the VM status, along with general configuration functions (download required files)

Evaluation Function Writing and Validation:

Annotators retrieve the task state from the VM and assess it based on criteria such as I/O matching and predefined ranges

Cross-validaton: each task executed by two randomly selected annotators on separate VMs

**Task Statistics**

![image.png](images/image%2020.png)

## Experiments

1. **Experienmental Settings**

Backbones: 

- proprietary models
- open-source models
- GUI action models

Observation Space

- Screenshots
- a11ytree
- Screenshots + a11ytree
- Set-of-Marks: partition an image into marked regions (visual prompting method)

## Code

三部分：agent，Task处理，VM

**VM**

- utils.py: 处理和解析虚拟机的UI信息
    1. 将复杂的 UI 结构（XML 格式）转换成简洁的文本列表
    2. 将 UI 元素的位置信息与屏幕截图结合
- vmanager.py: 控制虚拟机的统一接口
    1. desktop-env: 实现获取截图，a11y tree，执行代码等功能
    2. vmrun：对虚拟机本身的管理，如创建快照
    3. http通信：在虚拟机内部进行文件读写操作

manager执行：向server发送请求

1. Tester读取json生成Task实例
2. Task读取initialize，执行init（）
3. 反复调用_step()
4. 读取evaluate, 调用eval方法

manager部分：参考OSWorld

两种模式：

RAW：在我自己的电脑上操作，需要自己下载软件，无法使用GUI，只有Lean一个软件，agent输出json of Lean REPL，禁止使用bash command与终端交互

VM：在虚拟机上操作，4种observations，无法使用命令行工具与虚拟机终端交互（只有init阶段可以与终端交互，在predict阶段只能通过点击终端按钮，输入bash command与终端交互），只能输出pyautogui代码，只有Lean需要在软件中输入代码，但输入过程也是通过pyautogui.typewrite()

### 的确有screenshot和a11y_tree两种obs类型，但并没有GUI和CLI两种交互模式！

在VM模式中，agent只有唯一的输出格式：pyautogui

[System Prompt](System%20Prompt%20233b75451d4f80b0b18ed92f08ed149b.md)

只有Lean有CLI的交互模式，但只限于在本地电脑上