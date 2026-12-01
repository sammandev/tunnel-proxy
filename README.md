# PegaAI tunnel

An NGINX reverse proxy for AICC's OpenAI-compatible LLM endpoint and approved service endpoints. Each client supplies its own AICC API key as a Bearer token; the proxy forwards it without substituting a server key. Model availability and authorization remain controlled by AICC.

| Client request                            | AICC request                              |
| ----------------------------------------- | ----------------------------------------- |
| `/v1/...`                                 | `/pegaai/v1/...`                          |
| `/ocr/v1` or `/ocr/v1/...`                | Same path as the client request           |
| `/pii/v1` or `/pii/v1/...`                | Same path as the client request           |
| `/image/v1` or `/image/v1/...`            | Same path as the client request           |
| `/asr/v1` or `/asr/v1/...`                | Same path as the client request           |
| `/decision/v1` or `/decision/v1/...`      | Same path as the client request           |
| `/embedding` or `/embedding/...`          | Same path as the client request           |
| `/reranker` or `/reranker/...`            | Same path as the client request           |
| `/maas/api/v1/model-status/public/models` | `/maas/api/v1/model-status/public/models` |

All paths below `/v1/`, the exact model-status path, and the listed direct service families are forwarded, including query strings. The direct service routes accept both their exact base path and descendants. Streaming responses are not buffered. Request bodies are streamed to AICC instead of being spooled to disk, so large requests (for example chat messages with many tool definitions) do not depend on NGINX's temporary-file directory. Paths outside this allowlist return 404. The model-status endpoint returns AICC's public listing, which may include non-LLM models and does not guarantee access to each model. The supplied model JSON files are snapshots, not live model lists; this proxy does not serve them.

## Use the API from a project

Treat the tunnel as an OpenAI-compatible endpoint. Your application chooses the tunnel URL, sends its own AICC API key, and uses the model ID returned by AICC.

Set the API base URL to one of these values:

| Where the client runs           | Base URL                                    |
| ------------------------------- | ------------------------------------------- |
| On the proxy host               | `http://127.0.0.1:4714/v1`                  |
| On an approved LAN client       | `http://10.176.2.139:4714/v1`               |
| Through an approved HTTPS proxy | `https://your-approved-hostname.example/v1` |

For the OpenAI-compatible API, use the base URL exactly as shown. Do not add `/pegaai`; the tunnel adds that upstream path. A LAN URL uses plaintext HTTP, so use it only when company policy permits it. Prefer HTTPS for any remote client.

The direct service endpoints keep their AICC paths. Use `http://127.0.0.1:4714/<service>` as the base and append the operation path documented by AICC. Use a LAN or approved HTTPS origin in place of `127.0.0.1:4714` when appropriate. Query strings, request bodies, and `Authorization` are preserved while responses are streamed through the tunnel.

### Endpoint request examples

Set the tunnel origin and your own AICC key before using the examples:

```bash
export TUNNEL_ORIGIN='http://127.0.0.1:4714'
export AICC_API_KEY='replace-with-your-own-aicc-key'
```

For the direct services, the local model-status snapshot identifies the base paths and supported modalities, but it does not contain the operation-specific request schemas. Replace `RESOURCE_PATH` with the operation from the AICC service user guide. Omit it when that guide defines the exact base path as the operation. Replace each request file with a payload matching that guide.

#### PegaAI chat completions

```bash
curl --fail-with-body \
  -H "Authorization: Bearer ${AICC_API_KEY}" \
  -H 'Content-Type: application/json' \
  -d '{"model":"Pega-Chat","messages":[{"role":"user","content":"Hello"}]}' \
  "${TUNNEL_ORIGIN}/v1/chat/completions"
```

#### OCR

OCR accepts text or image input and returns text. Send the JSON or multipart payload required by the selected OCR operation:

```bash
curl --fail-with-body \
  -X POST \
  -H "Authorization: Bearer ${AICC_API_KEY}" \
  -H 'Content-Type: application/json' \
  --data-binary @ocr-request.json \
  "${TUNNEL_ORIGIN}/ocr/v1/RESOURCE_PATH"
```

