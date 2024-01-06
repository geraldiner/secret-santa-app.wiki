# Welcome to the advent-of-js-and-css-2023 wiki!

## Local set up

### Allow single line commits with `git lg`

This helps in finding the most recent commit from `staging` when you're trying to rebase.

Run the following command in your terminal:

```
git config --global alias.lg "log --color --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit"
```

### Install dependencies

You need to install dependencies in the `root` directory, `client` directory, and `server` directory.

For the root directory, make sure you're in the root folder:

![image](https://github.com/geraldiner/advent-of-js-and-css-2023/assets/7737386/6e883b0c-0e09-42f0-b83d-0ce83d19e6ce)

The run `npm i`.

For the `client` directory, make sure you're in the client folder:

![image](https://github.com/geraldiner/advent-of-js-and-css-2023/assets/7737386/96b875d9-31f5-48d4-93b3-7d7cf6a2af45)

Then run `npm i`.

For the `server` directory, make sure you're in the server folder:

![image](https://github.com/geraldiner/advent-of-js-and-css-2023/assets/7737386/d979f4b5-c13b-465c-bab1-78a61cedeeb7)

Then run `npm i`.

After installing everything, go back to the root directory and run `npm run start`.

You should see something like this:

![image](https://github.com/geraldiner/advent-of-js-and-css-2023/assets/7737386/ee47fafb-738f-4fac-8fca-5358f8bf4616)

You should be able to go to the frontend site: http://localhost:8080/ and the backend site: http://localhost:4040/

#### Frontend

![image](https://github.com/geraldiner/advent-of-js-and-css-2023/assets/7737386/eaafe6ad-2b39-4a24-9195-0395d6d92513)

#### Backend

![image](https://github.com/geraldiner/advent-of-js-and-css-2023/assets/7737386/2f4e3ab6-1ccd-4314-9a8f-eccfdfa74b95)

If so, everything is working as it should be.

## Working on a ticket