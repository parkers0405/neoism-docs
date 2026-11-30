# Providers

Neoism builds its provider and model catalog from [Models.dev](https://models.dev), caches that catalog locally, and applies Neoism's runtime support and your connection state before presenting usable models.

A provider needs both a runtime adapter Neoism can execute and, when required, a usable connection.

## Connect a provider

Run `/connect` in an agent pane. Neoism opens a staged provider flow:

1. Choose a provider from **Popular** or the full provider catalog. Connected providers show a checkmark.
2. Choose one of the provider's authentication methods.
3. Enter an API key/token or complete the OAuth browser flow.

The same flow can disconnect a provider or replace its stored credential. Depending on the provider, Neoism may offer an API key, OAuth browser flow, pasted OAuth token, subscription flow, or environment connection.

Stored credentials live in Neoism Agent's local `auth.json`. On Unix it is written with mode `0600`; on Windows Neoism attempts an owner-and-SYSTEM-only ACL. Connecting again replaces the provider's stored credential, and removing the connection deletes it.

## Environment connections

Models.dev supplies standard environment variable names. A non-empty declared variable can make a provider available without storing another credential:

```sh
export ANTHROPIC_API_KEY="your-key"
export OPENAI_API_KEY="your-key"
```

Environment variables are read by the Neoism Agent process. Restart the agent server if its process started before the variable was exported. Do not commit keys to tracked shell files.

## Authentication methods

Neoism includes explicit handling for several provider families:

| Provider family | Connection forms |
|---|---|
| Catalog API providers | API key and OAuth token when advertised. |
| OpenAI | API key and OpenAI OAuth/Codex subscription flow. |
| GitHub Copilot | Device-code authorization and provider-specific variants. |
| Claude Code | Subscription bridge credentials. |
| xAI | API key plus the xAI OAuth flows returned by the server. |

The exact methods returned in the picker are authoritative because provider support can change independently of a Neoism release.

## OpenAI API and Codex subscription limits

An OpenAI API-key connection and an OpenAI OAuth/Codex subscription connection can expose different context limits for the same model. Neoism applies subscription-specific limits to GPT-5.4/5.5/5.6 and GPT-6 models, including Sol (`gpt-5.6-sol`) and Astra (`gpt-6-astra`), without shrinking regular API-key model limits. Request metadata follows the selected connection, not simply the presence of `OPENAI_API_KEY`.

Automatic compaction defaults to 65% of the effective context window, capped by input/output headroom. Subscription tokens still consume context; zero displayed API-style token cost does not mean unlimited context or unlimited subscription usage. See [[Compaction]] for the limits, calculation examples, percentage overrides, and bypass controls.

## ChatGPT Business sign-in: organization restricts access

When connecting through `/connect` > **OpenAI** > **Sign in with ChatGPT**, a Business workspace can fail while personal accounts work. The OpenAI authorization page may show this exact error, even when the OSS plan-usage switch is already enabled:

```text
error_code: 3p_delegated_access_policy_denied
Authentication Error
Your organization restricts access to this open-source app. Ask your admin to review Global Admin Console → External access → All Open Source Software (OSS) → Use ChatGPT plan. Plan, workspace, and individual app restrictions also apply.
```

The following admin checks resolved this issue for a Neoism user using direct **Sign in with ChatGPT**. Business accounts are not categorically unsupported, and switching to legacy Codex authentication is not required for this fix. The report confirmed the procedure worked, but did not identify which individual setting was responsible.

1. As a **global admin**, open [OpenAI Admin Console > External access](https://admin.openai.com/external-access) and select the organization that owns the user's Business workspace. A workspace owner or admin does not automatically have global-admin permissions.
2. Under **Tenant settings > External access**, review **All Open Source Software (OSS)**. Confirm **Use ChatGPT plan** is **Allowed**, and separately check that **Identity** sign-in is allowed. Review organization defaults and any applicable application-specific restrictions; allowing plan usage alone does not override an identity restriction.
3. Select the **Business workspace > Usage limits > ChatGPT plan > Usage in other services > Edit**. Check the saved sharing percentage. If it is zero, choose an organization-approved nonzero allowance, select **Apply**, then **Save changes**. This workspace limit is separate from the tenant-level OSS permission.
4. If the user previously connected Neoism, check **ChatGPT Settings > Usage** for a disabled plan-usage setting or an app limit. Usage-based Business members require permission to use workspace credits and an available workspace balance; Standard and Premium members have included allowance subject to the workspace controls.
5. Start a fresh `/connect` > **OpenAI** > **Sign in with ChatGPT** attempt in Neoism and select the same Business workspace. Complete the user's consent flow; admin approval does not connect the account on their behalf.

See [OpenAI's Business admin setup instructions](https://learn.chatgpt.com/docs/sign-in-with-chatgpt#admin-controls-for-business-admins), [Business plan usage and troubleshooting](https://help.openai.com/en/articles/20001542-using-your-chatgpt-plan-in-other-apps-and-sites), and [tenant permissions](https://help.openai.com/en/articles/12289294-managing-your-tenant-in-admin-console). The matching upstream report is [Pi issue #10953: OpenAI login fails with ChatGPT Business, but legacy Codex login works](https://github.com/earendil-works/pi/issues/10953); a November 30, 2026 comment reports successful direct login after enabling organization-level access using OpenAI's admin instructions.

If the saved permissions and limits allow access but a fresh attempt still fails, contact [OpenAI Support](https://help.openai.com/en/articles/6614161-how-can-i-contact-support). Include the organization/workspace, Neoism version, error code, request ID from the failed attempt, time and time zone, and the settings already checked. Do not share authorization URLs, tokens, or credential files. This error alone does not establish whether the remaining cause is a policy restriction or an OpenAI bug.

## Catalog and cache

Neoism fetches `https://models.dev/api.json` and keeps a local cache. The in-process catalog is refreshed on a five-minute window. If refresh fails and a cache exists, Neoism uses that cache.

Advanced overrides:

| Variable | Purpose |
|---|---|
| `NEOISM_AGENT_MODELS_URL` | Replace the Models.dev source base URL. |
| `NEOISM_AGENT_MODELS_PATH` | Load a catalog from a local JSON file. |
| `NEOISM_AGENT_MODELS_FETCH` | Control remote catalog fetching. |
| `NEOISM_AGENT_AUTH_PATH` | Override the stored credential file. |
| `NEOISM_AGENT_AUTH_CONTENT` | Supply an in-memory credential document. |

## Enable or disable providers

```jsonc
{
  "agent": {
    "enabledProviders": ["anthropic", "openai"],
    "disabledProviders": ["openrouter"]
  }
}
```

`enabledProviders` is an allowlist. `disabledProviders` removes matching IDs afterward. IDs come from the catalog and model picker.

## Compatible endpoints

Neoism can connect directly to local OpenAI-compatible servers such as llama.cpp, Ollama, and LM Studio. The runtime loads the GGUF model; Neoism connects to its HTTP API.

```jsonc
{
  "agent": {
    "model": "llama.cpp/qwen3-coder",
    "provider": {
      "llama.cpp": {
        "name": "llama-server (local)",
        "npm": "@ai-sdk/openai-compatible",
        "auth": "none",
        "options": {
          "baseURL": "http://127.0.0.1:8080/v1"
        },
        "discoverModels": true,
        "models": {
          "qwen3-coder": {
            "name": "Qwen3 Coder",
            "toolCall": true,
            "limit": {
              "context": 65536,
              "output": 8192
            }
          }
        }
      }
    }
  }
}
```

`discoverModels` calls `GET /models` and adds the returned model IDs to the picker. Explicit `models` entries override discovered metadata and are recommended for coding models because discovery cannot reliably infer tool calling, reasoning, attachment, or context-window support.

Use `auth: "none"` for a keyless local server, `auth: "optional"` for a server that accepts a key when configured, or `auth: "required"` for an authenticated endpoint. Put credential environment variable names in `env`; never put the key itself in config.

The `baseURL` is the API root, usually ending in `/v1`. Do not include `/models` or `/chat/completions`; Neoism appends those paths.

Neoism also supports deployment-level base URL overrides. OpenAI supports `NEOISM_AGENT_OPENAI_BASE_URL`, and catalog adapters expose normalized provider-specific override variables.

## Security

- Prefer the connection UI or environment variables over literal JSONC secrets.
- Do not place provider keys in workspace `.neoism/config.json`.
- A compatible/custom endpoint can receive prompts, attachments, instructions, and tool results.
- Removing a credential does not delete past session content.

See [[Models]] and [[Troubleshooting]].