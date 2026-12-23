<sub>Generative AI-Assisted Embedded Firmware Development: Opportunities, Challenges, and Validation</sub>

<p align="center">

[← 2 Generative Artificial Intelligence: Architectural Paradigm Shift](02-generative-ai.md) &nbsp;|&nbsp; [Contents](README.md) &nbsp;|&nbsp; [4 Generative AI in Software Engineering →](04-genai-software-engineering.md)

</p>

---

# <a name="sec-llm-mechanics"></a>3 Mechanics and Operational Pipeline of Large Language Models

Large Language Models (LLMs) are neural-network-based generative systems whose operation is strongly associated with the Transformer architecture and its self-attention mechanism ([Vaswani et al. 2017](references.md#ref-vaswani2017attention); [Ferrando et al. 2024](references.md#ref-ferrando2024primer)).

At a high level, an LLM processes an input sequence, constructs contextual representations of its tokens, and generates an output sequence according to the probability distribution learned during training. A typical language model pipeline can be understood through three main components: a tokenizer, a Transformer network, and an output head that produces predictions for the task being performed ([Wolf et al. 2020](references.md#ref-wolf-etal-2020-transformers)).

Transformer-based models can adopt different architectural configurations, namely encoder-only, decoder-only, and encoder–decoder architectures ([Hou et al. 2024](references.md#ref-hou2024llmse)). These three families are explained in detail in Section <a href="#subsec-transformer-variants">3.3</a>. Since this study focuses on generative AI and its application to firmware development, the following discussion primarily considers autoregressive decoder-only LLMs, which generate text or source code one token at a time ([Wolf et al. 2020](references.md#ref-wolf-etal-2020-transformers); [Ferrando et al. 2024](references.md#ref-ferrando2024primer)).

At the inference stage, the general process can be divided into several stages: tokenization, embedding, contextual processing through Transformer layers, prediction of the next token, and autoregressive generation. These operations rely on parameters acquired during the model’s training process. Figure <a href="#fig-inference-pipeline">2</a> summarizes this workflow.

<a name="fig-inference-pipeline"></a>
<p align="center">
  <img src="figures/fig_llm_inference_pipeline.png" width="92%" alt="Simplified inference workflow of an LLM, from prompt processing to token generation.">
</p>
<p align="center"><sub><b>Figure 2.</b> Simplified inference workflow of an LLM, from prompt processing to token generation.</sub></p>

## <a name="data-preprocessing-tokenization-and-embedding-space"></a>3.1 Data Preprocessing: Tokenization and Embedding Space

The process begins with the user input, commonly referred to as the *prompt*. A tokenizer converts the input text into a sequence of discrete tokens. A token does not necessarily correspond to a complete word; it may represent a complete word, a subword, a number, or a punctuation symbol ([Ndiaye et al. 2025](references.md#ref-ndiaye2025genai); [Ferrando et al. 2024](references.md#ref-ferrando2024primer)).

The tokenizer maps each token to a numerical identifier according to its vocabulary. Tokenization is model-dependent: the vocabulary and tokenization conventions must be compatible with the model being used. Tokenizers may also handle special tokens and impose maximum sequence-length constraints, which can require an input to be truncated before processing ([Wolf et al. 2020](references.md#ref-wolf-etal-2020-transformers)).

Each token identifier is subsequently mapped to a numerical vector known as an *embedding*. These vectors provide a numerical representation that can be processed by the neural network. Positional information is also incorporated so that the model can distinguish the order of tokens within the input sequence. The specific representation of positional information may vary across Transformer architectures ([Ndiaye et al. 2025](references.md#ref-ndiaye2025genai); [Vaswani et al. 2017](references.md#ref-vaswani2017attention); [Wolf et al. 2020](references.md#ref-wolf-etal-2020-transformers)).

The resulting representations are supplied to the Transformer layers, where they are progressively transformed according to the context of the input sequence. During training, the model’s parameters, including those involved in its learned representations, are optimized so that these representations support the prediction task ([Ferrando et al. 2024](references.md#ref-ferrando2024primer)).

## <a name="the-transformer-architecture-and-self-attention-mechanism"></a>3.2 The Transformer Architecture and Self-Attention Mechanism

The Transformer architecture introduced the self-attention mechanism as a central component for modeling relationships between elements of a sequence ([Vaswani et al. 2017](references.md#ref-vaswani2017attention)). In an LLM, self-attention allows the representation of one token to be influenced by other tokens in the available context.

Instead of treating each token independently, the attention mechanism computes relationships between tokens and assigns different importance to contextual information. In multi-head attention, several attention operations can capture different relationships within the sequence. This allows the model to construct richer representations of the input and to capture dependencies relevant to the prediction task ([Vaswani et al. 2017](references.md#ref-vaswani2017attention); [Ferrando et al. 2024](references.md#ref-ferrando2024primer)).

A Transformer block generally combines attention operations with feed-forward neural network layers. Modern Transformer architectures stack multiple such blocks, progressively transforming the representations produced by preceding layers ([Vaswani et al. 2017](references.md#ref-vaswani2017attention); [Ferrando et al. 2024](references.md#ref-ferrando2024primer)).

For autoregressive decoder-only LLMs, self-attention uses a causal mask to prevent each token position from accessing future tokens during next-token prediction. Consequently, the prediction at a given position depends on the preceding context rather than on tokens that have not yet been generated ([Vaswani et al. 2017](references.md#ref-vaswani2017attention); [Ferrando et al. 2024](references.md#ref-ferrando2024primer)).

The Transformer produces contextual representations that are used by an output head to calculate predictions for the relevant task. In an autoregressive language model, the language-modeling head produces scores for the possible next tokens in the model’s vocabulary. These scores are subsequently used during the decoding process ([Wolf et al. 2020](references.md#ref-wolf-etal-2020-transformers)).

## <a name="subsec-transformer-variants"></a>3.3 Architectural Variants of the Transformer: Encoder-Only, Decoder-Only, and Encoder–Decoder Models

The previous subsection presented self-attention as the mechanism that allows each token to take the other tokens of a sequence into account. Not all Transformer-based models use this mechanism in the same way. Depending on which parts of the original architecture they keep, and on how attention is restricted, they are divided into three families: encoder-only, encoder–decoder, and decoder-only models ([Hou et al. 2024](references.md#ref-hou2024llmse)). Understanding these families is useful for this thesis because it explains why the code assistants discussed in the following sections belong to one family in particular.

#### <a name="the-original-architecture."></a>The original architecture.

The Transformer was first proposed for sequence-to-sequence tasks, in which an input sequence is converted into an output sequence, as in machine translation ([Vaswani et al. 2017](references.md#ref-vaswani2017attention)). It is built from two stacks of identical layers. The *encoder* reads the whole input sequence and transforms it into a set of contextual representations. The *decoder* then produces the output sequence one element at a time; at each step it attends both to the elements that it has already produced and to the representations built by the encoder ([Vaswani et al. 2017](references.md#ref-vaswani2017attention)). The three families described below differ in whether they keep the encoder, the decoder, or both.

#### <a name="self-attention-in-brief."></a>Self-attention in brief.

In self-attention, every token is first converted into three vectors, called query, key, and value. The query of a token is compared with the keys of the tokens that it is allowed to look at, and the resulting scores are normalized with a softmax function to obtain attention weights. The new representation of the token is the weighted sum of the value vectors ([Vaswani et al. 2017](references.md#ref-vaswani2017attention)). In compact form, this is written as

```math
\mathrm{Attention}(Q,K,V) = \mathrm{softmax}\!\left(\frac{QK^{\top}}{\sqrt{d_k}}\right)V,
```

where $Q$, $K$, and $V$ are the matrices that collect the queries, keys, and values of all tokens, and $d_k$ is the dimension of the keys ([Vaswani et al. 2017](references.md#ref-vaswani2017attention)). An intuitive reading is that the query expresses what a token is looking for, the keys express what each token offers, and the values carry the information that is finally combined.

#### <a name="the-attention-mask-the-key-difference-between-the-families."></a>The attention mask: the key difference between the families.

The three families differ mainly in which tokens each position is allowed to attend to. This can be represented by a mask matrix in which an entry equal to $1$ means that the token in that row may attend to the token in that column, and an entry equal to $0$ means that this connection is blocked. In practice, blocked connections are implemented by setting the corresponding scores to $-\infty$ before the softmax, so that their attention weight becomes zero ([Vaswani et al. 2017](references.md#ref-vaswani2017attention)). For a sequence of four tokens $t_1, t_2, t_3, t_4$, a bidirectional mask and a causal mask are

```math
M_{\mathrm{bidirectional}} =
\begin{bmatrix}
1 & 1 & 1 & 1\\
1 & 1 & 1 & 1\\
1 & 1 & 1 & 1\\
1 & 1 & 1 & 1
\end{bmatrix},
\qquad
M_{\mathrm{causal}} =
\begin{bmatrix}
1 & 0 & 0 & 0\\
1 & 1 & 0 & 0\\
1 & 1 & 1 & 0\\
1 & 1 & 1 & 1
\end{bmatrix}.
```

In the bidirectional case, every token sees the whole sequence, both to its left and to its right. In the causal case, token $t_3$ can use $t_1$, $t_2$, and itself, but not $t_4$, which in a generation process has not been produced yet. The causal mask is what allows a model to learn next-token prediction without seeing the answer in advance ([Vaswani et al. 2017](references.md#ref-vaswani2017attention); [Ferrando et al. 2024](references.md#ref-ferrando2024primer)). Figure <a href="#fig-transformer-attention">3</a> summarizes how these elements are combined in a decoder-only Transformer.

<a name="fig-transformer-attention"></a>
<p align="center">
  <img src="figures/fig_transformer_self_attention.png" width="92%" alt="Decoder-only Transformer block (left), computation of one self-attention head with the causal mask (top right), and multi-head attention (bottom right).">
</p>
<p align="center"><sub><b>Figure 3.</b> Decoder-only Transformer block (left), computation of one self-attention head with the causal mask (top right), and multi-head attention (bottom right).</sub></p>

#### <a name="encoder-only-models."></a>Encoder-only models.

These models keep only the encoder stack and use bidirectional attention, so that each token is interpreted using both its left and its right context ([Hou et al. 2024](references.md#ref-hou2024llmse)). BERT is the best-known example: it is pre-trained by hiding a fraction of the input tokens and asking the model to predict them from the surrounding context ([Devlin et al. 2019](references.md#ref-devlin2019)). Since the output of such a model is a contextual representation of the input and not a newly generated sequence, this family is mainly used for understanding tasks, for example code review, the comprehension of bug reports, or the recognition of code entities ([Hou et al. 2024](references.md#ref-hou2024llmse)). In software engineering, CodeBERT and GraphCodeBERT are representative models of this family ([Hou et al. 2024](references.md#ref-hou2024llmse)).

#### <a name="decoder-only-models."></a>Decoder-only models.

These models keep only the decoder stack and use the causal mask described above. They are trained to predict the next token of a sequence from the preceding tokens ([Radford et al. 2019](references.md#ref-radford2019)), and they generate text by repeating this prediction step, as described in Section <a href="#subsec-autoregressive">3.5</a>. The GPT family follows this design ([Hou et al. 2024](references.md#ref-hou2024llmse)). Brown et al. showed that very large models of this type can perform new tasks from a few examples placed directly in the prompt, without additional training ([Brown et al. 2020](references.md#ref-brown2020)). Code-oriented models such as Codex were obtained by further training a GPT language model on source code ([M. Chen et al. 2021](references.md#ref-chen2021evaluating)), and open models such as LLaMA also belong to this family ([Hou et al. 2024](references.md#ref-hou2024llmse)). According to the systematic review of Hou et al., decoder-only models are generally the most suitable for generation tasks such as code generation and code completion ([Hou et al. 2024](references.md#ref-hou2024llmse)).

#### <a name="encoderdecoder-models."></a>Encoder–decoder models.

These models keep both stacks. The encoder first transforms the whole input into an intermediate representation, and the decoder then generates the output conditioned on that representation ([Hou et al. 2024](references.md#ref-hou2024llmse)). T5 is a well-known example, because it treats every task as a text-to-text problem ([Raffel et al. 2020](references.md#ref-raffel2020)), and CodeT5 applies a similar design to code understanding and generation ([Wang et al. 2021](references.md#ref-wang2021codet5)). This design is flexible and is suited to tasks in which an input must first be understood and then rewritten into another form, such as summarization, translation, and question answering. In software engineering it has been applied to code summarization, code translation, and program repair ([Hou et al. 2024](references.md#ref-hou2024llmse)).

Table <a href="#tab-transformer-families">1</a> summarizes the main differences between the three families.

<a name="tab-transformer-families"></a>
<p align="center"><sub><b>Table 1.</b> Comparison of the three Transformer families (based on the discussion and on Table 6 of <span class="citation" data-cites="hou2024llmse">(<a href="references.md#ref-hou2024llmse" role="doc-biblioref">Hou et al. 2024</a>)</span>).</sub></p>

| **Family**      | **Attention**                                                                          | **Main role and examples**                                | **Typical SE tasks**                                          |
|:----------------|:---------------------------------------------------------------------------------------|:----------------------------------------------------------|:--------------------------------------------------------------|
| Encoder-only    | Bidirectional                                                                          | Understanding of the input; BERT, CodeBERT, GraphCodeBERT | Code understanding, bug localization, vulnerability detection |
| Encoder–decoder | Bidirectional in the encoder; causal in the decoder, which also attends to the encoder | Understanding and generation; T5, CodeT5, PLBART          | Code summarization, code translation, program repair          |
| Decoder-only    | Causal                                                                                 | Generation; GPT family, Codex, LLaMA                      | Code generation, code completion, test-case generation        |

#### <a name="evolution-of-the-families-in-software-engineering-research."></a>Evolution of the families in software engineering research.

Hou et al. also traced how often each family was used in the software engineering studies that they collected. In 2020, research was dominated by encoder-only models, while decoder-only and encoder–decoder models were scarcely present. From 2021 the share of decoder-only models increased, and in 2023 they represented about 71 percent of the studies collected for that year ([Hou et al. 2024](references.md#ref-hou2024llmse)). The authors link this shift to the generative capability of GPT-style models, which require little or no fine-tuning to produce syntactically correct and functionally relevant code ([Hou et al. 2024](references.md#ref-hou2024llmse)). Table <a href="#tab-architecture-trend">2</a> reports the shares given by the review.

<a name="tab-architecture-trend"></a>
<p align="center"><sub><b>Table 2.</b> Share of the collected LLM-for-SE studies by architecture family (data reported in <span class="citation" data-cites="hou2024llmse">(<a href="references.md#ref-hou2024llmse" role="doc-biblioref">Hou et al. 2024</a>)</span>; the 2024 column covers articles collected up to January 2024).</sub></p>

| **Family**      | **2021** | **2022** | **2023** | **2024** |
|:----------------|---------:|---------:|---------:|---------:|
| Decoder-only    |    47.4% |    51.4% |    70.7% |    64.2% |
| Encoder–decoder |    10.5% |    12.0% |    13.9% |    20.0% |
| Encoder-only    |    42.1% |    36.6% |    15.4% |    15.8% |

#### <a name="model-family-considered-in-this-thesis."></a>Model family considered in this thesis.

The generative assistants discussed in the remainder of this work receive a natural-language prompt and produce source code as a sequence of tokens. The embedded-development studies reviewed in Section <a href="06-genai-firmware-development.md#sec-genai-firmware">6</a>, for example, evaluate GPT-based models and other conversational code-generation assistants ([Englhardt et al. 2024](references.md#ref-englhardt2024); [Babiuch and Smutný 2026](references.md#ref-babiuch2026); [NXP Semiconductors 2025](references.md#ref-nxp2025)). Since this task consists in generating a code sequence token by token from a prompt, the thesis concentrates on decoder-only autoregressive models. Encoder-only and encoder–decoder models are presented for completeness, because they are important in the wider software engineering literature ([Hou et al. 2024](references.md#ref-hou2024llmse)), but they are not the object of the following sections.

#### <a name="practical-consequence-for-firmware-generation."></a>Practical consequence for firmware generation.

A decoder-only model generates each token from the prompt and from the tokens that it has already produced, and the amount of text that it can take into account is limited by the maximum sequence length of the model ([Wolf et al. 2020](references.md#ref-wolf-etal-2020-transformers)). Moreover, a model does not normally search external sources while answering, unless a mechanism such as retrieval-augmented generation is connected to it ([Lewis et al. 2020](references.md#ref-lewis2020rag); [Ndiaye et al. 2025](references.md#ref-ndiaye2025genai)). Everything that the model needs to know about the target device, for example the microcontroller family, the pin assignment, or the version of a software library, should therefore be present in the prompt. This is consistent with the observation, reported for an NXP microcontroller platform, that a model supplied with insufficient context may return incorrect register addresses or macros that do not exist for the targeted chip ([NXP Semiconductors 2025](references.md#ref-nxp2025)). The role of context in firmware generation is discussed in Section <a href="06-genai-firmware-development.md#subsec-context">6.3</a>.

## <a name="knowledge-representation-and-training"></a>3.4 Knowledge Representation and Training

An LLM acquires many of its general linguistic and technical capabilities during its training process. The training data can contain very large collections of text, including books, scientific publications, technical documentation, source-code repositories, and web-based material ([Ndiaye et al. 2025](references.md#ref-ndiaye2025genai)).

For autoregressive language models, pre-training commonly involves learning to predict the next token from the preceding tokens in a sequence. During this process, the model generates predictions for training examples, and a loss function measures the difference between its predictions and the expected targets. Backpropagation is used to compute gradients of the loss with respect to the model parameters, while an optimization algorithm uses these gradients to update the parameters. This process is repeated over many training examples to improve the model’s predictive performance ([Vaswani et al. 2017](references.md#ref-vaswani2017attention); [Ferrando et al. 2024](references.md#ref-ferrando2024primer); [Wolf et al. 2020](references.md#ref-wolf-etal-2020-transformers)).

Pre-training provides a general foundation that can subsequently be adapted to more specific tasks. Depending on the model and its intended use, additional fine-tuning may be performed using task-specific data. Transformer-based systems can also use different output heads to support different objectives, such as language generation, classification, and question answering ([Wolf et al. 2020](references.md#ref-wolf-etal-2020-transformers)).

The information learned during training is encoded in the parameters of the model. Therefore, when an LLM generates an answer, it does not normally perform a real-time search of the Internet. Instead, it generates a response using the patterns and representations encoded in its parameters. External mechanisms, such as Retrieval-Augmented Generation (RAG), can nevertheless be connected to a language model to provide additional information at inference time ([Lewis et al. 2020](references.md#ref-lewis2020rag); [Ndiaye et al. 2025](references.md#ref-ndiaye2025genai)).

## <a name="subsec-autoregressive"></a>3.5 Autoregressive Inference and Decoding Strategies

After processing the input, an autoregressive LLM generates the output sequence token by token. At each generation step, the contextual representation associated with the current sequence is passed to the language-modeling head, which produces scores (logits) over the model’s vocabulary. These scores can be converted into a probability distribution over possible next tokens ([Ferrando et al. 2024](references.md#ref-ferrando2024primer); [Wolf et al. 2020](references.md#ref-wolf-etal-2020-transformers)).

A decoding strategy is then used to select the next token. Depending on the configuration, the process may use approaches such as greedy decoding, beam search, top-$k$ sampling, or top-$p$ (nucleus) sampling ([Ndiaye et al. 2025](references.md#ref-ndiaye2025genai)).

The selected token becomes part of the growing output sequence and is taken into account during the following prediction step. The model repeats this process, using the updated sequence as context, until it reaches a stopping condition, such as a designated end token or another predefined generation limit ([Ndiaye et al. 2025](references.md#ref-ndiaye2025genai); [Ferrando et al. 2024](references.md#ref-ferrando2024primer)).

## <a name="subsec-prompt-engineering"></a>3.6 Prompting and Prompt Engineering

As explained in the previous subsections, a decoder-only LLM generates its answer starting from the text that it receives as input. This input, called the prompt, is therefore the main way in which a developer controls the behavior of the model. Prompt engineering is the practice of designing task-specific instructions, that is, prompts, in order to improve the performance of a model without modifying its internal parameters ([Hou et al. 2024](references.md#ref-hou2024llmse)). It differs from fine-tuning, which adapts the parameters of the model to a task by means of additional training data ([Wolf et al. 2020](references.md#ref-wolf-etal-2020-transformers); [Hou et al. 2024](references.md#ref-hou2024llmse)). Because it requires no additional training, prompt engineering is the form of adaptation that is available to every developer who uses an LLM-based assistant.

In the software engineering literature reviewed by Hou et al., eight prompting techniques were identified ([Hou et al. 2024](references.md#ref-hou2024llmse)). The most common ones are described below, and Table <a href="#tab-prompting-techniques">3</a> summarizes all of them.

#### <a name="zero-shot-prompting."></a>Zero-shot prompting.

The model is asked to perform a task using only an instruction, without any example of the expected solution, and it relies on what it learned during pre-training ([Hou et al. 2024](references.md#ref-hou2024llmse)). This technique was used in 79 of the studies collected in the review ([Hou et al. 2024](references.md#ref-hou2024llmse)).

#### <a name="few-shot-prompting."></a>Few-shot prompting.

The prompt contains a small number of examples of the task, and the model uses them as a pattern for the new input, without any change to its parameters ([Brown et al. 2020](references.md#ref-brown2020); [Hou et al. 2024](references.md#ref-hou2024llmse)). It was the most frequent technique in the review, with 88 studies ([Hou et al. 2024](references.md#ref-hou2024llmse)). In the testing phase, Madani et al. report that few-shot strategies can increase the relevance and the coverage of generated tests, although reliability on edge cases remains a concern ([Madani et al. 2025](references.md#ref-madani2025sdlc)).

#### <a name="chain-of-thought-prompting."></a>Chain-of-thought prompting.

Chain-of-thought (CoT) prompting encourages the model to produce intermediate reasoning steps before giving the final answer ([Wei et al. 2022](references.md#ref-wei2022)). Eighteen of the studies reviewed by Hou et al. applied it to software engineering tasks, including a variant in which code generation is guided by test cases ([Hou et al. 2024](references.md#ref-hou2024llmse)).

#### <a name="techniques-designed-for-code."></a>Techniques designed for code.

Several techniques were proposed specifically for programming tasks. Chain of Code guides the generation process through a sequence of prompts or code snippets. Modular-of-Thought asks the model to split a problem into logical subtasks and submodules instead of producing a single block of code, and it was reported to improve the modularity and the correctness of the solutions. Structured Chain-of-Thought uses the structure of the program to build the intermediate reasoning steps before the final code is written ([Hou et al. 2024](references.md#ref-hou2024llmse)). Hou et al. also report that guiding a model to write a high-level sketch of the code before the detailed implementation produced code that was more accurate and more robust ([Hou et al. 2024](references.md#ref-hou2024llmse)).

#### <a name="automatic-prompt-generation."></a>Automatic prompt generation.

Other approaches reduce the manual effort of prompt design: the Automatic Prompt Engineer generates and selects instructions automatically, and Automatic Chain-of-Thought generates the reasoning steps from the input and the task ([Hou et al. 2024](references.md#ref-hou2024llmse)).

<a name="tab-prompting-techniques"></a>
<p align="center"><sub><b>Table 3.</b> Prompting techniques identified in the software engineering literature by Hou et al. <span class="citation" data-cites="hou2024llmse">(<a href="references.md#ref-hou2024llmse" role="doc-biblioref">Hou et al. 2024</a>)</span>. The number of studies is given only where the review reports it.</sub></p>

| **Technique**                   | **Main idea**                                           | **Studies** |
|:--------------------------------|:--------------------------------------------------------|:------------|
| Zero-shot                       | Instruction only, with no examples                      | 79          |
| Few-shot                        | A few examples are included in the prompt               | 88          |
| Chain-of-thought (CoT)          | Intermediate reasoning steps before the answer          | 18          |
| Automatic Prompt Engineer (APE) | Instructions are generated and selected automatically   | not stated  |
| Chain of Code (CoC)             | Sequence of prompts or code snippets guiding generation | not stated  |
| Automatic CoT (Auto-CoT)        | Reasoning steps generated automatically                 | not stated  |
| Modular-of-Thought (MoT)        | Decomposition into subtasks and submodules              | not stated  |
| Structured CoT (SCoT)           | Reasoning steps built from program structure            | not stated  |

#### <a name="limits-of-prompt-design."></a>Limits of prompt design.

Prompting does not remove the limitations of the model. Hou et al. note that, when the intent of a code request is ambiguous and several valid solutions exist, a model may produce code that is syntactically correct but functionally wrong, and they suggest supplying additional context or domain knowledge to reduce this problem ([Hou et al. 2024](references.md#ref-hou2024llmse)). Madani et al. observe that small changes in a prompt can alter the result, which affects reproducibility; they recommend standardized prompt templates, versioned prompt–output pairs, and review processes, treating prompts as first-class artifacts ([Madani et al. 2025](references.md#ref-madani2025sdlc)).

These observations are particularly relevant for firmware. The sources reviewed in Section <a href="06-genai-firmware-development.md#sec-genai-firmware">6</a> report that an unambiguous and detailed task description, together with known constraints such as the target board, the pin numbers, and the required libraries, increases the likelihood of obtaining usable code at the first attempt ([Englhardt et al. 2024](references.md#ref-englhardt2024)), and that context should be supplied incrementally, starting from the target environment and an existing driver used as a reference ([NXP Semiconductors 2025](references.md#ref-nxp2025)) (see Section <a href="06-genai-firmware-development.md#subsec-context">6.3</a>).

---

<p align="center">

[← 2 Generative Artificial Intelligence: Architectural Paradigm Shift](02-generative-ai.md) &nbsp;|&nbsp; [Contents](README.md) &nbsp;|&nbsp; [4 Generative AI in Software Engineering →](04-genai-software-engineering.md)

</p>
