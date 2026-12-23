<sub>Generative AI-Assisted Embedded Firmware Development: Opportunities, Challenges, and Validation</sub>

<p align="center">

[← 6 Generative AI in Firmware Development for Embedded Microcontrollers](06-genai-firmware-development.md) &nbsp;|&nbsp; [Contents](README.md) &nbsp;|&nbsp; [List of Acronyms →](acronyms.md)

</p>

---

# <a name="sec-conclusion"></a>7 Conclusion

This thesis has shown that generative artificial intelligence represents a powerful tool in the hands of developers who know how to use it effectively. Large Language Models (LLMs), particularly those based on the Transformer architecture, have introduced new possibilities for software development. Their ability to process contextual information and generate sequences of tokens, using mechanisms such as self-attention, allows them to produce text and code in response to user instructions. However, this generation process is based on patterns learned during training and does not guarantee that the resulting information or code will always be correct or reliable. This limitation helps explain why LLMs can sometimes produce hallucinations, inaccurate explanations, or code that does not behave as expected.

In general software development, generative AI can assist developers at several stages of the development process, from understanding requirements and specifications to generating code, explaining existing implementations, writing tests, identifying errors, maintaining software, and performing refactoring. These capabilities can reduce the effort required for certain tasks and support developers in exploring possible solutions. Nevertheless, generative AI should be considered an assistance tool rather than a replacement for programming knowledge and engineering judgment. Developers must maintain a critical approach and verify the generated output, since apparently plausible code may still contain logical errors, security weaknesses, or implementation problems. Systematic literature reviews confirm that the available evidence is concentrated on implementation and testing, and that hallucination, prompt sensitivity, and the need for human-in-the-loop validation are recurring themes ([Hou et al. 2024](references.md#ref-hou2024llmse); [Madani et al. 2025](references.md#ref-madani2025sdlc)).

The application of LLMs to embedded firmware development introduces additional challenges because firmware is closely connected to the hardware on which it runs. Unlike many higher-level software applications, embedded code must take into account the target microcontroller, memory resources, registers, peripherals, communication interfaces, and timing constraints. Furthermore, different manufacturers and platforms provide different architectures, development environments, libraries, drivers, and hardware abstraction layers. For this reason, generating firmware for an ESP32 is not equivalent to generating firmware for an STM32 or another microcontroller. The quality and compatibility of the generated code therefore depend not only on the instructions given to the model, but also on the technical context provided to it. Supplying device-specific documentation, datasheets, reference manuals, header files, and relevant libraries can help the model produce code that is more consistent with the target environment. However, the generated firmware must still be reviewed, compiled, tested, and validated by the developer before being programmed onto the physical board. AI-generated code cannot be assumed to be safe or functional merely because it appears syntactically correct. Regarding the second part of the research question, the reviewed sources agree that successful compilation is not sufficient: the correctness of generated firmware must be established on the target hardware, for example through hardware-in-the-loop testing, and confirmed by human review ([Babiuch and Smutný 2026](references.md#ref-babiuch2026); [Englhardt et al. 2024](references.md#ref-englhardt2024); [NXP Semiconductors 2025](references.md#ref-nxp2025)).

Overall, the analysis presented in this work suggests that generative AI offers significant opportunities for both software and embedded firmware development, while also highlighting the importance of human supervision, technical knowledge, and systematic validation. Its effectiveness in embedded environments depends particularly on the accuracy of the context supplied to the model and on the developer’s ability to evaluate the generated solutions. Since this work is based on a literature review and technical documentation, further experimental investigations would be useful to compare the performance of different LLMs across microcontroller platforms, development environments, and firmware tasks.

Finally, an interesting direction for future research concerns the deployment of artificial intelligence models directly on resource-constrained embedded devices. This raises the question of how increasingly compact models could operate on microcontrollers with limited memory, processing capabilities, and energy resources while still providing useful results. Research into model compression, quantization, and Tiny Machine Learning (TinyML) could contribute to addressing these challenges. Such developments may extend the role of artificial intelligence in embedded systems, moving beyond the use of LLMs as development assistants toward intelligent applications that can operate directly at the edge.

---

<p align="center">

[← 6 Generative AI in Firmware Development for Embedded Microcontrollers](06-genai-firmware-development.md) &nbsp;|&nbsp; [Contents](README.md) &nbsp;|&nbsp; [List of Acronyms →](acronyms.md)

</p>
