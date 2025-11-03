# GitHub App webhook

## Registering a new GitHub App

1. Go to **_Settings_** by clicking your profile icon and select 'Settings'.
2. Go to **_Developer settings_** in the left sidebar (at the bottom).
3. In **_GitHub Apps_** select to create a new app.
   1. give it a name
   2. enter "https://example.com" as website name (required)
   <!-- TODO: link to ngrok (or similar) setup -->
   3. Go to the **Webhooks** section. Ensure _Active_ is checked and add your webhook URL
   4. Set the secret; use a password generator to be on the safe side
4. In the **Permissions** section, expand the repository dropdown; assign the following permissions:

   | permission     | access         |
   | -------------- | -------------- |
   | `Pull request` | Read and write |
   | `Issues`       | Read and write |

5. From the events you can now subscribe to (based on the selected permissions) select **Issue comment** and **Pull
   request**
6. Ensure **Only on this account** is selected.
7. Hit create

## Installing the app in a new repository

<!-- TODO: instructions on creation of new repo (probably already done in prev. webhook ex.) -->

1. Go to **_Install App_** and select your account
2. Select _Only select repositories_ and select your private repo.
3. (Check the permissions are OK; `rw` on PR + issues )
4. Hit install

## Making app authenticated API calls

Making API calls on behalf of (authenticated as) a GitHub app consists of: generating a GitHub App JWT and using it to
generate an access token for _a particular installed GitHub App_.

1. Go to **General** and store the _App ID_ for later.
2. Generate a new private key and store in in `./agentic-systems/module_05/your-file.pem`.
3. Generate a new JWT (using bash/python script) (e.g. `eyJ...`)
4. Use the JWT to fetch the installaiton ID of the installed GitHub app and store.
5. Generate a new _access token_ (e.g. `ghs_...` )

## References

- [Registering a GitHub App](https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/registering-a-github-app)
- [Generating a JSON Web Token (JWT) for a GitHub App](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/generating-a-json-web-token-jwt-for-a-github-app)
- [Authenticating as a GitHub App installation](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/authenticating-as-a-github-app-installation)
