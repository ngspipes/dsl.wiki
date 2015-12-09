##  NGSPipes DSL

The NGSPipes DSL is a domain specific language for describing pipelines. The syntax is described following a EBNF notation alike. 

Thus, in a pipeline it must be defined the repository, i.e., where are all the information necessary with respect to the available tools, and the kind of repository. Each pipeline is composed by the execution of one or more tools. 

``pipeline: ’Pipeline’ repositoryType repositoryLocation ’{’ (tool)+ ’}’ ;``


