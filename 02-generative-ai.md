<sub>Generative AI-Assisted Embedded Firmware Development: Opportunities, Challenges, and Validation</sub>

<p align="center">

[← 1 Introduction](01-introduction.md) &nbsp;|&nbsp; [Contents](README.md) &nbsp;|&nbsp; [3 Mechanics and Operational Pipeline of Large Language Models →](03-llm-mechanics.md)

</p>

---

# <a name="sec-gen-ai-paradigm"></a>2 Generative Artificial Intelligence: Architectural Paradigm Shift

Artificial intelligence has traditionally been used for analytical tasks such as classification, prediction, and statistical data analysis. Discriminative models, for example, can be trained to distinguish between different classes of data or to predict continuous values from extracted features. Generative Artificial Intelligence (GenAI) introduces a different paradigm by enabling models to produce new content in response to user-defined prompts, instructions, or natural-language commands ([Ndiaye et al. 2025](references.md#ref-ndiaye2025genai)).

Large Language Models (LLMs) represent an important category of generative AI systems dedicated primarily to the processing and generation of text. Prominent model families include GPT, LLaMA, Qwen, Claude, DeepSeek, and Mistral ([Ndiaye et al. 2025](references.md#ref-ndiaye2025genai)). Beyond natural-language generation, LLMs can also be applied to software engineering tasks such as source-code generation, summarization, translation, and question answering ([Hou et al. 2024](references.md#ref-hou2024llmse)).

More generally, generative AI is not limited to text. Depending on the model architecture, generative systems can produce different forms of content, including text, source code, images, audio, video, and design artifacts ([Ndiaye et al. 2025](references.md#ref-ndiaye2025genai)), as summarized in Figure <a href="#fig-generative-ai-modalities">1</a>. This broad capability has contributed to the adoption of generative AI in several domains, including software engineering, healthcare, autonomous systems, and digital content creation ([Ndiaye et al. 2025](references.md#ref-ndiaye2025genai)).

<a name="fig-generative-ai-modalities"></a>
<p align="center">
  <img src="figures/fig_genai_content_modalities.png" width="92%" alt="Main content modalities supported by generative AI.">
</p>
<p align="center"><sub><b>Figure 1.</b> Main content modalities supported by generative AI.</sub></p>

## <a name="functional-capabilities"></a>2.1 Functional Capabilities

In software engineering, the importance of generative AI comes from its ability to transform natural-language descriptions into useful software artifacts. Developers can use AI systems to generate code, complete existing code, explain implementations, create documentation, support debugging, and assist with testing and maintenance ([Ndiaye et al. 2025](references.md#ref-ndiaye2025genai); [Hou et al. 2024](references.md#ref-hou2024llmse)).

The role of generative AI therefore extends beyond simple code production. Modern development tools increasingly support several activities throughout the software development process, allowing developers to use AI as an interactive assistant rather than as an isolated code generator ([Ndiaye et al. 2025](references.md#ref-ndiaye2025genai)). This broader role is particularly relevant to embedded software development, where generated code must satisfy both software requirements and constraints imposed by the target hardware.

---

<p align="center">

[← 1 Introduction](01-introduction.md) &nbsp;|&nbsp; [Contents](README.md) &nbsp;|&nbsp; [3 Mechanics and Operational Pipeline of Large Language Models →](03-llm-mechanics.md)

</p>
