---
title: Authenticating
description: Authenticate with Union.ai using OAuth2, API keys, and service accounts.
icon: key
weight: 9
variants: -flyte +union
---

# Authenticating with Union

Union supports three authentication modes to suit different environments and use cases. This guide will help you choose the right authentication method and configure it correctly.

## Quick start

For most users getting started with Union:

{{< tabs "auth-quickstart" >}}
{{< tab "Programmatic" >}}
{{< markdown >}}

```python
import flyte

# Initialize with PKCE authentication (default)
flyte.init(endpoint="dns:///your-endpoint.hosted.unionai.cloud")
```

Or, if you have a configuration file:

```python
import flyte

flyte.init_from_config()
```

{{< /markdown >}}
{{< /tab >}}
{{< tab "CLI" >}}
{{< markdown >}}

1. Create a configuration file:

    ```bash
      flyte create config --endpoint https://your-endpoint.unionai.cloud
    ```

    Optionally, you can also add a default project and domain.

    ```bash
      flyte create config --endpoint http://your-endpoint.unionai.cloud --project flytesnacks --domain development
    ```

2. Run any command to authenticate:

   ```bash
   flyte get project
   ```

This will automatically open your browser to complete authentication.
{{< /markdown >}}
{{< /tab >}}
{{< /tabs >}}

