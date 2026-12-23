<sub>Generative AI-Assisted Embedded Firmware Development: Opportunities, Challenges, and Validation</sub>

<p align="center">

[Contents](README.md) &nbsp;|&nbsp; [2 Generative Artificial Intelligence: Architectural Paradigm Shift →](02-generative-ai.md)

</p>

---

# <a name="sec-introduction"></a>1 Introduction

Embedded systems are computing systems designed to perform specific functions within a larger physical system, and they are present in many socio-economic sectors. A large share of them relies on microcontrollers that execute firmware and interact directly with sensors, actuators, and other hardware components. In parallel, the rapid progress of Generative Artificial Intelligence (GenAI) allows developers to obtain source code from natural-language descriptions by using tools such as ChatGPT, Claude, Gemini, and GitHub Copilot. These tools can reduce the amount of boilerplate code that must be written manually and can provide candidate implementations that are then refined and validated by the engineer ([Ndiaye et al. 2025](references.md#ref-ndiaye2025genai); [Hou et al. 2024](references.md#ref-hou2024llmse)).

Firmware, however, differs from conventional application software. Code written for a microcontroller must respect hardware constraints such as limited volatile and non-volatile memory, register configurations, restricted computational throughput, interrupt handling, and real-time requirements. As a consequence, code that is syntactically correct and appears plausible may still be unsuitable for the target device, and AI-generated firmware requires careful review, debugging, and validation (see Sections <a href="05-embedded-fundamentals.md#subsec-microcontroller-fundamentals">5</a> and <a href="06-genai-firmware-development.md#sec-genai-firmware">6</a>).

This situation leads to the central question of the thesis: what is currently known about the use of generative AI for firmware development on resource-constrained microcontrollers, and how can the resulting code be evaluated and validated? To address it, this thesis takes the form of a literature review. It does not carry out new experiments and it does not benchmark human-written code against AI-generated code. Instead, it collects, compares, and discusses the findings of published studies, systematic literature reviews, and manufacturer technical documentation.

The thesis is organized in two parts. The first part presents the foundations of Large Language Models (LLMs) (Sections <a href="02-generative-ai.md#sec-gen-ai-paradigm">2</a> and <a href="03-llm-mechanics.md#sec-llm-mechanics">3</a>), including the architectural families of the Transformer and the role of prompting, and then reviews the use of generative AI in general software engineering (Section <a href="04-genai-software-engineering.md#sec-genai-software-engineering">4</a>), relying in particular on systematic literature reviews. The second part concerns embedded systems: it first introduces the hardware and firmware concepts needed to follow the discussion (Section <a href="05-embedded-fundamentals.md#subsec-microcontroller-fundamentals">5</a>) and then analyzes the use of generative AI for microcontroller firmware (Section <a href="06-genai-firmware-development.md#sec-genai-firmware">6</a>). Section <a href="07-conclusion.md#sec-conclusion">7</a> summarizes the conclusions and indicates directions for future work.

---

<p align="center">

[Contents](README.md) &nbsp;|&nbsp; [2 Generative Artificial Intelligence: Architectural Paradigm Shift →](02-generative-ai.md)

</p>
