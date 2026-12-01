# Run program

- Download and install [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0).
- Create an account on [OpenRouter.ai](https://openrouter.ai/), then get an [API key](https://openrouter.ai/keys).
- In project folder, create `appsettings.Local.json`:

  ```json
  {
    "LLM": {
      "ApiKey": "YOUR_OPENROUTER_API_KEY",
      "Model": "anthropic/claude-sonnet-4-20250514",
      "BaseUrl": "https://openrouter.ai/api/v1"
    }
  }
  ```

- Keep API key private. `appsettings.Local.json` is ignored by Git.
- Open terminal in project folder; run:

  ```powershell
  dotnet restore
  dotnet run
  ```
