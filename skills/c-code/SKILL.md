---
name: c-code
description: >
  Provides C and C++ reference guidance for implementing, refactoring, debugging, and reviewing code.
  Use for C or C++ toolchains, coding style, APIs, memory management, concurrency, embedded MCU development, static analysis, and testing.
---

# C Code Skill

This skill provides reference guidance for maintainable C and C++ code. It covers environment setup, coding style, module organization, API design, memory management, concurrency, error handling, static analysis, and testing.

The existing style profile primarily targets embedded MCU firmware. Apply MCU-specific constraints to bare-metal and RTOS targets; hosted applications must follow their platform and project requirements.

The skill includes:

- [Setup](./setup.md): toolchains, project configuration, builds, debugging, and tests.
- [Rules](./rules.md): categorized C and C++ coding guidance.
- [Templates](./templates/): example C and C++ module interfaces and implementations.



## Rule Retrieval

This skill supplies language and tooling reference knowledge; it does not control the implementation workflow. When another skill, such as `software-implementation`, controls the process, follow that skill's stages and consult this skill for C or C++ guidance.

1. Identify the language, language standard, target platform, and relevant project conventions.
2. Consult [rules.md](./rules.md) and read the directly relevant rules and necessary `See Also` references.
3. Do not load the entire rule collection unless the task requires a broad review.
4. Follow higher-priority instructions and existing project conventions when they conflict with these general recommendations.
5. Apply MCU-specific guidance only when relevant to the target, hardware, and real-time requirements.



## Task to Rule Mapping

| Task | Primary references |
| --- | --- |
| Configure a compiler, build system, debugger, or analysis tools | [Setup](./setup.md), [Static Analysis](./rules.md#static-analysis) |
| Format code or separate logical statement groups | [Formatting](./rules.md#formatting) |
| Name files, types, functions, variables, or macros | [Naming](./rules.md#naming) |
| Add a module, public header, include, or private helper | [Project](./rules.md#project) |
| Design an API, handle errors, timeouts, or cleanup | [Design](./rules.md#design) |
| Work with pointers, buffers, allocation, or numeric types | [Memory and Types](./rules.md#memory-and-types) |
| Change shared state, interrupts, or time-critical operations | [Concurrency and Embedded](./rules.md#concurrency-and-embedded) |
| Add macros, control flow, comments, or documentation | [Code](./rules.md#code), [Documentation](./rules.md#documentation) |
| Add tests or diagnose compiler and analyzer warnings | [Static Analysis](./rules.md#static-analysis), [Test](./rules.md#test) |
