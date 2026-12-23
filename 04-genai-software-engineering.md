<sub>Generative AI-Assisted Embedded Firmware Development: Opportunities, Challenges, and Validation</sub>

<p align="center">

[← 3 Mechanics and Operational Pipeline of Large Language Models](03-llm-mechanics.md) &nbsp;|&nbsp; [Contents](README.md) &nbsp;|&nbsp; [5 Embedded Systems, Microcontrollers, Hardware, and Firmware Fundamentals →](05-embedded-fundamentals.md)

</p>

---

# <a name="sec-genai-software-engineering"></a>4 Generative AI in Software Engineering

Generative AI is increasingly integrated into software engineering activities across the Software Development Life Cycle (SDLC). Its use is not restricted to implementation; AI-based systems can support requirements analysis, software design, coding, testing, deployment, and maintenance ([Ndiaye et al. 2025](references.md#ref-ndiaye2025genai)).

However, the role of generative AI should be understood as assistance rather than automatic replacement of the engineering process. AI-generated artifacts must be evaluated by developers to verify their correctness, consistency, security, and compatibility with the requirements of the target system ([Ndiaye et al. 2025](references.md#ref-ndiaye2025genai)).

## <a name="ai-integration-across-the-software-development-life-cycle"></a>4.1 AI Integration Across the Software Development Life Cycle

The SDLC covers the principal activities required to design, develop, verify, deploy, and maintain software. Generative AI can contribute to several of these activities, from the initial definition of requirements to post-deployment maintenance ([Ndiaye et al. 2025](references.md#ref-ndiaye2025genai)). Figure <a href="#fig-sdlc-contributions">4</a> gives an overview of these contributions.

#### <a name="requirements-engineering."></a>Requirements Engineering.

During requirements engineering, generative AI can help transform informal needs, domain information, and usage descriptions into more structured requirements. It can assist in identifying processes, inputs, outputs, business rules, and validation conditions. Such assistance may improve the clarity and completeness of the specification, although human review remains necessary to detect missing or inappropriate requirements ([Ndiaye et al. 2025](references.md#ref-ndiaye2025genai)). Systematic reviews report applications such as ambiguity detection, requirements classification, and the transformation of natural-language specifications into structured artifacts ([Madani et al. 2025](references.md#ref-madani2025sdlc); [Hou et al. 2024](references.md#ref-hou2024llmse)). Adaptation to specialized domains nevertheless remains difficult and often calls for careful prompting or hybrid strategies ([Madani et al. 2025](references.md#ref-madani2025sdlc)).

#### <a name="software-design."></a>Software Design.

Once the requirements have been established, generative AI can assist in software design by proposing entities, relationships, services, interface structures, and other design elements. LLMs have also been investigated for generating software models, including UML diagrams, from textual descriptions ([Combemale, Gray, and Rumpe 2023](references.md#ref-combemale2023chatgptmodeling); [Ndiaye et al. 2025](references.md#ref-ndiaye2025genai)).

AI can additionally support architectural reasoning. For example, previous work has investigated whether explicitly providing architectural knowledge to LLMs can guide them toward more structured and maintainable design solutions ([Ozkaya 2023](references.md#ref-ozkaya2023architecture)). The evidence for this phase is comparatively limited. In the review of Hou et al., software design accounts for about 1 percent of the reported cases ([Hou et al. 2024](references.md#ref-hou2024llmse)), and Madani et al. list scaling abstraction, usability in collaborative settings, and the validation of design decisions among the open challenges ([Madani et al. 2025](references.md#ref-madani2025sdlc)).

#### <a name="implementation."></a>Implementation.

During implementation, generative AI can produce source code based on natural language requirements, technical decisions, and design specifications. Applications include the generation of functions, application components, APIs, database structures, and infrastructure-related code ([M. Chen et al. 2021](references.md#ref-chen2021evaluating); [Liu et al. 2024](references.md#ref-liu2024refining)).

AI coding assistants can also provide autocomplete and code suggestions directly inside development environments. These capabilities have been studied empirically, including in evaluations of GitHub Copilot’s code suggestions ([Nguyen and Nadi 2022](references.md#ref-nguyen2022copilot)). Systematic reviews describe code generation, refactoring, and boilerplate creation as increasingly embedded in developer workflows, while noting that hallucinated or semantically inconsistent code remains a risk that motivates stronger guardrails and evaluation protocols ([Madani et al. 2025](references.md#ref-madani2025sdlc)).

#### <a name="testing."></a>Testing.

Generative AI can assist software testing by generating test cases, test data, and unit-test implementations from existing source code. It can also support functional testing, validation of input handling, and error-handling scenarios ([Ndiaye et al. 2025](references.md#ref-ndiaye2025genai)).

However, a generated test is not automatically a reliable test. The generated test cases and their coverage must themselves be evaluated to determine whether they adequately verify the intended software behavior ([Ndiaye et al. 2025](references.md#ref-ndiaye2025genai)). Testing is the phase that Madani et al. found to be the most extensively studied, with reported uses that include unit-test generation and improvement, fault localization, and program repair ([Madani et al. 2025](references.md#ref-madani2025sdlc)).

#### <a name="deployment."></a>Deployment.

During deployment, generative AI can assist with release summaries, automation scripts, and continuous-delivery workflows. When connected to monitoring and observability systems, AI-based tools can also help detect abnormal behavior and recommend possible corrective actions ([Ndiaye et al. 2025](references.md#ref-ndiaye2025genai)). Reviews also discuss support for continuous integration and delivery, such as the composition of configuration scripts and policy-as-code, and they point out that these uses raise new concerns about verification and rollback safety ([Madani et al. 2025](references.md#ref-madani2025sdlc)).

#### <a name="maintenance."></a>Maintenance.

After deployment, generative AI can support maintenance activities such as bug localization, code review, refactoring, optimization, and modernization. It can analyze error messages, execution logs, and source code to propose possible corrections ([Ndiaye et al. 2025](references.md#ref-ndiaye2025genai)).

Generative AI can also help migrate existing software to new programming languages, libraries, or APIs. Such migrations remain challenging because the original behavior of the software must be preserved while adapting the implementation to a different technical environment ([Nikolov et al. 2025](references.md#ref-nikolov2025migration)). Madani et al. report that LLMs have been used for bug localization, fix suggestion, vulnerability repair, and incremental code improvement, but that large-scale validations on complex codebases remain sparse ([Madani et al. 2025](references.md#ref-madani2025sdlc)).

#### <a name="distribution-of-the-research-effort-across-the-life-cycle."></a>Distribution of the Research Effort Across the Life Cycle.

Systematic reviews make it possible to examine how the existing evidence is distributed. Hou et al. analyzed 395 studies published between January 2017 and January 2024 and grouped the reported tasks into six software engineering activities. Software development was by far the most frequent activity, with about 57 percent of the reported cases, followed by software maintenance (about 23 percent) and software quality assurance (about 15 percent), while requirements engineering (about 4 percent), software design (about 1 percent), and software management (below 1 percent) were rare ([Hou et al. 2024](references.md#ref-hou2024llmse)). Code generation was the most frequent individual task, with 118 studies, and about 71 percent of the studies addressed generation problems rather than classification, recommendation, or regression problems ([Hou et al. 2024](references.md#ref-hou2024llmse)).

A later systematic review by Madani et al., based on 32 peer-reviewed studies, reached a similar qualitative conclusion: testing and implementation were the most studied phases, whereas design, deployment, and maintenance were less represented ([Madani et al. 2025](references.md#ref-madani2025sdlc)). The two reviews differ in scope, sample size, and in the way tasks are grouped into phases, so their percentages should not be compared directly. They agree, however, that implementation is among the most studied activities and that software design is comparatively under-represented ([Hou et al. 2024](references.md#ref-hou2024llmse); [Madani et al. 2025](references.md#ref-madani2025sdlc)).

<a name="fig-sdlc-contributions"></a>
<p align="center">
  <img src="figures/fig_genai_across_sdlc.png" width="92%" alt="Contributions of generative AI across the Software Development Life Cycle (SDLC).">
</p>
<p align="center"><sub><b>Figure 4.</b> Contributions of generative AI across the Software Development Life Cycle (SDLC).</sub></p>

## <a name="ai-assisted-software-development-tasks"></a>4.2 AI-Assisted Software Development Tasks

The previous subsection considered generative AI according to the different stages of the SDLC. It can also be analyzed according to the individual tasks that developers perform. This task-oriented perspective demonstrates that the use of generative AI extends considerably beyond source-code generation ([Ndiaye et al. 2025](references.md#ref-ndiaye2025genai); [Hou et al. 2024](references.md#ref-hou2024llmse)). The main tasks are summarized in Figure <a href="#fig-ai-assisted-tasks">5</a>.

<a name="fig-ai-assisted-tasks"></a>
<p align="center">
  <img src="figures/aissistedsoftware.png" width="92%" alt="AI-assisted software development tasks and the human validation they require.">
</p>
<p align="center"><sub><b>Figure 5.</b> AI-assisted software development tasks and the human validation they require.</sub></p>

#### <a name="code-generation."></a>Code Generation.

One of the most direct applications is code generation. Developers can describe a desired functionality in natural language and ask the model to produce an initial implementation. This approach can be effective for repetitive and well-defined programming tasks, including the generation of components, APIs, database schemas, and infrastructure-as-code ([Hou et al. 2024](references.md#ref-hou2024llmse)).

However, code generation becomes more difficult when the problem depends on specialized libraries, project-specific constraints, or domain knowledge. Recent research has therefore investigated approaches that provide additional domain information to the model during generation ([Gu et al. 2025](references.md#ref-gu2025domaincode)). Reviews also report that ambiguity in the description of the task can lead to code that is syntactically valid but functionally incorrect ([Hou et al. 2024](references.md#ref-hou2024llmse)), which is one of the reasons why prompt design matters (Section <a href="03-llm-mechanics.md#subsec-prompt-engineering">3.6</a>).

#### <a name="code-completion-and-suggestion."></a>Code Completion and Suggestion.

AI coding assistants can generate code completions based on the developer’s current code and natural-language intent. These suggestions can take the surrounding context into account and may include code fragments, corrections, or refactoring proposals ([Nguyen and Nadi 2022](references.md#ref-nguyen2022copilot); [J. Chen et al. 2024](references.md#ref-chen2024codesearch)).

#### <a name="code-explanation-and-documentation."></a>Code Explanation and Documentation.

LLMs can analyze an existing function, class, or larger section of source code and explain its purpose and behavior. This functionality is particularly useful when developers work with unfamiliar or legacy code. The same technology can support automatic generation of comments, summaries, examples, and technical documentation ([Ndiaye et al. 2025](references.md#ref-ndiaye2025genai)).

#### <a name="debugging-and-program-repair."></a>Debugging and Program Repair.

Generative AI can also support debugging by analyzing source code together with compiler errors, execution logs, or failing tests. It can propose modifications intended to correct the detected problem. Earlier approaches to automated program repair include SequenceR, while later systems have explored more interactive and iterative repair processes ([Z. Chen et al. 2021](references.md#ref-chen2021sequencer); [Ndiaye et al. 2025](references.md#ref-ndiaye2025genai)).

Because an apparently plausible correction may introduce additional defects, AI-generated patches require testing and human validation before they are accepted ([Ndiaye et al. 2025](references.md#ref-ndiaye2025genai)).

#### <a name="code-review."></a>Code Review.

AI systems can assist code review by analyzing code changes, identifying potential issues, explaining modifications, and suggesting improvements. Research on generative AI for code review has highlighted possible reductions in reviewer workload while also emphasizing the need for human judgment ([Davila, Melegati, and Wiese 2024](references.md#ref-davila2024codereview)).

#### <a name="unit-test-generation."></a>Unit Test Generation.

Generative AI can automatically produce unit-test code and test scenarios based on an existing implementation. This can reduce the effort associated with writing repetitive tests and can help developers explore additional test cases ([Ndiaye et al. 2025](references.md#ref-ndiaye2025genai)).

Nevertheless, developers must verify that generated tests actually exercise the intended behavior rather than simply producing syntactically valid test code.

#### <a name="refactoring-optimization-and-migration."></a>Refactoring, Optimization, and Migration.

Generative AI can support refactoring by simplifying implementations, improving structure, and suggesting alternative implementations. It can also assist with software modernization and migration between programming languages, libraries, or APIs ([Ndiaye et al. 2025](references.md#ref-ndiaye2025genai); [Nikolov et al. 2025](references.md#ref-nikolov2025migration)).

These tasks are more demanding than simple code completion because the system must preserve the original behavior while respecting the constraints of the target environment.

## <a name="evolution-of-ai-powered-software-engineering-tools"></a>4.3 Evolution of AI-Powered Software Engineering Tools

The capabilities of AI development tools have evolved considerably. Early coding assistants were primarily focused on local code completion, whereas more recent systems provide project-level context and support increasingly complex development workflows ([Ndiaye et al. 2025](references.md#ref-ndiaye2025genai)).

GitHub Copilot represents an important milestone in this evolution. Its first release was based on OpenAI’s Codex model and focused primarily on generating code suggestions from the surrounding source code and comments ([Ndiaye et al. 2025](references.md#ref-ndiaye2025genai); [M. Chen et al. 2021](references.md#ref-chen2021evaluating)).

More recent development environments, such as Cursor and Windsurf, extend the interaction beyond individual code suggestions by operating with broader project context. Tools such as Claude Code further extend this model by providing a command-line-oriented development workflow ([Smith 2025](references.md#ref-smith2025aicodingtools)).

The next stage is represented by AI coding agents. Instead of simply answering an individual request, an agent can decompose a task, interact with development tools, modify project files, execute commands or tests, analyze the resulting feedback, and iterate on its solution. This represents a transition toward more autonomous software development workflows ([He, Treude, and Lo 2025](references.md#ref-he2025multiagent); [Sapkota, Roumeliotis, and Karkee 2025](references.md#ref-sapkota2025agents)).

The principal change is not only the increasing capability of the underlying models, but also the evolution of the interaction paradigm. Developers are moving from explicitly specifying every individual coding operation toward defining broader objectives and supervising systems capable of performing multiple development activities ([He, Treude, and Lo 2025](references.md#ref-he2025multiagent); [Sapkota, Roumeliotis, and Karkee 2025](references.md#ref-sapkota2025agents)).

Multi-agent approaches represent a further extension of this idea. Several specialized agents can cooperate within a workflow, with different agents performing roles such as planning, execution, evaluation, or critique ([He, Treude, and Lo 2025](references.md#ref-he2025multiagent); [Hong et al. 2024](references.md#ref-hong2024metagpt)).

However, increased autonomy also introduces additional risks. As AI systems gain more control over development tools and project files, mechanisms for human supervision, validation, and controlled deployment become increasingly important ([Sapkota, Roumeliotis, and Karkee 2025](references.md#ref-sapkota2025agents); [Ndiaye et al. 2025](references.md#ref-ndiaye2025genai)).

The evolution can therefore be summarized as a progression from local code assistance toward increasingly autonomous systems, as shown in Figure <a href="#fig-tools-evolution">6</a>.

<a name="fig-tools-evolution"></a>
<p align="center">
  <img src="figures/fig_evolution_ai_se_tools.png" width="92%" alt="Evolution of AI-powered software engineering tools, from local code completion to multi-agent systems.">
</p>
<p align="center"><sub><b>Figure 6.</b> Evolution of AI-powered software engineering tools, from local code completion to multi-agent systems.</sub></p>

## <a name="integration-into-professional-development-environments"></a>4.4 Integration into Professional Development Environments

The usefulness of generative AI in software engineering depends not only on the capabilities of the underlying model but also on its integration with the developer’s existing environment and workflow ([Ndiaye et al. 2025](references.md#ref-ndiaye2025genai)).

Traditional Integrated Development Environments (IDEs), including Visual Studio Code, Visual Studio, and JetBrains environments, can be extended with AI-assisted programming capabilities. AI tools can provide code completion, generation, explanation, debugging support, and other assistance directly inside the development environment ([Ndiaye et al. 2025](references.md#ref-ndiaye2025genai)).

This integration reduces the need to move continuously between an IDE and external AI interfaces. Instead, developers can request an explanation, generate an implementation, investigate an error, or modify selected code while remaining inside the development workflow.

Generative AI can also be integrated with version-control systems and software delivery infrastructure. Compatibility with Git and GitHub/GitLab workflows, automated builds, CI/CD pipelines, monitoring, and logging is particularly important when AI-generated modifications are introduced into professional development processes ([Ndiaye et al. 2025](references.md#ref-ndiaye2025genai)).

Madani et al. observed four recurring patterns with which LLMs are integrated into development workflows ([Madani et al. 2025](references.md#ref-madani2025sdlc)). In *task-specific assistance*, the model supports discrete and well-scoped tasks, such as drafting unit tests or proposing refactorings, and the integration is usually manual or semi-automated and does not require structural changes. In *phase-oriented augmentation*, the model is integrated into one phase of the life cycle, for example to produce design sketches or regression tests for pull requests. In *cross-phase orchestration*, the model transfers context between phases, for example by deriving acceptance tests from requirements, which requires data-flow management, versioning, and feedback loops. Finally, in *LLM-centric development pipelines*, the model is placed at the center of the life cycle under human-in-the-loop gates and audit trails, which maximizes automation but amplifies the risks related to explainability, hallucination, and drift ([Madani et al. 2025](references.md#ref-madani2025sdlc)). The embedded-development studies reviewed in Section <a href="06-genai-firmware-development.md#sec-genai-firmware">6</a> mostly evaluate the generation of code for individual tasks, which corresponds most closely to the first pattern ([Englhardt et al. 2024](references.md#ref-englhardt2024); [Babiuch and Smutný 2026](references.md#ref-babiuch2026)).

AI-generated code should not bypass established engineering practices. Before being incorporated into a production system, it should normally pass appropriate stages of compilation, automated testing, code review, security checking, and human validation ([Ndiaye et al. 2025](references.md#ref-ndiaye2025genai)).

## <a name="benefits-and-limitations-of-generative-ai"></a>4.5 Benefits and Limitations of Generative AI

The integration of generative AI into software development provides several potential benefits, but its effects should not be considered universally positive. Their magnitude depends on factors such as the development task, the complexity of the problem, and the developer’s experience ([Ndiaye et al. 2025](references.md#ref-ndiaye2025genai)).

#### <a name="productivity-and-efficiency."></a>Productivity and Efficiency.

A major advantage of AI coding assistants is the reduction of time spent on repetitive programming activities. Experimental and industry studies have reported substantial productivity gains in certain development settings ([Gao 2024](references.md#ref-gao2024copilot)).

These tools can reduce the effort required for boilerplate implementation, allowing developers to devote more attention to design and problem solving. AI can also reduce documentation and information-search overhead by explaining existing code, providing examples, or assisting developers with unfamiliar technologies ([Ndiaye et al. 2025](references.md#ref-ndiaye2025genai)).

However, productivity gains should not be interpreted as a guarantee of better overall engineering outcomes. A randomized study reported that, in a particular setting involving experienced open-source developers, AI-assisted developers actually required more time to complete their tasks ([Becker et al. 2025](references.md#ref-becker2025metr)). This illustrates that the effect of AI assistance depends strongly on context.

#### <a name="code-quality-and-maintainability."></a>Code Quality and Maintainability.

Generative AI can produce useful implementations, but generated code may also contain design problems, unnecessary complexity, duplicated logic, or other maintainability issues. Research has therefore investigated methods for identifying and mitigating code-quality problems in AI-generated software ([Liu et al. 2024](references.md#ref-liu2024refining)).

#### <a name="bugs-and-hallucinations."></a>Bugs and Hallucinations.

LLM-generated code is not guaranteed to be correct. AI systems may produce incorrect suggestions, subtle programming errors, or implementations that do not correspond to the actual requirements of the project ([Ndiaye et al. 2025](references.md#ref-ndiaye2025genai)).

More generally, language models may generate plausible but factually incorrect content, a phenomenon commonly referred to as hallucination ([Farquhar et al. 2024](references.md#ref-farquhar2024hallucinations)).

#### <a name="security-and-privacy."></a>Security and Privacy.

Security represents another important limitation. AI-generated code can contain vulnerabilities, and AI tools may process proprietary or sensitive source code depending on their deployment configuration. Research has specifically investigated the security of AI-generated code and the risks associated with AI code-generation systems ([Pearce et al. 2025](references.md#ref-pearce2025copilotsecurity); [Natella et al. 2024](references.md#ref-natella2024aicode)).

Organizations must therefore consider access control, data protection, auditing, compliance, and the handling of proprietary code when integrating external AI services into development workflows ([Ndiaye et al. 2025](references.md#ref-ndiaye2025genai)).

#### <a name="human-validation."></a>Human Validation.

For these reasons, generated code should be considered an engineering artifact that requires validation rather than as a guaranteed final solution. Testing, static analysis, code review, compilation, and human inspection remain important components of an AI-assisted development workflow ([Ndiaye et al. 2025](references.md#ref-ndiaye2025genai)).

#### <a name="limitations-identified-by-systematic-reviews."></a>Limitations Identified by Systematic Reviews.

Systematic reviews allow the limitations of LLMs to be grouped into a few recurring themes. Hou et al. discuss the following ones ([Hou et al. 2024](references.md#ref-hou2024llmse)). *Model size and deployment*: very large models require substantial storage, memory, and computational resources, which can be an obstacle in resource-limited and real-time scenarios. *Data dependency*: the quality, diversity, and quantity of training data affect performance, and overlaps between training and test data may inflate benchmark results. *Ambiguity*: when the intent of a request is unclear, a model may produce code that is syntactically correct but functionally wrong. *Generalizability*: performance can decrease on inputs that were modified in ways that preserve their meaning, for example when variable names are replaced. *Evaluation*: common metrics such as accuracy, recall, and F1-score may not capture robustness or interpretability. *Interpretability and trust*: the black-box nature of the models makes it difficult to explain why a code fragment was produced, and the ownership of generated code is uncertain ([Hou et al. 2024](references.md#ref-hou2024llmse)).

Madani et al. add cross-phase challenges. General-purpose models struggle in niche or regulated domains, which is usually addressed through domain-aware prompting, fine-tuning, and hybrid pipelines. Many studies are performed in controlled settings, which limits their external validity. Efficiency gains in routine tasks may also be offset by a reduced development of skills in the long term ([Madani et al. 2025](references.md#ref-madani2025sdlc)).

#### <a name="risk-mitigation."></a>Risk Mitigation.

Madani et al. also summarize the main risks and the corresponding mitigation measures, which are reported in Table <a href="#tab-risk-mitigation">4</a>. A common element is the combination of automated checks with human review.

<a name="tab-risk-mitigation"></a>
<p align="center"><sub><b>Table 4.</b> Main risks of LLM use in the software life cycle and mitigation measures, as summarized in <span class="citation" data-cites="madani2025sdlc">(<a href="references.md#ref-madani2025sdlc" role="doc-biblioref">Madani et al. 2025</a>)</span>.</sub></p>

| **Risk**                                | **Mitigation measures**                                                                                                                               |
|:----------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------|
| Hallucinations and inaccuracies         | Multi-step validation (static and dynamic analysis), differential checks against ground truth, mandatory human review for production-critical changes |
| Over-reliance and loss of expertise     | Strong review culture, mentoring, exercises requiring deeper reasoning                                                                                |
| Ethical and regulatory concerns         | Explainability practices, audit logs of LLM-assisted decisions, preference for licensed or in-house models where appropriate                          |
| Operational and integration overhead    | Containerized deployment, inference as a managed service, LLMOps controls                                                                             |
| Contextual drift and prompt sensitivity | Standardized prompt templates, versioned prompt–output pairs, review processes                                                                        |

## <a name="humanai-collaboration-in-modern-software-engineering"></a>4.6 Human–AI Collaboration in Modern Software Engineering

The introduction of generative AI changes not only development tools but also the way software engineers interact with these tools. Instead of performing every development operation manually, engineers can delegate selected tasks to an AI system while remaining responsible for supervision and validation ([Ndiaye et al. 2025](references.md#ref-ndiaye2025genai); [Treude and Gerosa 2025](references.md#ref-treude2025humanai)).

In a conventional software development workflow, engineers analyze the problem, design the solution, implement the software, test it, and maintain it. In an AI-assisted workflow, some implementation and analysis activities can be delegated to AI, while the engineer becomes increasingly responsible for defining objectives, decomposing problems, formulating instructions, reviewing generated results, and making final technical decisions ([Treude and Gerosa 2025](references.md#ref-treude2025humanai)).

This interaction can be compared to a form of AI-assisted pair programming. Developers may ask an AI system to generate a function, explain existing code, propose a correction, or generate tests, while retaining responsibility for reviewing and refining the result ([Spinellis 2024](references.md#ref-spinellis2024pairprogramming)).

Human oversight is particularly important because code can be syntactically correct while still being semantically incorrect, insecure, or poorly adapted to the specific project context ([Ndiaye et al. 2025](references.md#ref-ndiaye2025genai)). Developers should therefore remain involved in the loop by reviewing, testing, and refining AI-generated outputs.

Systematic reviews support this view. Madani et al. report that human-in-the-loop workflows mitigate automation errors and support contextual decision-making, and that the role of developers shifts toward validation, system-level reasoning, and prompt optimization as routine tasks are automated ([Madani et al. 2025](references.md#ref-madani2025sdlc)). They recommend labeling AI-originated changes explicitly so that their impact can be assessed in reviews and retrospectives, and they conclude that LLMs work best as co-pilots and not as replacements ([Madani et al. 2025](references.md#ref-madani2025sdlc)). Hou et al. similarly note that developers may hesitate to rely on generated code when the way in which it was produced cannot be understood ([Hou et al. 2024](references.md#ref-hou2024llmse)).

The adoption of generative AI also introduces new skill requirements. Traditional programming knowledge remains fundamental, but software engineers increasingly need to understand AI-assisted development, prompt formulation, output evaluation, validation, and supervision of AI-based tools ([Tenbergen and Krusche 2024](references.md#ref-tenbergen2024education)).

At the organizational level, teams may also need guidelines defining where AI can be used, how generated code should be reviewed, and which tasks require mandatory human intervention ([Ndiaye et al. 2025](references.md#ref-ndiaye2025genai)).

Finally, the broader adoption of generative AI raises professional and ethical questions concerning intellectual property, privacy, transparency, accountability, security, and responsibility for AI-generated software ([Ndiaye et al. 2025](references.md#ref-ndiaye2025genai)).

The most appropriate perspective is therefore not to regard generative AI solely as a replacement for software engineers, but as a technology capable of augmenting their abilities. AI can automate repetitive and well-defined activities, while engineers remain responsible for defining objectives, making architectural and domain-specific decisions, evaluating generated results, and ensuring that the resulting software satisfies its functional and non-functional requirements ([Ndiaye et al. 2025](references.md#ref-ndiaye2025genai); [Treude and Gerosa 2025](references.md#ref-treude2025humanai)).

Two observations from the reviews discussed above motivate a separate analysis of embedded systems. First, both reviews indicate that general-purpose models face difficulties in specialized domains: Hou et al. note that several software engineering domains, including safety-critical systems, lack open datasets, which hinders the application of LLMs in them ([Hou et al. 2024](references.md#ref-hou2024llmse)), and Madani et al. report that general-purpose models struggle in niche or regulated domains ([Madani et al. 2025](references.md#ref-madani2025sdlc)). Second, the classification of software engineering activities and tasks used by Hou et al. does not include embedded firmware development as a distinct category ([Hou et al. 2024](references.md#ref-hou2024llmse)), and both reviews mention computational cost as an obstacle in resource-constrained settings ([Hou et al. 2024](references.md#ref-hou2024llmse); [Madani et al. 2025](references.md#ref-madani2025sdlc)). These points suggest that the general findings on generative AI cannot be assumed to transfer directly to microcontroller firmware, which is the subject of the second part of this thesis.

While the previous sections have examined the capabilities, applications, and limitations of generative AI in general software engineering, embedded firmware development introduces additional constraints arising from the close interaction between software and physical hardware. Section <a href="05-embedded-fundamentals.md#subsec-microcontroller-fundamentals">5</a> therefore first introduces the hardware and firmware concepts that are required, and Section <a href="06-genai-firmware-development.md#sec-genai-firmware">6</a> then examines how generative AI can be applied to firmware development for microcontrollers and how hardware architecture, resource constraints, platform heterogeneity, and physical validation affect the reliability of AI-generated code.

---

<p align="center">

[← 3 Mechanics and Operational Pipeline of Large Language Models](03-llm-mechanics.md) &nbsp;|&nbsp; [Contents](README.md) &nbsp;|&nbsp; [5 Embedded Systems, Microcontrollers, Hardware, and Firmware Fundamentals →](05-embedded-fundamentals.md)

</p>
