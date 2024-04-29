The project aims to simplify the task of adding a new code manager (or new commands to an existing code manager) as simple as possible. For that purpose, the framework has an engine for interpreting templates, and an automatic system for parsing command line arguments into code manager member function calls, without the developer having to add any code in between. Additionally, the set of valid cli arguments/options is derived automatically from the implemented code managers. Inherently, that holds for command line autocompletion as well (since all of that is argparse/argcomplete).

The automation heavily relies on naming conventions, both for file names and for top-level code manager methods. Therefore follow these carefully.

# File Structure

The repo contains two directories in which new code manager code is supposed to go. One of them contains all language-specific code managers, the other one contains all templates that any code manager might use. There are ideas to also allow a local file location outside the repo, but nothing is done in that direction at this point.

* `codemanager` - language-specific code managers, with the naming convention `<lang>_code_manager.py`
* `templates` - subdirectories for each language, with the naming convention `<lang>/template_<template_identifier>`

# Framework/Implementation

The easiest way of showcasing might be explaining an example, something like a "minimum working code manager". Suppose we wanted to add a code manager for assembly language, because why wouldn't you? (whichever assembly language you like most, or just a generic code manager) Anyways, according to the file structure, the necessary file would be `codemanager/asm_code_manager.py` (I'll make the language identifier 'asm' instead of 'assembly' for the sake of laziness). That file could look like that:

```python
import code_manager

LANG_IDENTIFIERS = ["assembly"]

class AsmCodeManager(code_manager.CodeManager):
    PLACEHOLDERS = {
        'REG_MAX':           15
    }

    def __init__(self):
        super().__init__("asm")

    COMMAND_DESC_PROJECT = "create an assembly project"
    SUBCOMMAND_DESC_PROJECT_X86 = "create a project in x86 assembly"
    SUBCOMMAND_DESC_PROJECT_RISCV = "create a project in riscv assembly"

    def _command_project(self, subcommand=["x86", "riscv"],
                app_name, bit64=False, **kwargs):
        s_target_file = "main.asm"
        if self._check_target_edit_allowed(s_target_file):
            template_out = self._load_template(f"main_{subcommand}")
            self._write_template(template_out, s_target_file)
```

For this example, we would also need `templates/asm/template_main_riscv` and `templates/asm/template_main_x86` (only showing `_riscv` here):

```assembly
add     x_T_REG_MAX_T_,x1,x2
```

Adding these two files would immediately allow us to run:

* `m_code_manager asm project riscv --bit64`
* `m_code_manager assembly project x86`

So what happens here in detail and why?
* `import code_manager` - the obvious one (you wouldn't need it at this point, but the `codemanager` directory is also added to the python path by `main.py`)
* `LANG_IDENTIFIERS` - optional list of strings which act as aliases to the file name-derived language identifier. This list is the reason that we can also run `m_code_manager assembly ...`, instead of `m_code_manager asm ...`
* `class ...(code_manager.CodeManager):` - The main purpose of the generic base class is to set up the template parsing ecosystem:
    * define `self.TEMPLATES_ABS_PATH` - a constant that points to this code manager's language-specific template directory in the file system
    * define methods like `_load_template` and `_check_target_allowed`, which help when applying templates (see below)
    * define `run_code_manager_command`, which is the API that the front-end ALWAYS calls after parsing command line arguments and options (see TODO link to code internal documentation)
    * it can hold commands that would be the same for (almost) all code managers, or at least very similar, like setting up a git repo and generating gitignores
* `PLACEHOLDERS` - dictionary specifying placeholders that might occur in the language-specific templates, and how to replace them. The format for the keys here is "human-readable", thus without the leading and trailing `_T_` that you add in the template file (TODO: link). The matching is still case-sensitive!
* `super.__init__("asm")` - The base class needs the language name for correctly setting up `self.TEMPLATES_ABS_PATH`. I haven't found a way to do that completely automatically, such that one would not have to add any code for that at all. So either you pass the file name for parsing, or you just accept this one redundancy of having to pass the language name manually. The code effort is about the same, so I chose the more 'intuitive' way.
* `(SUB)COMMAND_DESC_PROJECT(_*)` - Provide `-h/--help` messages to appear at the various hierarchical stages of the command. For instance, `m_code_manager asm command -h` would yield `COMMAND_DESC_PROJECT`, and so forth for the subcommands "x86" and "riscv". The variables are optional, if they are not present, the corresponding message will simply be empty.
* `_command_project(...)` - define the handler that will eventually take care of `m_code_manager asm command ...`. The only thing you have to obey is the naming convention `_command_<command>`
    * `subcommand=["x86", "riscv"]` - add subcommands to the argument parser. The subcommand will become a required command line argument. The intended usage of `subcommand` is to define different flavors of basically the same command, which in the first place means that all subcommands will share the same command line options. If subcommands are not needed in a command handler, you need to not specify a function argument `subcommand` at all.
    * `app_name` - creates a command line option `--app_name <app_name>`. Since no default value is given, the option will be a required one (meaning the parser will throw an error if the option is not specified)
    * `bit64=False` - creates a command line option `--bit64`. Since a default argument is given, the option is not required. Additionally, because the default argument is a `bool` type, the option will be a `store_true`/`store_false` option - depending on the default value - which doesn't expect a parameter. Thus, in this case, not specifying `--bit64` will result in `bit64=False`, and vice versa if you do specify `--bit64`. The example here represents an implementation that defaults to a 32-bit ISA, with support for using 64-bit instructions instead.
    * `**kwargs` - In the general case, the args that are passed to the command handler still contain all the command line arguments, which include the fields for language, command, and potentially subcommand. One way to deal with that would be to remove them before passing the arguments, but that is more prone to inconsistencies and might break with future changes, so just sending them 'into the `**kwargs` void' is easier and appeared more stable (correct me if I overlook something).
* body
    * `self._check_target_edit_allowed("main.asm")` - provides a check if the given target exists (can as well be a directory), and if it does, queries the user if they want to either overwrite it, create a backup and then overwrite it or don't touch the target.
    * `self._load_template(f"main_{subcommand}")` - parses a template (by applying `self.PLACEHOLDERS`) and returns a list of strings that is ready to be written line by line to the output file. The template is only identified by the specific part of its name. Accordingly here, assuming you passed `riscv` as the subcommand, the file `templates/asm/template_main_riscv` would be fetched and processed. The function takes an additional optional argument `dict_placeholders`, in case you want to specify any placeholders specific to this template that for some reason are not in `self.PLACEHOLDERS`. A good reason could be that these arguments are dynamic and are only known at run-time. The format of the key-value pairs is exactly the same as for the class-wide placeholders.  
In the example template above, `_T_REG_MAX_T_` (and only that exact string, but every occurrence) would be replaced by '15'. The resulting line of code would thus be `add     x15,x1,x2` (adding up registers 1 and 2 and saving the result to register 15, if I'm correct)
    * `self._write_template(...)` - write the previously generated list of strings to the intended output file. So here, `templates/asm/template_main` (from the repo file tree) would be parsed, and the result would be written to `main.asm` in the current working directory. One could potentially merge this function into `self._load_template`, but it might be useful at some point to have some post-processing access point of the template before the result gets written out.

# Guidelines

A few things that seem worthwhile to keep when adding or extending code managers. At this point, this is just a one-element list, but I consider it likely that it grows in the future (or that things turn out to not be obvious that I currently do consider as such). Therefore, I found it fitting to dedicate a section to this topic.

* Any code that is generated by a code manager should not utilize `m_code_manager` itself again. This way, generated projects or code can be built/run on other machines as well, regardless of whether or not m\_code\_manager is installed there.