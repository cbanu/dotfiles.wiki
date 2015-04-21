To-Do list:

* add utils.sh utility scripts for:
  * creating symlinks
  * generic sourcing of various configurations (zsh, vim, git, ranger)

* split install.sh script into 'sections' and highlight them properly (bold text, or header indentation)

* create symlinking section in install.sh:
  * for finer control, all symlinking operations to be specified in the install.sh file
  * for each entry, if it doesn't exist, create an appropiate symlink
  * each symlink to be relative to the home folder of the user
  * if the symlink already exists, ensure that it is actually a symlink file and that it points to the proper location
  * simlinking method/function to be added to the utils.sh file

* implement generic sourcing method:
  * source 'script' to be provided for each type of application (zsh, vim, git, ranger, etc)
  * one of the parameters should be a marker that will be searched for in the main configuration file of that application to check whether the source 'code' has been injected or not

* setup vundle as package manager for VIM
* setup antigen as package manager for ZSH
* add ls/la/l aliases for ZSH (manually, no plugin)
* enable vim mode for zsh
