## add_label

Aliases:
- `al`
- `add-label`

Add a label to an issue

|  argument   | environment variable name | multiple values (comma separated) |
|:-----------:|:-------------------------:|:---------------------------------:|
| `issue_key` |                           |                 x                 |
|   `label`   |       `JIRA_LABEL`        |                                   |

### How to add the same label to multiples issues
```shell
export JIRA_LABEL=Security
jira_cli issue add_label SYY-1025,SYY-1026,SYY-1030,SYY-1035
```

## add_version

Aliases:
- `av`
- `add-version`

Add version to an issue

|    argument    | environment variable name | multiple values (comma separated) |
|:--------------:|:-------------------------:|:---------------------------------:|
|  `issue_key`   |                           |                 x                 |
| `version_name` |    `JIRA_VERSION_NAME`    |                                   |

### How to add the same version to multiple issues

```shell
export JIRA_VERSION_NAME=v1.0.0
jira_cli issue add_version SYY-1025,SYY-1026,SYY-1030,SYY-1035
```

## create

Alias: `c`

Create an issue

|       argument        | environment variable name | required |
|:---------------------:|:-------------------------:|:--------:|
|     `issue_type`      |                           |    x     |
|    `issue_summary`    |                           |    x     |
|  `issue_description`  |                           |    x     |
| `reporter_account_id` |                           |    x     |
|   `issue_priority`    |                           |          |
|     `project_key`     |    `JIRA_PROJECT_KEY`     |    x     |

To have the list of `issue_priority`, you have to use: `jira_cli issue list_priorities`

The default value for `issue_priority` is the one defined in Jira.

## list_priorities

Alias: `lp`

List issue priorities

## list_types

Alias: `lt`

List issue types for this project

|   argument    |
|:-------------:|
| `project_key` |

## remove_label

Aliases:
- `rl`
- `remove-label`

Remove a label from an issue

|  argument   | environment variable name | multiple values (comma separated) |
|:-----------:|:-------------------------:|:---------------------------------:|
| `issue_key` |                           |                 x                 |
|   `lsbel`   |       `JIRA_LABEL`        |                                   |

### How to remove the same label from multiple issues

```shell
export JIRA_LABEL=Security
jira_cli issue remove_label SYY-1025,SYY-1026,SYY-1030,SYY-1035
```

## remove_version

Aliases:
- `rv`
- `remove-version`

Remove a version from an issue

|    argument    | environment variable name | multiple values (comma separated) |
|:--------------:|:-------------------------:|:---------------------------------:|
|  `issue_key`   |                           |                 x                 |
| `version_name` |    `JIRA_VERSION_NAME`    |                                   |

### How to remove the same version from multiple issues

```shell
export JIRA_VERSION_NAME=v1.0.0
jira_cli issue remove_version SYY-1025,SYY-1026,SYY-1030,SYY-1035
```

## show_fixversions

Aliases:
- `sfv`
- `show-fixversions`

List all fix versions for a specific issue

|  argument   |
|:-----------:|
| `issue_key` |