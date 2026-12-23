<p align="center">
  <img src="figures/university_of_pavia_logo.jpeg" width="140" alt="University of Pavia logo">
</p>

<h1 align="center">Generative AI-Assisted Embedded Firmware Development: Opportunities, Challenges, and Validation</h1>

<p align="center">
  <b>Bachelor's thesis</b> · Corso di Laurea in Ingegneria Elettronica e Informatica<br>
  Dipartimento di Ingegneria Industriale e dell'Informazione · Università degli Studi di Pavia<br>
  Academic year 2025/2026
</p>

<p align="center">
  <b>Candidate:</b> Kamdem Kamgain Karl Donald &nbsp;·&nbsp; <b>Supervisor:</b> Prof. Tullio Facchinetti
</p>

<p align="center"><i>Sviluppo di firmware embedded assistito dall'IA generativa: opportunità, sfide e validazione</i></p>

---

## Abstract

The growing adoption of Generative Artificial Intelligence (GenAI) is transforming software development by providing new possibilities for code generation, debugging, testing, and development assistance. However, the application of these technologies to embedded systems introduces specific challenges that distinguish firmware development from general-purpose software engineering.

This thesis presents a literature-based review of the role and potential of Generative AI in software development, with particular emphasis on firmware programming for microcontroller-based embedded systems. It first explores the main applications of Large Language Models (LLMs) throughout the software development process, considering their ability to generate code, assist developers in debugging, and support software verification activities.

The analysis then focuses on embedded firmware development, where software is closely coupled with the underlying hardware. Unlike general-purpose applications, firmware must account for the specific architecture and characteristics of the target microcontroller, including its memory resources, registers, input/output peripherals, timers, interrupts, communication interfaces, and real-time constraints. Consequently, generating syntactically correct code is not sufficient: the generated firmware must also be compatible with the selected hardware platform and correctly interact with its peripherals.

The thesis highlights the differences between the use of Generative AI in general software development and its application to microcontroller firmware programming. Particular attention is given to the importance of developer supervision, hardware-specific knowledge, and verification procedures. Although LLMs can accelerate development activities and assist in producing code, their outputs may contain logical errors, incorrect peripheral configurations, or implementation choices that are incompatible with the target device.

Ultimately, Generative AI represents a valuable support tool for embedded firmware development, but its effective use requires continuous human oversight and a proper understanding of the hardware and software constraints of the target platform.

---

## Contents

| | Chapter |
|:-:|:--|
| 1 | [Introduction](01-introduction.md) |
| 2 | [Generative Artificial Intelligence: Architectural Paradigm Shift](02-generative-ai.md) |
| 3 | [Mechanics and Operational Pipeline of Large Language Models](03-llm-mechanics.md) |
| 4 | [Generative AI in Software Engineering](04-genai-software-engineering.md) |
| 5 | [Embedded Systems, Microcontrollers, Hardware, and Firmware Fundamentals](05-embedded-fundamentals.md) |
| 6 | [Generative AI in Firmware Development for Embedded Microcontrollers](06-genai-firmware-development.md) |
| 7 | [Conclusion](07-conclusion.md) |
|  | [List of Acronyms](acronyms.md) |
|  | [Acknowledgments](acknowledgments.md) |
|  | [References](references.md) |

---

<p align="center"><sub>This repository presents the thesis chapter by chapter in Markdown. Figures are in the <a href="figures">figures</a> folder; citations link to the <a href="references.md">references</a>.</sub></p>
