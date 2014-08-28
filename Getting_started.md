Firstly, create a tools directory in your project root. Navigate inside tools, where you clone this repository.  You can create a submodule within your current project. To read more about submodule,  visit link or look at the example provided : [Git submodules](http://www.git-scm.com/book/en/Git-Tools-Submodules)

Clone the repository to tools directory:
<pre>
project/tools> git clone https://github.com/0xc0170/project_generator.
</pre>
This is how the directory tree for project generator should look like
<pre>
+---project
    +---folders
    +---tools
        +---project_generator
        +---records
</pre>

There is the folder records. What does it include? There should be defined records for projects.

What is it record?

Record is YAML file which describes a project as a list of modules. There should be a file with a project/all projects. Each project has own record, to describe requirements for the project. The project consists of modules.
A module is a list of files, which share same attributes.

Projects list file
It defines all projects available for repository. It can consist of one or more projects. Each project includes other records - one project definition file and many modules.

Project definition file
This is a unique record file. It defines specific attributs for specified project.

A module file
This is a file which defines a module. A module is bunch of files with common attributes. For instance, if there are target specific files, we can create a new module named target_specific.yaml file and define all attributes specific for that module.

Once you set up records (list of projects, project file and modules), start using export script to generate projects.

### How to generate a project

There's main file export.py, whaich accepts arguments. For more help, type export.py --help, to see all available options.

Available arguments for export.py are :
<pre>
"-f", "--file", help="YAML projects file")
"-p", "--project", help="Project to be generated")
"-i", "--ide", help="Create project files for toolchain (uvision by default)")
"-l", "--list", action="store_true", help="List projects defined in the project file.")
</pre>

The parameter --file sets the project file, which defines a project/or list of projects to be generated. To select only one project to generate, use also -p argument.

For instance, to generate all projects within projects.yaml file, run it as follows:
<pre>
project/tools>python project_generator/export.py -f records/projects.yaml
</pre>

The projects are genereted in the root directory, under the generated_projects.

### More information
For further information, how to add a new MCU, a new IDE, how to write new record for a project, or how data are parsed, look at the other available wiki pages.

Sharing is caring - If you find an issue, any limitation, or possible improvements, please report it here on github. Any feedback is appreciated !