#### PII filtering

PII filtering accepts text and returns text with detected private data filtered or masked:

```bash
curl --fail-with-body \
  -X POST \
  -H "Authorization: Bearer ${AICC_API_KEY}" \
  -H 'Content-Type: application/json' \
  --data-binary @pii-request.json \
  "${TUNNEL_ORIGIN}/pii/v1/RESOURCE_PATH"
```

#### Image generation

The image service accepts text and returns image output:

```bash
curl --fail-with-body \
  -X POST \
  -H "Authorization: Bearer ${AICC_API_KEY}" \
  -H 'Content-Type: application/json' \
  --data-binary @image-request.json \
  "${TUNNEL_ORIGIN}/image/v1/RESOURCE_PATH"
```

#### Automatic speech recognition

The ASR service accepts audio and returns text. If the selected operation uses multipart upload, adapt the example as follows and use the field names from its user guide:

```bash
curl --fail-with-body \
  -X POST \
  -H "Authorization: Bearer ${AICC_API_KEY}" \
  -F 'file=@sample.wav' \
  -F 'RESOURCE_FIELD=RESOURCE_VALUE' \
  "${TUNNEL_ORIGIN}/asr/v1/RESOURCE_PATH"
```

#### Decision model

The decision service accepts text and returns text:

```bash
curl --fail-with-body \
  -X POST \
  -H "Authorization: Bearer ${AICC_API_KEY}" \
  -H 'Content-Type: application/json' \
  --data-binary @decision-request.json \
  "${TUNNEL_ORIGIN}/decision/v1/RESOURCE_PATH"
```

#### Embedding

The embedding service accepts text or image input:

```bash
curl --fail-with-body \
  -X POST \
  -H "Authorization: Bearer ${AICC_API_KEY}" \
  -H 'Content-Type: application/json' \
  --data-binary @embedding-request.json \
  "${TUNNEL_ORIGIN}/embedding"
```

#### Reranking

The reranker accepts text or image candidates and returns a relevance ranking:

```bash
curl --fail-with-body \
  -X POST \
  -H "Authorization: Bearer ${AICC_API_KEY}" \
  -H 'Content-Type: application/json' \
  --data-binary @reranker-request.json \
  "${TUNNEL_ORIGIN}/reranker"
```

For an operation-specific embedding or reranker route, append `/RESOURCE_PATH` to the final URL. Confirm the resource path, body fields, supported encodings, and model name in the AICC user guide before sending sensitive data.

### 1. Store configuration outside your source code

Use environment variables or your project's secret manager. Do not commit the AICC key, put it in a frontend bundle, or log it.

Bash:

```bash
export AICC_BASE_URL='http://127.0.0.1:4714/v1'
export AICC_API_KEY='replace-with-your-own-aicc-key'
export AICC_MODEL='replace-with-an-authorized-model-id'
```

PowerShell:

```powershell
$env:AICC_BASE_URL = 'http://127.0.0.1:4714/v1'
$env:AICC_API_KEY = 'replace-with-your-own-aicc-key'
$env:AICC_MODEL = 'replace-with-an-authorized-model-id'
```

Replace the localhost URL with the LAN or HTTPS base URL when the client runs elsewhere. Each user or service should use the AICC key assigned to it.

### 2. List models authorized for your key

The `/v1/models` response is the authoritative list for the key making the request. The model JSON files in `.dev-files/` are snapshots and may be stale.

```bash
curl --noproxy '*' --fail-with-body \
  -H "Authorization: Bearer ${AICC_API_KEY}" \
  "${AICC_BASE_URL}/models"
```

On a remote client, remove `--noproxy '*'` if it is not needed for your network. Copy an `id` from the response into `AICC_MODEL`.

### 3. Send a non-streaming chat request

This is the smallest request that uses the OpenAI-compatible chat-completions endpoint:

