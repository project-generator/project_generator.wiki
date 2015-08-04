Welcome on the wiki pages for the embedded project generator repository. Project generator might be reference here as pgen.

Project generator is now on [pypi - project generator](https://pypi.python.org/pypi/project_generator). You can download it from there or use the github repository as a submodule in your project (a read about submodules [Git submodules](http://www.git-scm.com/book/en/Git-Tools-Submodules)).

The wiki is for pgen v0.7.

## Pgen commands

There are 6 main commands, many of them have subcommands available:
- export - to export a project
- build - to build a project
- list - to list targets, tools or projects
- init - to create a project record from a directory
- clean - to clean generated projects
- import - provide a valid project for extracting mcu definition to yaml format

More description can be found in [[Commands]]

### Start generating

For starters, read our [[Getting started guide | Getting_started]] - how to use pgen for your project using yaml files.

If you are interested in how to interact with pgen in python (use it in your module), please look at internal design documentation [[Design document | Design_document]]

### Want to add a new target?

Look at the project generator definitions, which can be found on [pgen definitions repo](https://github.com/project-generator/project_generator_definitions). There's Readme file which describes all details.

### Contact us

If you have not find all relevant information, your project does not work, or anything related to this project, create an issue here on github.

EnjoY!

