# AI

## Why?

In contrast to AI-systems before around ten years ago, modern AI systems like LLMs (Large Language Models) allow to use AI not only to solve specific problems, but also to be included in the process of generating a method to solve those.
For example, we may use LLMs to generate code or, in case of agentic-AI, LLMs may be used to generate commands to be executed by agents to perform some tasks.

This chapter is mostly concerned with such modern systems and does not concern machine learning or AI in general.

Agentic-AI systems and code generators seem to produce results in very short time.
The reason here is, that they are quite fast in generting output and apparently solving the problem without much effort.
It is very tempting, to consider those systems as a reliable alternative to existing development schemes.
Due to the nature of the generation of the output, the quality is not necessary on par with traditionally developed systems.
Hence, the following guidelines must be considered when using those systems.


## Guidelines

* Most modern AI tools are cloud based.  Hence, prompts and context (e.g. source code or documents) are processed on external systems.  Be aware, if the tools are allowed to be used in your context.
* Avoid AI tools if confidential, patented, or business-critical code could be leaked, 3rd-party licenses prevent usage, or sensitive data like keys are included.
* When using a version control system, version history may also be leaked to AI tools.  Check the history for confidential data.
* Keep sensitive and confidential data separate from documents and code that should be processed with AI tools.
* Always review output from AI tools. The output is not necessarily correct (commonly known as hallucinations). Also be aware, that the output of AIs for the same prompt may change from time to time.
* Output of AI tools may contain illegal text phrases (e.g. hate speech).
* Sometimes AI tools replicate without modification existing texts or code. You may not be allowed to use such an output in your jurisdiction.


## Chapters

This topic is divided in the following chapters:

* **Developing AI-Agents:** TBD
* **Tools:** TBD
* TBD

## TL;DR

TODO
