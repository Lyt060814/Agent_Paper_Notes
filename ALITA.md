# ALITA

ALITA: GENERALIST AGENT ENABLING SCALABLE AGENTIC REASONING WITH MINIMAL PREDEFINITION AND MAXIMAL SELF-EVOLUTION

minimal predefinition and maximal self-evolution

limitations: 

1. impossible to predifine all the tools
2. limited creativity and flexibility
3. mismatch: interfaces not compatible with agent

Minimal predifinition: a minimal set of core capabilities

Maximal Self-Evolution: autonomously create, refine, reuse external capabilities

Simple core capability: web agent + small set of modules enable self-directed capability extension

** Model Context Protocols (MCPs): how different systems provide context to LLMs

![image.png](images/image%2021.png)

## Method

![image.png](images/image%2022.png)

1. plan task-specific tools through brainstorming
2. use Web Agent to search for open-source libs
3. generate new tools 
4. configure environments to enhance capabilities
5. self-improve with feedback issues
6. encapsulated as MCP servers

1. **Manager Agent**
    
    MCP Brainstorming + ScriptGeneratingTool + CodeRunningTool
    

1. **Web Agent**
    - SimpleTextBrowser as its web interface
    - page-level control tools: VisitTool, PageUpTool, and PageDownTool
    - GoogleSearchTool for open web search
    - GithubSearchTool to identify reusable open-source tools

1. **MCP Creation**
    1. MCP Brainstorming
        - accurate self-assessment of the agent’s capabilities
        - reference for tool generation
    2. ScriptGeneratingTool
        - receive subtask descriptions from manager agent and Github links by Web Agent(information README.md, code) to generate tool script
        - generate environment script and cleaning script
    3. CodeRunningTool
        - execute the generated code
        - create reusable MCP if valid tools
        - error inspection and subsequent code regeneration to refine
    4. Environment Management
        - TextInspectorTool: parse READ.md, requirements.txt, shell scripts
        - create a new Conda environment and install dependencies
        - initialized locally in parallel
        - automated recovery procedure for env init failure

![image.png](images/image%2023.png)