```bash
curl --fail-with-body \
  -H "Authorization: Bearer ${AICC_API_KEY}" \
  -H 'Content-Type: application/json' \
  -d "{\"model\":\"${AICC_MODEL}\",\"messages\":[{\"role\":\"user\",\"content\":\"Hello\"}]}" \
  "${AICC_BASE_URL}/chat/completions"
```

The response normally contains the answer in `choices[0].message.content`.

### Python with the OpenAI SDK

Install the OpenAI Python SDK in your project, then point it at the tunnel:

```bash
pip install openai
```

```python
import os

from openai import OpenAI

client = OpenAI(
    base_url=os.environ["AICC_BASE_URL"],
    api_key=os.environ["AICC_API_KEY"],
)

completion = client.chat.completions.create(
    model=os.environ["AICC_MODEL"],
    messages=[
        {"role": "system", "content": "Answer briefly and accurately."},
        {"role": "user", "content": "Hello"},
    ],
)

print(completion.choices[0].message.content)
```

For a streaming response, keep the same client and consume each chunk as it arrives:

```python
stream = client.chat.completions.create(
    model=os.environ["AICC_MODEL"],
    messages=[{"role": "user", "content": "Explain this project in one paragraph."}],
    stream=True,
)

for chunk in stream:
    text = chunk.choices[0].delta.content
    if text:
        print(text, end="", flush=True)
```

### Node.js with the OpenAI SDK

Install the OpenAI package in your project:

```bash
npm install openai
```

```javascript
import OpenAI from "openai";

const client = new OpenAI({
  baseURL: process.env.AICC_BASE_URL,
  apiKey: process.env.AICC_API_KEY,
});

const completion = await client.chat.completions.create({
  model: process.env.AICC_MODEL,
  messages: [
    { role: "system", content: "Answer briefly and accurately." },
    { role: "user", content: "Hello" },
  ],
});

console.log(completion.choices[0].message.content);
```

Streaming uses the same client:

```javascript
const stream = await client.chat.completions.create({
  model: process.env.AICC_MODEL,
  messages: [{ role: "user", content: "Explain this project in one paragraph." }],
  stream: true,
});

for await (const chunk of stream) {
  process.stdout.write(chunk.choices[0]?.delta?.content ?? "");
}
```

### Use another OpenAI-compatible client

Configure the client with these values:

| Setting      | Value                                      |
| ------------ | ------------------------------------------ |
| API base URL | The tunnel base URL ending in `/v1`        |
| API key      | Your own AICC API key                      |
| Model        | An authorized model `id` from `/v1/models` |
| Endpoint     | `/chat/completions`                        |

The client must retain streaming responses and must send `Authorization: Bearer <key>`. The tunnel preserves the token and forwards it to AICC.

### Browser applications

Do not put `AICC_API_KEY` in browser JavaScript. Browsers cannot keep the key secret, and the tunnel does not provide browser-session authentication.

For a web application, call the tunnel from a trusted backend. The browser calls your backend, and the backend reads the AICC key from its environment:

```text
Browser -> your backend -> tunnel -> AICC
```

Protect that backend with your application's authentication, authorization, rate limits, and input limits. Use HTTPS between the browser, backend, tunnel, and clients. Keep the AICC key and prompts out of application logs.

### Common integration errors

| Symptom                                | Likely cause                                                                     | Action                                                                                  |
| -------------------------------------- | -------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `401` or `403` from AICC               | Invalid key or the key cannot use the selected model                             | Test `/v1/models` and choose an authorized model ID                                     |
| `403` at the tunnel                    | The `Host` or `Origin` header is not allowed                                     | Use the configured client URL and update the maps when the HTTPS hostname changes       |
| `404`                                  | The path is outside the documented endpoint allowlist                            | Use `/v1/...` or one of the listed direct service route families                        |
| Connection error                       | The proxy is stopped, the client cannot reach port 4714, or a firewall blocks it | Run `deploy/status.sh` on the host and check the approved network route                 |
| TLS error from the proxy to AICC       | The Ubuntu CA trust store does not trust the upstream certificate                | Install the approved organization CA and keep upstream certificate verification enabled |
| Response arrives only after completion | The client or an intermediate proxy is buffering the stream                      | Verify that every proxy disables response buffering and consume an SSE stream           |

