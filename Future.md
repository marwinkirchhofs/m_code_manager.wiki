# Roadmap
Future Features

- make the documentation available locally as a subrepo of the project repo, alongside with a target/scripting to convert it into a pdf

# Todo
Questions to fix with the current feature set

## main

* how to automatically add/define argparse help strings? Descriptions are taken care off, but there is no final conclusion for help messages. Some options would be
    * just do it the same way as for descriptions, with naming convention-encoded class variables
    * skip command help messages, because after all they are not important and they would just be a short version of the description strings which are already present