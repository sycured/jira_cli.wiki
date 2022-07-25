## add_user

Aliases:

- `au`
- `add-user`

Adds a user to a group

|   argument   |
|:------------:|
| `account_id` |
|  `group_id`  |

## create

Aliases:

- `c`

Create a group

| argument |
|:--------:|
|  `name`  |

## delete

Aliases:

- `d`
- `del`
- `rm`

Delete a group

|  argument  |
|:----------:|
| `group_id` |

## find

Aliases:

- `f`
- `fd`

| argument |
|:--------:|
| `query`  |

## list_groups

Aliases:

- `lg`
- `list-groups`

|   argument    | required | default value |
|:-------------:|:--------:|:-------------:|
|  `start_at`   |          |       0       |
| `max_results` |          |      50       |

## list_users

Aliases:

- `lu`
- `list-users`

|      argument      | environment variable name | default |
|:------------------:|:-------------------------:|:-------:|
|     `group_id`     |      `JIRA_GROUP_ID`      |         |
| `include_inactive` |                           |  false  |
|     `start_at`     |                           |    0    |
|   `max_results`    |                           |   50    |


## remove_user

Aliases:

- `ru`
- `remove-user`

|   argument   | environment variable name |
|:------------:|:-------------------------:|
| `account_id` |                           |
|  `group_id`  |      `JIRA_GROUP_ID`      |
