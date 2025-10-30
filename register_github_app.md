# Register a GitHub App webhook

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

## References

- [Registering a GitHub App](https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/registering-a-github-app)
