# Welcome to the advent-of-js-and-css-2023 wiki!

## Local set up

### Allow single line commits with `git lg`

This helps in finding the most recent commit from `staging` when you're trying to rebase.

Run the following command in your terminal:

```
git config --global alias.lg "log --color --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit"
```

## Working on a ticket