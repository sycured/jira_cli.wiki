Generate an auto-completion file for your shell

Aliases: `g` , `gen`


| argument | specific list of values |
|:--------:|:-----------------------:|
| `shell`  |            x            |

Possible values for `shell` (case sensitive):

- bash
- elvish
- fish
- powershell
- zsh

For example to generate zsh auto-completion and save it to a file:
```shell
jira_cli generate zsh > ~/.zsh/completion/_jira_cli
```