##  NGSPipes DSL

The NGSPipes DSL is a domain specific language for describing pipelines. The syntax is described following a EBNF notation alike. As a programming language, it has some primitive building blocks for the description of data and the processes or transformations applied to them. These primitives are defined by syntactic and semantic rules which describe their structure and meaning respectively. The primitives and the full syntax will be presented in Sections [1](#head1) and [2](#head2), respectively.

###<a name="head1"></a>1. Primitives

The primitives of NGSPipes DSL are  `Pipeline`, `tool`, `command`, `argument` and `chain`. Since a `Pipeline` is composed by the execution of one or more tools, it must be defined the tools repository, i.e., all the information necessary with respect to the available tools. To define this repository in the pipeline it is necessary to identify not only where it is stored, but also the type of storage (localy ou remotely, like github) to know how to process that information.
As an example, consider the following part of a pipeline specification:

```javascript
Pipeline "Github" "https://github.com/ngspipes/tools"{ 
```
In this case, "Github" is the repository type and "https://github.com/ngspipes/tools" is ht location of the tool repository.
The case of being a local repository is very similar. For instance,

```
Pipeline "Local" "E:\ngspipes" {
```
In the previous example, the tool repository in on the directory named as "ngspipes", included on the drive "E:".
Formally,  the pipeline must follow the following grammar:

``pipeline: ’Pipeline’ repositoryType repositoryLocation ’{’ (tool)+ ’}’ ;``

where (tool)+ represents that a pipeline is composed by the execution of one or more tools (notice that, as will be further explained, the tool execution may include the execution of one or more commands included on the tool).




###<a name="head2"></a>2. Full NGSPipes DSL syntax

