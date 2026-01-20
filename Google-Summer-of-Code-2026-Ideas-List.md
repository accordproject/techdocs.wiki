## 1. Linter for Concerto [This just a sample from last year]

Write a linter in TypeScript for Concerto Source files. It should make use of existing functionality to validate the Concerto DSL syntax and JSON AST of Concerto model against a set of rules. Rules should be defined in Typescript and which rules are run should be configurable. You may be able to make use of a tool like [Spectral](https://github.com/stoplightio/spectral) as the framework for defining our own rules over the Concerto AST (JSON).

#### Expected Outcomes:
A tool that allow users to:
* Specify the naming of declarations. E.g. all names of scalars should be in camel case.
* Specify the naming of properties, enum cases e.t.c
* Specify which language features can be used. E.g. disallow maps, disallow forward references in regex validators.
* Enforce the use of certain features. E.g. all string properties should have a length validator.
* Enforce the use of @Term decorators on all declarations and properties e.t.c
* All concepts in a namespace should extend a given concept
* All concepts in a namespace must have unique names across multiple namespaces

#### Skills required/preferred: 
Algorithms, Functional programming, Back end development, NodeJS, TypeScript

#### Possible Mentors: 
Jamie Shorten, Sanket Shevkar

#### Expected size of project:
175 hours (medium)

#### Expected difficulty: 
Medium

## 2. Concerto Web Editor

Create a graphical web editor for Concerto files. It can take inspiration from a traditional UML-like editor or a Blockly-like editor or something else.

#### Expected Outcomes:
A tool that allow users to:
* Open and edit a Concerto model on a web page
* Integration into Template Playground

#### Skills required/preferred: 
Web development, TypeScript, d3, React Flow, Blockly, or similar graphical frameworks

#### Possible Mentors: 
Dan Selman

#### Expected size of project:
xx hours (large)

#### Expected difficulty: 
Medium

## 3. Template Logic Support for Playground

Extend Template Playground to support Templates with TypeScript logic.

Related: https://github.com/accordproject/techdocs/issues/479

#### Expected Outcomes:
A tool that allow users to:
* Open and edit templates that contain Template Logic in Template Playground
* Test execution of templates within Playground, submitting requests and seeing responses, state updates and emitted events

#### Skills required/preferred: 
Web development, TypeScript

#### Possible Mentors: 
Dan Selman

#### Expected size of project:
xx hours (large)

#### Expected difficulty: 
Medium

## 4. APAP and MCP Server

Extend and harden the APAP and MCP servers, exposing template operations to MCP clients like ChatGPT, Claude etc.

#### Expected Outcomes:
Improve the testing, quality and functionality of APAP/MCP servers:
* System tests
* Documentation and tutorials for using APAP/MCP with the major MCP clients
* Functional extensions and developer experience improvements

#### Skills required/preferred: 
Backend development: TypeScript, Postgres, MCP

#### Possible Mentors: 
Dan Selman

#### Expected size of project:
xx hours (large)

#### Expected difficulty: 
Medium

## 5. Create a new Concerto runtime for multi platform deployment 

Current Concerto runtime is based in JavaScript. It can run in browser and outside the browser via NodeJS. However getting it run as part of a codebase written in a different language, like C# is very hard. This project aims to port the Concerto runtime to Rust language. Using the flexibility of the LLVM, this port will allow us to embed the runtime to various environments. Moreover, moving the execution out of JS event-loop and garbage collection, we accelerate the slowest parts of the runtime.

#### Expected outcomes:
* Port validation logic to Rust runtime.
* Update and extend the previous year’s GSoC project, concerto-conformance repository to validate the port.
* Publish necessary packages to Cargo.
#### Stretch goals:
* Replace the validation logic in the JS runtime with the Rust code compiled to WASM.
* Extend the port to utility parts of the runtime.
#### Mentors:
Ertugrul Karademir
#### Size:
Long
#### Difficulty:
Hard


### Other possibilities
- Template signing in template-engine
