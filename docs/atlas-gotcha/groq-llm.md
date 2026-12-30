# Brief: Groq LLM provider

Status: approved by owner; tracked in AyushBhujade/Interview-Copilot#1.

Owner request: use a Groq API key for the LLM while keeping Ollama available.

## ATLAS

### Architect

- Add Groq as an opt-in LLM provider in Settings and retain Ollama as the offline default.
- Reuse the existing cloud-provider and desktop keychain flows. Never store the key in source,
  preferences, or logs.
- Selecting Groq sends the relevant conversation and document context to Groq and may incur costs.
- Out of scope: changing speech-to-text, removing Ollama, or changing other providers.

### Trace

1. The user selects Groq, saves their key locally, loads available models, and saves a model choice.
2. The desktop app passes the key to the local backend in memory for the active session.
3. The backend streams Groq responses and reports errors without exposing the key.

### Link

- Reuse the existing provider catalog, preferences, session key handling, and cloud-model settings.
- Implement Groq chat streaming and model listing using the existing cloud-provider infrastructure
  where appropriate, after checking the provider's current API contract.
- Keep the UI independent of Electron and preserve existing providers.

### Assemble

1. Track the work in a GitHub issue with required labels, milestone, and acceptance criteria.
2. Write focused tests for provider discovery, model listing, streaming, errors, and key routing.
3. Implement and register the Groq provider and model catalog; update related documentation.
4. Run targeted tests and report any live-provider verification that could not be performed.

### Stress-test

- Check missing and rejected keys, rate limits, malformed responses, cancellation, and streamed output.
- Verify model choice persists and the key follows the existing ephemeral session flow.
- Confirm Ollama remains usable offline and other providers still work.
- Do not send real conversation or document data during validation without explicit consent.

## GOTCHA

- **Goals:** allow users to select Groq instead of Ollama for LLM responses.
- **Orchestration:** issue and owner approval; tests; implementation; documentation; verification.
- **Tools:** existing .NET and pnpm test tooling; mocked HTTP for automated tests.
- **Context:** FR-15 and the existing BYOK cloud-provider and desktop keychain flows.
- **Heuristics:** explicit opt-in, no secret logging, and no hard-coded default model assumption.
- **Args:** the user enters their key through the desktop UI and chooses an available Groq model.

## Owner decisions

- Keep Ollama available and the default for new installations; select a Groq model from the provider's model list.
- Track the work in AyushBhujade/Interview-Copilot#1.

## What we adjusted

- Reused the OpenAI-compatible streaming and model-listing implementation with Groq's separate
  endpoint and provider identity.
- Unit, integration, and architecture tests passed, as did the targeted UI test and type-check.
  The full solution test was blocked by existing high/critical Aspire dependency advisories.
- No live Groq request was made; model availability and responses require validation with a user's key.