## Security

The proxy listens on `127.0.0.1:4714` and `10.176.2.139:4714` over HTTP. **API keys, prompts, and responses travel unencrypted across the network.** Use the LAN listener only where company policy explicitly permits it; use HTTPS for confidentiality.

Like the MCP reference, the proxy checks `Host` and `Origin`, but has no client IP allowlist. Those headers are not authentication and can be forged. Restrict access using approved firewall rules and configure HTTPS as described below. The proxy host and its administrators can see API keys and prompts. NGINX access logging is disabled, but error logs or other infrastructure can still contain request details; review log handling and retention. Never log authorization headers or request bodies. This proxy relies on AICC to authenticate each request; it does not authenticate clients independently or enforce per-user quotas.

The Ubuntu server needs DNS and outbound HTTPS access to `aicc-gateway.pegatroncorp.com`, and its CA trust store must trust the upstream certificate. Upstream certificate verification and SNI are enabled. If your organization intercepts TLS, install its approved CA into the system trust store; do not disable verification.

## Install on Ubuntu

Perform these commands directly on the approved Ubuntu host. Transfer this folder using your company's approved process. The example assumes it is available as `/opt/tunnel-proxy`. Run scripts as an ordinary operator with sudo access, not as root.

```bash
sudo apt update
sudo apt install nginx ca-certificates
cd /opt/tunnel-proxy
bash deploy/install.sh
bash deploy/status.sh
```

The installer validates the source configuration, checks that port 4714 is free, and starts a separate NGINX instance. It enables the HTTP LAN listener but does not install packages, change the existing NGINX configuration, configure firewall rules, or send an API key to AICC. It refuses to overwrite an existing installation or configuration. The final check only verifies that a local request to an unconfigured path returns 404. If installation fails after files have been copied, no automatic rollback occurs; inspect the files and logs before retrying. Check errors with:

```bash
sudo journalctl -u tunnel-proxy.service -n 50 --no-pager
```

## Update an existing installation

Transfer the updated source using your company's approved process, then run as an ordinary operator:

```bash
cd /opt/tunnel-proxy
bash deploy/update.sh
bash deploy/status.sh
```

The update script shows the differences between the installed files and source files. Review them carefully: applying them replaces the changed installed files, including any server-specific TLS, listener, access-control or unit settings. Merge settings you want to keep into the source files before applying. Type `APPLY` to continue; any other response cancels without changing the installation.

The script validates the source NGINX configuration, backs up both installed files under `/var/backups/tunnel-proxy/`, then installs only the changed files. For configuration-only changes, it requests an NGINX reload. If the service unit changes, it runs `systemctl daemon-reload` and restarts the service, which may interrupt active requests. It does not change systemd drop-ins. A successful reload request does not prove that the new configuration was applied or that AICC is reachable; inspect the journal and test the changed behavior.

If an update fails after backup, it does not roll back automatically. Inspect the printed backup directory and the journal. To restore both files when the backup is complete, replace the example path below with the printed backup path:

```bash
BACKUP=/var/backups/tunnel-proxy/REPLACE-WITH-BACKUP-DIRECTORY
sudo ls -l "$BACKUP"
sudo cp -a "$BACKUP/nginx.conf" /etc/tunnel-proxy/nginx.conf
sudo cp -a "$BACKUP/tunnel-proxy.service" /etc/systemd/system/tunnel-proxy.service
sudo systemctl daemon-reload
sudo nginx -p /run/tunnel-proxy/ -c /etc/tunnel-proxy/nginx.conf -t
```

Only if the configuration test succeeds, restart and check the service:

```bash
sudo systemctl restart tunnel-proxy.service
bash deploy/status.sh
```

If the service is stopped, `/run/tunnel-proxy/` may be absent; inspect the journal and restore the service with operator assistance rather than assuming this test succeeded.

