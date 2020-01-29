# Accord Project: Google Summer of Code Ideas List
## Language Editors and Environments 
### Accord Project VSCode Extension
**Description**: Develop an extension for editing Accord Project template objects, including functionality for testing, debugging, and improved syntax highlighting. This will drastically reduce the overhead for developers working with legal teams to design and execute smart contract templates. Syntax highlighting with error handling and suggestions will prove a great feature. [Current VSCode extension](https://marketplace.visualstudio.com/items?itemName=accordproject.cicero-vscode-extension)

**Challenges**: Develop expertise in VSCode extension (language server and VSCode API, VSCode shell, syntax highlighting), understand needs of different categories Accord Project users (drafting legal contract text or developers writing smart contract code or both).

**Skills**: [Node.js](https://nodejs.org/en/), [Typescript](https://www.typescriptlang.org/)

**Mentor**: [Jerome Simeon](https://github.com/jeromesimeon)

### Cicero Word Plugin
**Description**: Develop a MS Word Add-in for AP templates. This will provide integration with one of the most used platforms by lawyers. Allowing non-technical users to interact with Accord Project templates in an environment without code will greatly expand the accessibility to the technology.
Initial work was started in this repository: https://github.com/accordproject/cicero-word-add-in

**Learning Objectives**: Develop an advanced MS Word Add-in using React technology.

**Skills**: [React](https://reactjs.org/), [MS Word Add-in API](https://docs.microsoft.com/en-us/office/dev/add-ins/reference/overview/word-add-ins-reference-overview)

**Mentor**: Dan Selman

### Google Docs Extension
**Description**: Similar to the MS Word Add-in, a Google Docs Add-in for AP templates will provide integration with a highly used platform for contract creation. This will further the drive to non-technical users being able to interact with Accord Project templates in an environment without needing to code anything.

**Learning Objectives**: Develop an advanced Google Docs extension using React technology.

**Skills**: [React](https://reactjs.org/), [Google Docs API](https://developers.google.com/docs/api)

**Mentor**: Dan Selman

## Model Editors and Transformation 
### [CiceroMark](https://docs.accordproject.org/docs/markup-cicero) to DOCX
**Description**: Export an Accord Project extended markdown document to MS Word `.docx` format, ensuring that extensions (such as clauses) are preserved upon re-import. This will allow more flexibility and portability with round trip transformation of docx files to markdown and back which contain smart clause templates.

**Learning Objectives**: Model transformation. Advanced JavaScript.

**Skills**: JavaScript

**Mentor**: Jolene Langlinais

### [Concerto](https://www.accordproject.org/projects/concerto/) Model Web Editor
**Description**: 
Description: Build a web class diagram editor that synchronises with a textual domain specific language. An open source example of this can be seen [here](https://start.jhipster.tech/jdl-studio).

**Learning Objectives**: Data Modeling which complies with JSON, XML, Java, Go, Typescript, and Loopback.

**Skills**: [Concerto](https://www.accordproject.org/projects/concerto/), Unified Modeling Language, Data Modeling, [React](https://reactjs.org/)

**Mentor**: Jolene Langlinais

## Language Compilers 
### [WASM](https://webassembly.org/) Compiler for AP Templates
**Description**: Compile the Ergo logic on an AP Template to WASM bytecode

**Learning Objectives**: compilation

**Skills**: System, Compilers

**Mentor**: Jerome Simeon

### Decision Modelling Notation (DMN) to Ergo Compiler
**Description**: https://en.wikipedia.org/wiki/Decision_Model_and_Notation
https://bpmn.io

**Learning Objectives**: Compile DMN models to Ergo code (or bytecode).

**Skills**: System, Compilers

**Mentor**: Jerome Simeon

## Other
### Natural Language Legal Clause Detection
**Description**: Identify instances of Accord Project template text within source CiceroMark documents.

**Learning Objectives**: Fuzzy text matching, entity extraction, natural language processing

**Skills**: Natural Language Processing (NLP), Artificial Intelligence (AI)

**Mentor**: Dan Selman

### Multilingual Legal Clause Support
**Description**: Support legal contracts and clauses in more than one language or jurisdiction

**Learning Objectives**: [I18N](https://en.wikipedia.org/wiki/Internationalization_and_localization), G10N, model extensions, verbalization

**Skills**: JavaScript

**Mentor**: Dan Selman