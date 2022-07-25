## create

Alias: `c`

Create project

|           argument           |                       default value                       | specific list of values |
|:----------------------------:|:---------------------------------------------------------:|:-----------------------:|
|        `project_name`        |                                                           |                         |
|        `project_key`         |                                                           |                         |
| `jira_project_leadaccountid` |                                                           |                         |
|        `project_type`        |                         software                          |            x            |
|      `project_template`      | `com.pyxis.greenhopper.jira:gh-simplified-agility-kanban` |            x            |

### List of possible values for `project_template`:
```shell
jira_cli project create_project -h
```

## delete_project

Aliases:

- `destroy`
- `destroy_project`

⚠️ Delete a project

ℹ️ Show a confirmation prompt to be sure that you want to delete the project.

|   argument    |
|:-------------:|
| `project_key` |

## get_id

Aliases:

- `gi`
- `get-id`

Get project id

|   argument    |
|:-------------:|
| `project_key` |

## list_features

Aliases:

- `lf`
- `list-features`

List project features

|   argument    |
|:-------------:|
| `project_key` |

## list_versions

Aliases:

- `lv`
- `list-versions`

List project versions

|   argument    | environment variable name |
|:-------------:|:-------------------------:|
| `project_key` |     `JIRA_PROJECT_ID`     |

## new_version

Aliases:

- `nv`
- `new-version`

Create a version for a project

|    argument    | environment variable name |
|:--------------:|:-------------------------:|
| `version_name` |    `JIRA_VERSION_NAME`    |
|  `project_id`  |     `JIRA_PROJECT_ID`     |

## set_feature_state

Aliases:

- `sfs`
- `set-feature-state`

Set project feature state

|    argument     | specific list of values | multiple values (comma separated) |
|:---------------:|:-----------------------:|:---------------------------------:|
|  `project_key`  |                         |                                   |
|  `feature_key`  |                         |                 x                 |
| `feature_state` |            x            |                                   |

Possible values for `feature_state` (case sensitive):

- ENABLED
- DISABLED
- COMING_SOON

### How to set the same state on multiple features

```shell
jira_cli project set_feature_state SYY jsw.agility.releases,jsw.agility.issue_navigator ENABLED
```