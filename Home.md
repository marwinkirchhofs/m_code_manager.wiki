Welcome to the m_code_manager wiki!

This project is both a framework and a collection of workflows. However, the respective parts of the documentation should be available where they are needed at a particular moment. Therefore, it is split up in four parts (from high-level to low-level):

* functionality concept - structure of the command line interface, capabilities  
  where to find: README
* documentation per code manager - the workflow and project structure for every implemented language-specific code manager  
  where to find:
    * short descriptions per command/subcommand - `-h/--help` cli messages
    * language-specific project structure/workflow - language-specific git wiki entry
* how to add a language-specific code manager (for your own purpose or as a future PR)
  where to find: corresponding wiki page (TODO: once it exists, link to that, if possible)
* how to contribute/how the code works - overview on the internal code flow, meant to make reading the code a little more straightforward  
  where to find: wiki page

(Future:) This wiki does not only contain information on how the code works, but also on how to use the project. For that reason, it might be nice for some to also have the documentation available locally. For that purpose, the git repo to edit the documentation is added to the main repo as a subrepo in ´doc´. It can be built (and retrieved, if it is not there) by running `make doc`.