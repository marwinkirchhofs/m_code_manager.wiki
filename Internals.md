This page outlines a few of the internal concepts, in order to give you a bit of a picture and hopefully streamline reading the code a little. If you are the "I just read the code and make sense of it myself"-person, I highly advise skipping this page. I consider the code to be decently commented (having received much more "criticism" for being overly verbose than for delivering non-understandable code). This page does not contain any information that you wouldn't find in the code.

# Running a Code Manager command

Execution handlers are automatically derived from the command functions. For that, both [main.py](../blob/master/main.py) and [codemanager/code_manager.py](../blob/master/codemanager/code_manager.py) have a `run_code_manager_command(...)` function. The `main.py` function imports and instantiates the corresponding code manager, and passes execution to that object's `run_code_manager_command(...)` function. That is the spot where the command handler is selected (from the naming convention `self._command_<command>`) and finally invoked.

# Command Line Arguments

As explained in [Adding a Code Manager](https://github.com/marwinkirchhofs/m_code_manager/wiki/Adding-a-Code-Manager#frameworkimplementation), the set of valid command line arguments is derived automatically from the existing code managers and their member functions. argparse is used for argument parsing, such that on top of that, argcomplete can be used for generating shell autocompletion. All of that is done in `setup_parser()` in [main.py](../blob/master/main.py), and any new code should go there, if there is no good reason against it.

# Parsing Templates