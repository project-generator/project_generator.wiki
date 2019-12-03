Every project needs a target definition (MCU). This is not included in progen but in project definitons (link in the section below).

Project definitions contain information about target (tool specific). If you receive an error about your MCU not supported, please use `progendef` to get the info needed (it parses valid project file) and submit a pull request.

In future, we might support there CMSIS-Pack or other sources (parsing svd?).

## Want to add a new target?

Target definitions are located in the project generator definitions, which can be found on [progen definitions repo](https://github.com/project-generator/project_generator_definitions). There's Readme file which describes all details.
