Create a `.env` file in your parent project directory with the following variables:
- JIRA_DOMAIN: _my_jira.atlassian.net_
- JIRA_USER: _my_email_address_
- JIRA_USER_ACCOUNT_ID: _output from `jira_cli user get_account_id my_email_address`_
- JIRA_TOKEN: _my_api_token_

If you work all-time on the same project, you can also set:
- JIRA_PROJECT_KEY: _my_project_key_
- JIRA_PROJECT_ID: _output from `jira_cli project get_id my_project_key`_

## Dotenv way

After, you can use a tool like [dotenv](https://github.com/motdotla/dotenv) or a zsh plugin like [ohmyzsh plugin dotenv](https://github.com/ohmyzsh/ohmyzsh/blob/master/plugins/dotenv/dotenv.plugin.zsh) to load this file automatically.

For example, on my setup, it's like: `/Volumes/CS/companyname/.env`

Every `git clone` is in this folder `/Volumes/CS/companyname/` so no issue about putting the .env file in git (the thing that you need to avoid).

## Shell config file way

### Linux and macOS
For example inside `~/.bashrc` or `~/.zshrc`

```shell
export JIRA_DOMAIN="my_jira.atlassian.net"
export JIRA_USER="my_email_address"
export JIRA_USER_ACCOUNT_ID="output from jira_cli user get_account_id my_email_address"
export JIRA_TOKEN="my_api_token"

# If you work all-time on the same project, you can also set:
export JIRA_PROJECT_KEY="my_project_key"
export JIRA_PROJECT_ID="output from jira_cli project get_id my_project_key"
```

#### Check

```shell
env | grep JIRA
```

### PowerShell

For example inside your `C:\Users\username\Documents\PowerShell\Microsoft.PowerShell_profile.ps1` (working with PowerShell 7.2.3)

```powershell
$env:JIRA_DOMAIN = "my_jira.atlassian.net"
$env:JIRA_USER = "my_email_address"
$env:JIRA_USER_ACCOUNT_ID = "output from jira_cli user get_account_id my_email_address"
$env:JIRA_TOKEN = "my_api_token"

# If you work all-time on the same project, you can also set:
$env:JIRA_PROJECT_KEY = "my_project_key"
$env:JIRA_PROJECT_ID = "output from jira_cli project get_id my_project_key"
```

#### Check

```powershell
Get-ChildItem env: | Out-String -Stream | Select-String -Pattern 'JIRA'
```