# MathForge

A mathematical computation engine built from scratch in Python.

## Overview

MathForge is a long-term project focused on understanding and implementing the algorithms that power mathematical software. The project is being developed from first principles with an emphasis on algorithm design, symbolic computation, and software engineering.

Rather than relying on existing computer algebra systems, MathForge aims to build the core components of a mathematical engine step by step. Each version introduces a new layer of functionality, gradually progressing from raw text processing to symbolic mathematics and expression evaluation.

## Goals

- Learn algorithms and data structures
- Learn symbolic computation
- Learn software engineering principles
- Build a mathematical expression engine without SymPy
- Develop a foundation for future symbolic mathematics tools

## Current Status

### Version 0.1 — Repository & Foundation

This version establishes the foundation of the project. The focus is on creating the development environment, organizing the repository, and preparing the structure needed for future development.

#### Completed

- [x] Create GitHub repository
- [x] Configure Git and GitHub integration
- [x] Establish local development environment
- [x] Create initial project structure
- [x] Initialize version control
- [x] Create project documentation

## Roadmap

### Version 0.2 — Tokenizer

The tokenizer will convert raw user input into a sequence of tokens that can be processed by later stages of the engine.

#### Planned Features

- [ ] Number token recognition
- [ ] Operator token recognition
- [ ] Parentheses token recognition
- [ ] Variable token recognition
- [ ] Token stream generation

### Version 0.3 — Parser

The parser will transform tokens into an internal expression structure that represents the mathematical meaning of the input.

#### Planned Features

- [ ] Expression parsing
- [ ] Parentheses handling
- [ ] Operator precedence
- [ ] Abstract syntax tree generation

### Version 0.4 — Expression Evaluation

The evaluation engine will compute the value of parsed mathematical expressions.

#### Planned Features

- [ ] Arithmetic evaluation
- [ ] Operator execution
- [ ] Nested expression evaluation

### Version 0.5 — Variables

Variables will allow expressions to reference and store symbolic values.

#### Planned Features

- [ ] Variable definition
- [ ] Variable lookup
- [ ] Variable substitution

### Version 0.6 — Simplification Engine

The simplification engine will reduce mathematical expressions into cleaner equivalent forms.

#### Planned Features

- [ ] Constant simplification
- [ ] Algebraic simplification
- [ ] Expression reduction

### Version 0.7 — Error Handling

This version focuses on detecting and reporting invalid mathematical input.

#### Planned Features

- [ ] Syntax validation
- [ ] Parsing errors
- [ ] Evaluation errors
- [ ] User-friendly error messages

### Version 0.8 — Testing Framework

Testing infrastructure will be introduced to verify correctness and reliability.

#### Planned Features

- [ ] Unit tests
- [ ] Tokenizer tests
- [ ] Parser tests
- [ ] Evaluation tests

### Version 0.9 — Command-Line Interface

A command-line interface will provide a user-facing way to interact with the engine.

#### Planned Features

- [ ] Interactive prompt
- [ ] Expression input
- [ ] Result display
- [ ] Error reporting

### Version 1.0 — Stable Mathematical Expression Engine

The first major release of MathForge will integrate all previous components into a complete mathematical expression engine.

#### Planned Features

- [ ] Stable tokenizer
- [ ] Stable parser
- [ ] Stable evaluation engine
- [ ] Variable support
- [ ] Simplification support
- [ ] Testing coverage
- [ ] Command-line interface

## License

This project is licensed under the MIT License.

