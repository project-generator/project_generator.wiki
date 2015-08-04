<a name='Commands'/>
### Commands

There are 6 main commands, many of them have subcommands available:
- export - to export a project
- build - to build a project
- list - to list targets, tools or projects
- init - to create a project record from a directory
- clean - to clean generated projects
- import - provide a valid project for extracting mcu definition to yaml format

It's advised if you are having problems with any commands, turn on the debug messages to see what is going on, that helps also for reporting bugs.

### export

Export defined projects.

Arguments:

- -f - Projects.yaml file path
- -p - The name of the project you want to export. If not specified, all projects within projects in the projects.yaml are exported
- -t - The tool name (uvision, iar and so on). If not specified, tools are checked in records (tool_supported).
- -b - Build the exported project. Not every tool supportes building a project
- -defdir - The pgen definitions directory, to overwrite the default pgen definitions. Useful when you have your own clone of pgen definitions (for example when adding new targes/mcu), pgen uses the specified clone.
- -c - Copy all files defined for a project to exported directory

### build

This command currently exports first a project, then builds it. Not all tools supports building.

Arguments:
- -f - Projects.yaml file path
- -p - The name of the project you want to build. If not specified, all projects within projects in the projects.yaml are built
- -c - copy sources (as it exports first, this is used for exporing prior building)

### list

List targets, tools or projects.

Arguments:
- targets - list all targets pgen currently supports
- tools - list all tools pgen currently supports
- projects  - list all projects the repository supports (requires -f argument specified)
- -f - project file (projects.yaml). It's used to check projects. Not required for commands like list targets or tools (there are defined in pgen)
- -u - no unicode characters

### init

If you want pgen support for a project, this is the command to use. Init scan the repository for files and creates 2 yaml files. The main project file (projects.yaml) and a project yaml file. In the project yaml file , there are all sources/includes and other project related settings which pgen finds in the repository. This creates valid pgen project file if a folder contains one valid project. In case there are many, this command can serve at least as a guidance, the edit yaml file accrodingly to a folder structure to split projects.

Arguments:
- -name - The project name
- -tar - The target name for the project
- -dir - The directory selection for scanning (defualt is None, scan all within a directory pgen is executed)

### clean

This command removes pgen related files and folders. If pgen generates data to various folders (for example per project a directory somewhere), this command will remove those folders.

Arguments:
- -f - the main project yaml file
- -p - the project name which should be cleaned (removed)
- t - the tool name (if not specified, tools are taken from tools_supported)

### import

This command is used for adding a new mcu to pgen definitions, or expanding current mcu by supporting a new tool. It requires a template file (a project file)

Arguments:

- -mcu - Mcu name used for the name of the created yaml file and mcu name inside yaml file
- -t - Tool, which tool is this mcu for.
- -f - The project file to be parsed for the mcu info. For example for IAR it's .ewp file, uvision .uvproj file, .coproj for coide. Pgen exports required mcu definition to yaml.