> [!NOTE]
> For details on creating and managing configuration files, see [Run on a deployed cluster](./get-started/run-modes/running-remote#configuration-file).

## Authentication modes

### PKCE authentication (browser-based) {#pkce}

**Default mode** - Uses OAuth2 PKCE flow with automatic browser authentication.

#### When to use

- Interactive development on your laptop or workstation
- Jupyter notebooks running locally or on machines with browser access
- Any environment where you can open a web browser

#### How it works

When you run any Flyte command, Union automatically:

1. Opens your default web browser
2. Prompts you to authenticate
3. Stores credentials securely in your system's keyring that auto-refresh every few hours

> [!NOTE]
> Tokens are stored securely in your system's native keyring (e.g., Keychain Access on macOS). On systems without keyring support, see the [Token storage and keyring](#token-storage) section.

#### Usage

{{< tabs "pkce-usage" >}}
{{< tab "Programmatic" >}}
{{< markdown >}}

```python
import flyte
import flyte.remote as remote

# Initialize with PKCE authentication (default)
flyte.init(endpoint="dns:///your-endpoint.hosted.unionai.cloud")

print([t for t in remote.Task.listall(project="flytesnacks", domain="development")])
```

If your configuration file is accessible, you can also initialize with `init_from_config`:

```python
import flyte

flyte.init_from_config("/path/to/config.yaml")
```

Or omitting the path to pick up from the default locations:

```python
flyte.init_from_config()
```

{{< /markdown >}}
{{< /tab >}}
{{< tab "CLI" >}}
{{< markdown >}}
This is the default authentication type when you create a configuration from the `flyte create config` command. The generated file has the effect of:

```yaml
admin:
  endpoint: dns:///your-endpoint.hosted.unionai.cloud
  authType: Pkce
  insecure: false
```

Since the PKCE method is default, it's omitted from the generated file, as is disabling SSL.

Simply run any command - authentication happens automatically:

```bash
flyte get project
flyte run app.py main
flyte deploy app.py
```

{{< /markdown >}}
{{< /tab >}}
{{< /tabs >}}

### Device flow authentication {#device-flow}

**For headless or browser-restricted environments** - Uses OAuth2 device flow with code verification.

If device flow fails with `Unable to retrieve Device Authentication Code` and an `invalid_client` reason, device flow isn't enabled for your organization yet. Use [PKCE](#pkce) when a browser is available or an [API key](#api-key) for non-interactive access, and contact Union support.

#### When to use

- Remote servers without GUI/browser access
- Hosted notebook environments (Google Colab, AWS SageMaker, Azure ML)
- SSH sessions or terminal-only environments
- Docker containers where browser redirect isn't possible

#### How it works

When you run a command, Union displays a URL and user code. You:

1. Open the URL on any browser (on any device)
2. Enter the displayed code
3. Complete authentication
4. Return to your terminal - the session is now authenticated

Tokens are stored securely in your system's keyring. On systems without keyring support (common in headless Linux environments), see the [Token storage and keyring](#token-storage) section.

#### Usage

{{< tabs "device-flow-usage" >}}
{{< tab "Programmatic" >}}
{{< markdown >}}
**In Python scripts:**

```python
import flyte

env = flyte.TaskEnvironment("my-project")

@env.task
def my_task():
    return "Hello Union!"

if __name__ == "__main__":
    # Initialize with device flow authentication
    flyte.init(endpoint="dns:///your-union-endpoint", auth_type="DeviceFlow")

    # Your workflow execution code here
```

**Example: Google Colab**

```python
# In a Colab notebook
import flyte

# This will display a URL and code in the cell output
flyte.init(
    endpoint="dns:///your-union-endpoint",
    auth_type="DeviceFlow"
)

# Define and run your workflows
env = flyte.TaskEnvironment("my-project")

@env.task
def process_data(data: str) -> str:
    return f"Processed: {data}"
```

{{< /markdown >}}
{{< /tab >}}
{{< tab "CLI" >}}
{{< markdown >}}
Create or update your config to use device flow:

```bash
flyte create config --endpoint http://your-endpoint.unionai.cloud --auth-type headless
```

Your config file will contain:

```yaml
admin:
  authType: DeviceFlow
  endpoint: dns:///your-endpoint.hosted.unionai.cloud
```

When you run a command, you'll see:

```bash
flyte get app
```

Output:

```bash
To Authenticate, navigate in a browser to the following URL:
https://signin.hosted.unionai.cloud/activate?user_code=TKBJXFFW
```

Open that URL on any device with a browser, enter the code, and authentication completes.
{{< /markdown >}}
{{< /tab >}}
{{< /tabs >}}

### API key authentication (OAuth2 app credentials) {#api-key}

**For automated and CI/CD environments** - Uses OAuth2 client credentials encoded as an API key.

#### When to use

- CI/CD pipelines (GitHub Actions, GitLab CI, Jenkins)
- Automated deployment scripts
- Production workloads
- Any non-interactive environment
- Service-to-service authentication

#### How it works

Union encodes OAuth2 client credentials (client ID and client secret) into a single API key string. This key contains all information needed to connect to Union, including the endpoint.

> [!NOTE]
> **Security Note:** API keys are sensitive credentials. Treat them like passwords:
>
> - Store them in secret management systems (GitHub Secrets, AWS Secrets Manager, etc.)
> - Never commit them to version control
> - Rotate them regularly
> - Use different keys for different environments

#### Usage

{{< tabs "api-key-usage" >}}
{{< tab "Programmatic" >}}
{{< markdown >}}
The Flyte SDK provides two methods for initializing with API keys:

1. **Using `flyte.init_from_api_key()`** (recommended for API key authentication):

```python
import flyte

# Initialize with API key from FLYTE_API_KEY environment variable (default)
flyte.init_from_api_key()

# Or explicitly pass the API key
flyte.init_from_api_key(api_key="your-encoded-api-key")

# Use with remote APIs
import flyte.remote as remote
tasks = remote.Task.listall(project="flytesnacks", domain="development")
```

2. **Using `flyte.init()` with api_key parameter**:

```python
import flyte

# Initialize with API key - endpoint is embedded in the key
flyte.init(api_key="your-encoded-api-key")

# Use with remote APIs
import flyte.remote as remote
tasks = remote.Task.listall(project="flytesnacks", domain="development")
```

Both methods work identically. The `init_from_api_key()` method is a convenience function specifically designed for API key authentication. If no `api_key` parameter is provided, it automatically reads from the `FLYTE_API_KEY` environment variable.

> [!NOTE]
> Use `flyte.init_from_api_key()` or `flyte.init(api_key=...)` for API key authentication, **not** `flyte.init_from_config()`. `init_from_config()` reads its auth settings from a `config.yaml` file, which has no API key field, so it cannot authenticate with an API key.

> [!NOTE]
> The API key is a base64-encoded string containing endpoint, client_id, client_secret, and org information. The SDK automatically decodes this and uses OAuth2 client credentials flow for authentication.

**Example: Automated deployment script**

```python
#!/usr/bin/env python3
import flyte

env = flyte.TaskEnvironment("my-project")

@env.task
def automated_task():
    return "Deployed from automation"

if __name__ == "__main__":
    # Option 1: Use init_from_api_key (reads from FLYTE_API_KEY env var by default)
    flyte.init_from_api_key()

    # Option 2: Explicitly pass the API key
    # import os
    # api_key = os.getenv("FLYTE_API_KEY")
    # if not api_key:
    #     raise ValueError("FLYTE_API_KEY environment variable not set")
    # flyte.init_from_api_key(api_key=api_key)

    # Deploy or run workflows
    # ... your deployment code here
```

**Example: Script using Flyte remote APIs**

When you're not declaring tasks but only calling remote APIs, you can call `flyte.init()` at module level (similar to notebooks):

```python
#!/usr/bin/env python3
import flyte
import flyte.remote as remote

# Initialize with API key
flyte.init_from_api_key()

# Use remote APIs
tasks = remote.Task.listall(project="flytesnacks", domain="development")
for task in tasks:
    print(f"Task: {task.name}")
```

{{< /markdown >}}
{{< /tab >}}
{{< tab "CLI" >}}
{{< markdown >}}

1. Install the Union plugin:

   ```bash
   pip install flyteplugins-union
   ```

2. Create the API key, and copy the `FLYTE_API_KEY` value it prints (it's shown only once):

   ```bash
   flyte create api-key --name my-ci-key
   ```

3. Store this key securely (e.g., in GitHub Secrets, secret manager)

**Managing API keys**

Create a key:

```bash
flyte create api-key --name my-ci-key
```

This creates OAuth application credentials and prints an `export FLYTE_API_KEY="..."` command to use the key. OAuth applications should not be confused with Union Apps, which are a different construct entirely.

List existing keys:

```bash
flyte get api-key
```

Delete a key by its client ID, which `flyte create api-key` prints:

```bash
flyte delete api-key <client-id>
```

{{< /markdown >}}
{{< /tab >}}
{{< /tabs >}}

#### Rotate an API key

Rotating gives an API key a new client secret. The client ID, name and policies stay the same, so you only replace the `FLYTE_API_KEY` value wherever the key is used.

{{< tabs "api-key-rotate" >}}
{{< tab "UI" >}}
{{< markdown >}}

1. Go to **Settings > User Management > OAuth Apps** and open the key.
2. Under **Danger zone**, click **Rotate Client Secret**.

   ![The Danger zone section of an OAuth app, with Rotate Client Secret above Delete OAuth App](../_static/images/user-guide/authenticating/rotate-client-secret-danger-zone.png)

3. Confirm with **Rotate Client Secret**.

   ![The confirmation dialog for rotating the client secret](../_static/images/user-guide/authenticating/rotate-client-secret-confirm.png)

4. Copy the new `FLYTE_API_KEY` value. It's shown only once.

   ![The new client secret drawer, with the FLYTE_API_KEY export command](../_static/images/user-guide/authenticating/rotate-client-secret-new-secret.png)

{{< /markdown >}}
{{< /tab >}}
{{< tab "CLI" >}}
{{< markdown >}}

Requires `flyteplugins-union` 0.27.0 or later.

```bash
flyte update api-key <name-or-client-id> --rotate-secret
```

The command asks for confirmation, then prints the new `export FLYTE_API_KEY="..."` line. It's shown only once. Add `--yes` to skip the confirmation, for example in a script.

{{< /markdown >}}
{{< /tab >}}
{{< /tabs >}}

After rotating, replace the old value everywhere the key is used, such as CI secrets and secret managers.

If the old secret was used in the last 10 minutes, it keeps working for up to 10 minutes after the rotation. Rotation doesn't cut off a leaked secret instantly.

Older keys can't be rotated. For those, **Rotate Client Secret** is disabled and the CLI returns an error. Create a new key and delete the old one instead.

#### Using API keys with Union apps

API keys created with `flyte create api-key` can be used to authenticate requests to Union Apps hosted on your Union cluster. However, note that:

> [!IMPORTANT]
> API keys **cannot** be used directly against Union APIs (like the admin API) unless you're using the Flyte SDK or another language SDK/OAuth2 client. For direct API access, contact the Union team for guidance on proper authentication methods.

**Using API keys with Union Apps:**

When you create an API key using `flyte create api-key`, you can use it to invoke HTTP endpoints in your Union Apps by passing it in the `Authorization: Bearer` header:

Create an API key:

```bash
flyte create api-key --name my-app-key
```

Use the API key to call a Union App endpoint:

```bash
curl -H "Authorization: Bearer <your-api-key>" \
  https://<your-app-endpoint>/profile
```

Replace `<your-api-key>` with the `FLYTE_API_KEY` value that `flyte create api-key` printed, and `<your-app-endpoint>` with your app's endpoint hostname.

**Example response:**

```json
{
  "subject": "Some-subject-id",
  "name": ""
}
```

The `/profile` endpoint (or similar identity endpoints in your app) returns information about the authenticated identity. When using an API key, this will be a bot identity, as the API key uses client app ID and secret for authentication.

> [!TIP]
> Different Union Apps may expose different endpoints. Common patterns include:
>
> - `/profile` or `/me` - Returns the authenticated user/bot identity
> - `/health` - Health check endpoint
> - Custom application endpoints specific to your workflow

## Comparison table

| Feature | PKCE | Device Flow | API Key |
|---------|------|-------------|---------|
| **Environment** | Browser available | Headless/remote | Fully automated |
| **Authentication** | Automatic browser | Manual code entry | Non-interactive |
| **Token refresh** | Automatic | Automatic | Automatic |
| **Best for** | Local development | Remote notebooks | CI/CD, production |
| **Setup complexity** | Minimal | Minimal | Moderate (creating a key requires `flyteplugins-union`) |
| **Security** | User credentials | User credentials | App credentials |

## Switching between authentication modes

You can switch authentication modes by updating your config file:

Switch to PKCE:

```bash
flyte create config --endpoint dns:///your-endpoint.hosted.unionai.cloud
```

Switch to device flow:

```bash
flyte create config --endpoint dns:///your-endpoint.hosted.unionai.cloud --auth-type headless
```

Or manually edit your `~/.flyte/config.yaml`:

```yaml
admin:
  authType: Pkce  # or DeviceFlow
  endpoint: dns:///your-union-endpoint
```

## Token storage and keyring {#token-storage}

Flyte stores authentication tokens securely using your system's native keyring. This provides secure credential storage and allows you to stay authenticated across CLI commands and interactive sessions without re-authenticating.

### How it works

When you authenticate using PKCE or device flow, Flyte stores your OAuth tokens in:

- **macOS**: Keychain Access
- **Windows**: Windows Credential Manager
- **Linux**: Secret Service API (GNOME Keyring, KWallet, etc.)

These tokens are automatically refreshed as needed across multiple commands and sessions.

### Systems without keyring support

Some environments, particularly headless Linux systems like remote desktops, Docker containers, or minimal server installations, may not have a keyring service available.

**Symptoms:**

- You are prompted to re-authenticate every time you run a Flyte command
- You need to authenticate again each time you start a new interactive Python session
- You see warnings about keyring access failures

### Solution: Install keyrings.alt

For systems without native keyring support, install the `keyrings.alt` package:

```bash
pip install keyrings.alt
```

This package provides an alternative keyring backend that stores credentials unencrypted in a plain-text file on disk, allowing token persistence across sessions.

**Installation in different environments:**

Standard installation:

```bash
pip install keyrings.alt
```

With UV:

```bash
uv pip install keyrings.alt
```

In a Docker container (add to your Dockerfile):

```dockerfile
RUN pip install keyrings.alt
```

After installing `keyrings.alt`, Flyte will automatically use it to store tokens, eliminating the need for repeated authentication.

> [!NOTE]
> While `keyrings.alt` is less secure than native keyring systems, it's significantly better than re-authenticating for every command and is appropriate for headless development environments.

### Verifying keyring functionality

To check if keyring is working correctly:

```python
import keyring
print(keyring.get_keyring())
```

You should see output indicating which keyring backend is active:

- Native keyring: `keyring.backends.Windows.WinVaultKeyring` (Windows), etc.
- Alternative keyring: `keyrings.alt.file.PlaintextKeyring` or similar

On macOS, Flyte doesn't use the `keyring` backend. It stores tokens in the default keychain through `/usr/bin/security`, so this check doesn't show where Flyte stores tokens.

## Troubleshooting

### Browser doesn't open for PKCE

If the browser doesn't open automatically:

1. Copy the URL shown in your terminal
2. Open it manually in your browser
3. Complete the authentication flow

Alternatively, switch to device flow if you're in a headless environment.

### Device flow code expires

Device flow codes typically expire after a few minutes. If your code expires:

1. Run the command again to get a new code
2. Authenticate more quickly

### API key doesn't work

Verify your API key is set correctly:

```bash
echo $FLYTE_API_KEY
```

## Best practices

1. **Local development**: Use PKCE authentication for the best experience
2. **Remote development**: Use device flow for hosted notebooks and SSH sessions; if your organization rejects the device authorization request with `invalid_client`, use PKCE when a browser is available or an API key
3. **Production/CI**: Always use API keys for automated environments
4. **API key security**:
   - Store in secret managers (GitHub Secrets, AWS Secrets Manager, Vault)
   - Never commit to version control
   - Rotate regularly
   - Use different keys per environment (dev, staging, prod)
5. **Config management**: Keep your `~/.flyte/config.yaml` in source control (without secrets) to maintain consistent settings across your team