## Test locally on Ubuntu

Enter your own AICC API key at the prompt. Do not paste it into commands, chat, source files, or logs.

```bash
read -rsp 'AICC API key: ' AICC_API_KEY
echo
curl --fail-with-body \
  -H "Authorization: Bearer ${AICC_API_KEY}" \
  http://127.0.0.1:4714/v1/models
```

Try a chat request with a model your key is allowed to use:

```bash
curl --fail-with-body \
  -H "Authorization: Bearer ${AICC_API_KEY}" \
  -H 'Content-Type: application/json' \
  -d '{"model":"Pega-Chat","messages":[{"role":"user","content":"Hello"}]}' \
  http://127.0.0.1:4714/v1/chat/completions
```

To query the AICC public model status through the tunnel:

```bash
curl --noproxy '*' --fail-with-body \
  -H "Authorization: Bearer ${AICC_API_KEY}" \
  http://127.0.0.1:4714/maas/api/v1/model-status/public/models
unset AICC_API_KEY
```

The key is still visible to privileged processes and may briefly appear in the `curl` process arguments. Run these tests only on a trusted host. A `401` or `403` can be returned by AICC for an invalid key or insufficient model access. The status snapshots do not guarantee that an alias is accepted or currently available.

For an existing installation, apply the model-status `location` block with the update procedure above, preserving any server-specific settings. The first-install script deliberately refuses existing installations.

## Test network access

After deploying the configuration, check the listener from the Windows device without sending an API key:

```powershell
curl.exe --noproxy 10.176.2.139 -i http://10.176.2.139:4714/not-allowed
```

An HTTP 404 means the tunnel rejected the unconfigured path; connection errors indicate routing, firewall or listener problems. A 403 can indicate a rejected `Host` or `Origin`. The LAN base URL is `http://10.176.2.139:4714/v1`, but do not send keys over it unless plaintext traffic is permitted. If this device's address or routing changes, follow your network policy; the proxy itself has no IP allowlist.

## Enable HTTPS for remote clients

Obtain an approved hostname, certificate and private key, and confirm the permitted client IP ranges and firewall rules. Remove the plaintext LAN listener so clients cannot bypass HTTPS. If an existing HTTPS proxy is already in use, route `/v1/`, the seven direct service route families, and the exact `/maas/api/v1/model-status/public/models` path to `http://127.0.0.1:4714` without changing the paths, and disable response buffering for streaming. Preserve the client `Authorization` header and restrict access at that proxy. Update the `Host` and `Origin` maps to match the trusted HTTPS endpoint and the headers sent by the proxy.

Alternatively, edit the `server` block in `/etc/tunnel-proxy/nginx.conf`: replace the LAN `listen` directive with the following, substituting your actual paths and approved CIDR. Keep the loopback listener if local access is needed and update the `Host` and `Origin` maps for the HTTPS hostname and port.

```nginx
listen 443 ssl;
server_name your-approved-hostname.example;
ssl_certificate /path/to/your/fullchain.pem;
ssl_certificate_key /path/to/your/private-key.pem;
allow YOUR_APPROVED_CIDR;
deny all;
```

Restrict private-key permissions, allow only approved clients through the firewall, and ensure port 443 is not already in use. If it is, integrate with the existing HTTPS proxy instead of stopping it. Test and restart:

```bash
sudo nginx -p /run/tunnel-proxy/ -c /etc/tunnel-proxy/nginx.conf -t
sudo systemctl restart tunnel-proxy.service
sudo systemctl status tunnel-proxy.service --no-pager
```

Clients can then use `https://your-approved-hostname.example/v1` as their base URL and their own AICC key as the API key. Verify both streaming and non-streaming requests, and test that disallowed networks cannot connect. A valid certificate must match the hostname. Do not disable TLS verification in clients.

## Local regression test

The regression tests are maintained locally and are not included in this repository. They use a mock upstream; real upstream TLS and credentials must be verified separately.
