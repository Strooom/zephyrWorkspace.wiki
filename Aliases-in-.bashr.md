## Virtual Environment Activation
In order to be able to run west commands from the terminal, it is required to 'activate' the python environment which has west installed. To make it simple I have added an alias to .bashrc so there is an easy command to do just that : 

```alias activate='source ~/projects/zephyr/venv/bin/activate'```

This command has an absolute path, so runs from anywhere.

## West Command Completion
Further, west allows 'autocompletion', which can be handy especially if you can't remember the exact boardname. This alias enables west autocompletion : 

```alias westcomplete='source zephyr/scripts/west_commands/completion/west-completion.bash'```

This command sources a script which is found in the zephyr folder **under your workspace**, so it must be run from the root of the workspace.