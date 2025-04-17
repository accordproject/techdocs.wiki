The team also spent time reviewing the existing AP technology stack and repositories and discussed their maintenance status. The team concluded that we need more focus on a smaller set of core repositories, while peripheral repositories with low maintainer/contributor participation will be deprecated and moved to the archive status.

| Repository | Function | Notes | Status |
| :---- | :---- | :---- | :---- |
| concerto | Data modelling and schema language |  | Invest |
| concerto-codegen | Code generation for Concerto data models |  | Invest |
| template-archive | In-memory representation of a template archive and ability to serialize to/from zip and directory structure |  | Invest |
| template-engine | Merge engine that combines template mark plus data JSON to produce agreement mark JSON. |  | Invest |
| vscode-web-extension | VS Code Web Extension for Concerto | Needs to be updated to support Template Archives and Template Engine | Invest |
| Portability / Platform Support |  | Dockerization of APAP server and CLIs. Research into supporting more languages. | Invest |
| Accord Project Agreement Protocol | REST API and Reference Implementation that wraps Template Archive and Engine |  | Invest |
| Template Playground |  | Add support for template archives and trigger | Invest |
| TemplateMark |  |  | Maintain |
| AgreementMark |  |  | Maintain |
| Models Repo |  | Move to APAP RI? | Maintain |
| markdown-transform/markdown-transform |  |  | Maintain |
| markdown-transform/markdown-template |  |  | Maintain |
| markdown-transform/markdown-cicero |  |  | Maintain |
| markdown-transform/markdown-cli |  |  | Maintain |
| markdown-transform/markdown-html |  |  | Maintain |
| markdown-transform/markdown-it-cicero |  |  | Maintain |
| markdown-transform/markdown-it-template |  |  | Maintain |
| markdown-transform/markdown-pdf |  | Superseded by tools like [Docling](https://github.com/docling-project/docling) | Deprecate |
| markdown-transform/markdown-word |  | Superseded by tools like [Docling](https://github.com/docling-project/docling) | Deprecate |
| markdown-transform/markdown-slate |  | Not relevant given that Web Components is deprecated | Deprecate |
| Template Studio |  | Replaced by Template Playground | Deprecate |
| Web Components |  | Don’t have maintainer | Deprecate |
| MS Word Plugin |  | Don’t have maintainer | Deprecate |
| Yeoman Gen |  | Move into the CLI? | Deprecate |
| QLDB |  | Don’t have maintainer | Deprecate |
| Corda |  | Don’t have maintainer | Deprecate |
| Fabric |  | Don’t have maintainer | Deprecate |
| Template Repository (old templates) |  | Move to APAP RI? | Deprecate |