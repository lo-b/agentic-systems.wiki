## LangSmith Observability sign up

1. [Sign up](https://smith.langchain.com/) for a LangSmith account:

![langsmith_signup](./assets/langsmith_signup.png)
> 🔥 If you chose the EU WEST data region, add an additional environment variable to `.env`:
> ```env
> LANGSMITH_ENDPOINT=https://eu.api.smith.langchain.com
> ```

2. When going thru the _onboarding_ process the first couple steps can be skipped

![langsmith_onboarding_skip](./assets/langsmith_onboarding_skip.png)

3. When prompted with '_How you would like to start_?', select **Trace an Application**:

![langsmith_onboarding_trace_an_app](./assets/langsmith_onboarding_trace_an_app.png)

4. Generate a new API key

![langsmith_generate_api_key](./assets/langsmith_generate_api_key.png)

5. Copy the created key:

![langsmith_copy_generated_key](./assets/langsmith_copy_generated_key.png)

6. Set `LANGSMITH_API_KEY` to your generated key in your `.env` file.
7. _Optionally_, change the `LANGSMITH_PROJECT` name.
