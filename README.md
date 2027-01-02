# WVB Agent: AI-Powered Parental Control & Web Security

Welcome to WVB Agent, a privacy-first web filtering system for parental control, productivity, and web security.

WVB Agent provides **AI-powered website classification, management services, and multi-client connectivity** for WiseWeb, the browser extension that enforces web access policies on users' devices. It supports configurable AI providers, including local AI models, so users can choose where website classification takes place.

The system is designed to operate locally and can be used as a standalone web-filtering solution or together with WVB Agent for AI-powered classification and centralized management.

---

## 1. What is WVB Agent?

WVB Agent is the **intelligence and management backend** for WiseWeb. It runs as a background service on your computer and provides:

* **AI-Powered Website Classification:** Analyze and classify new and unknown websites using configurable AI models, including local models.
* **Management Services:** Provide APIs and services for managing connected WiseWeb browser extensions and their configurations.
* **Multi-Client Management:** Manage multiple WiseWeb extension instances, potentially across different devices, from a centralized management console.
* **Local Data & Privacy:** Store and process management data and browsing information locally. WVB Agent does not send browsing history to the developer or use a third-party cloud service for classification unless you explicitly configure a cloud AI provider.

WVB Agent provides the intelligence and management infrastructure, while **WiseWeb remains responsible for browser-side policy enforcement and the final access decision**.

---

## 2. WVB Agent & WiseWeb: How They Work Together

The system consists of two parts that can be either used independently or used together:

1. **WVB Agent (Backend):** A background service that provides AI classification, management APIs, database services, and connectivity for multiple WiseWeb clients.

2. **WiseWeb (Browser Extension):** A browser extension for Chrome, Edge, and Firefox, with Safari support under development, which acts as the **Enforcer**. WiseWeb contains the policy engine and makes the final decision about whether a website should be allowed or blocked.

### Independent Operation

WiseWeb can operate independently without WVB Agent. It can enforce policies using its local website/category database and locally configured rules.

### Using WVB Agent

When connected to WVB Agent, WiseWeb can use additional services such as:

* AI-powered classification of new and unknown websites.
* Centralized policy and configuration management.
* Remote policy updates.
* Activity and browsing insights.
* Management of multiple connected browser instances.

The AI classification service provides information to WiseWeb; **the WiseWeb policy engine remains responsible for the final access decision.**

---

## 3. Connecting WiseWeb to WVB Agent

To connect a WiseWeb extension to a WVB Agent, the extension must first obtain and install a valid **license**.

After the license is installed, the WVB Agent address can be configured in the WiseWeb management interface as the **Approval Server**.

The Approval Server is the WVB Agent endpoint used by WiseWeb to communicate with the Agent for services such as AI-powered website classification and management.

WiseWeb does not require an Approval Server to operate independently.

### Connection Overview

```text
                  WVB Agent
        ┌──────────────────────────┐
        │ AI Classification        │
        │ Management Services      │
        │ Multi-Client Management  │
        │ Management APIs          │
        │ Local Data & Services    │
        └────────────┬─────────────┘
                     │
                Approval Server
                     │
          ┌──────────┼──────────┐
          ↓          ↓          ↓
       WiseWeb    WiseWeb    WiseWeb
       Client 1   Client 2   Client 3
          │          │          │
          └──── Policy Engine ──┘
                     │
               Final Decision
               Allow / Block
```

---

## 4. Security & Key Management

WVB Agent uses a `MASTER_KEY` root-of-trust to protect sensitive data at rest (RSA private keys, OAuth secrets). The management of this key depends on your platform:

| Platform | Key Management Strategy | User Action |
| :--- | :--- | :--- |
| **macOS** | Automatically derived from hardware ID. | Zero-touch (Automatic). |
| **Windows**| Automatically derived from hardware ID. | Zero-touch (Automatic). |
| **Container**| Provided via `MASTER_KEY` environment variable. | **Mandatory** setup by admin. |

### MASTER_KEY Requirements (Containerized Deployments)

When running in a container, you **MUST** provide the `MASTER_KEY` to ensure your data remains accessible across container restarts.

*   **Format:** URL-safe Base64 encoded string.
*   **Length:** Exactly 44 characters long.
*   **Content:** Must represent 32 bytes of high-entropy random data.

#### How to Generate a Key

You can generate a valid key using the following Python command:

```bash
python3 -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
```

#### Configuring the Container

Pass the generated key to your container at startup:

```bash
docker run -d \
  ... \
  -e MASTER_KEY=YOUR_GENERATED_44_CHARACTER_KEY_HERE \
  -e RUNNING_IN_CONTAINER=true \
  ... \
  ghcr.io/wvbapp/wvbagent:latest
```

*If `MASTER_KEY` is missing in a containerized environment, the agent will log a critical error and refuse to start to prevent data loss.*

---

## 5. WVB Console: Your Management Station

The **WVB Console** is the centralized management interface for WVB Agent.

It is available in two forms:

* **Desktop Console:** A native application for macOS and Windows.
* **Web Management Console:** A browser-based interface hosted by the Agent and accessible from devices on your local network, including mobile phones.

The Console allows you to:

* **Monitor Activity:** View enriched browsing history from connected browser instances.
* **Insights:** View graphical reports of browsing habits, including frequently visited categories and websites.
* **Remote Management:** Configure and push policies to connected WiseWeb extensions.
* **Plugin Management:** View active extension instances, including Plugin ID and Alias.
* **Rule Diagnostic Tester:** Test URLs against current or candidate configurations to see how they will be handled.
* **Database Management:** Manage URL categories and age groups.
* **SSL Configuration:** Manage Caddy-powered HTTPS settings.
* **Password Management:** Update administrator credentials.
* **Secure Privacy:** Manage cryptographic keys used for client-side log decryption.

### Security & Infrastructure

* **HTTPS Enforcement:** Bundled Caddy reverse proxy can provide HTTPS for remote connections.
* **Health Monitoring:** The SSL configuration page provides a real-time proxy status indicator.
* **Secure Authentication:** Console sessions are protected using secure cookie attributes such as `HttpOnly` and `SameSite=Strict`.
* **IP-Based Access Control:** HTTP access is restricted to local addresses, while remote access can be protected through HTTPS.

### Administrator Credentials

Upon first installation, the agent requires a secure initial setup. You will be prompted to initialize your administrator credentials (username and password) using a one-time setup token generated in the agent logs.

1.  Start the agent.
2.  Locate the Setup Token in the agent's output:
    *   **MacOS / Windows**: Look for the token printed directly in your application console or terminal output.
    *   **Docker**: Check the agent log file at `/data/agent.log` or by running `docker logs <container_name_or_id>`.
3.  Navigate to the local management console in your browser.
4.  Complete the setup form using the token and your desired credentials.

For security, keep your credentials confidential and change them periodically via the "Change Credentials" section in the Management Console.

---

## 5. Understanding Scheduling Modes: Focus vs. Browse

The WiseWeb browser extension provides two scheduling modes for managing web access:

* **Focus Mode:** A restrictive allow-list approach. During the scheduled time window, only the URLs and categories explicitly defined by the policy are accessible. Everything else is blocked.

* **Browse Mode:** A schedule-based allow/block approach. Rules define specific time windows during which URLs or categories are allowed or blocked. Outside these windows, the default policies apply.

Temporary rules can be used to modify the behavior of the active mode for specific situations.

---

## 6. Web Management Console & Mobile Support

WVB Agent hosts a built-in web server for management.

The Console can be accessed from the Agent's local URL, for example:

`http://localhost:8051/wvb/console`

When SSL is enabled, remote access can use:

`https://<service-ip>:8443/wvb/console`

### Accessing from Mobile

To manage the system from an iPhone or Android device, access the WVB Console through the computer's local network address.

For example:

`https://192.168.1.10:8443/wvb/console`

Modern mobile browsers require a **Secure Context** for the Web Crypto API used by local log decryption.

* Decryption works through `localhost` on the host computer.
* Decryption requires HTTPS when accessed through an IP address or domain.
* Over plain HTTP on mobile, configuration management and rule testing remain available, but browser-based log decryption is disabled.

---

## 7. Browser Extension Installation

The **WiseWeb browser extension** is the browser-side Enforcer.

### Chrome, Microsoft Edge, & Firefox

The official extension is available through the Chrome Web Store and the Firefox Add-ons store:

**WiseWeb**

*   [Chrome Web Store](https://chromewebstore.google.com/detail/njcdfejenjdfenjhakieaagmeobbdime)
*   [Firefox Add-ons](https://addons.mozilla.org/en-US/firefox/addon/wiseweb-safety-productivity/)

---

## 8. Getting Started: Platform Guides & Docker Deployment

WVB Agent is available as pre-built native packages for macOS (`.pkg`) and Windows (`.msi`), as well as an official containerized Docker image.

### Desktop Installers

Pre-built installers for macOS (`.pkg`) and Windows (`.msi`) are available on the Releases page.

**Note:** Installers are self-signed during early access and may trigger macOS Gatekeeper (Unidentified Developer) or Windows SmartScreen prompts (official Apple Developer ID & Authenticode certificates are planned post-beta). Follow [README_MACOS.md](./README_MACOS.md) or [README_WINDOWS.md](./README_WINDOWS.md) to approve the install, or deploy via Docker below.

### Docker Deployment (Official Container Image)

The official compiled multi-architecture binary image (`linux/amd64` and `linux/arm64`) is published to GitHub Container Registry (GHCR):

```bash
docker pull ghcr.io/wvbapp/wvbagent:latest
```

#### Running the Container with Persistent Storage

```bash
docker run -d \
  --name wvbagent \
  -p 8051:8051 \
  -p 8443:8443 \
  -p 8445:8445 \
  -p 8447:8447 \
  -v $(pwd)/data:/data \
  --shm-size=2g \
  -e SMTP_USER=$SMTP_USER -e SMTP_PASSWORD=$SMTP_PASSWORD -e SMTP_PORT=$SMTP_PORT -e SMTP_HOST=$SMTP_HOST \
  ghcr.io/wvbapp/wvbagent:latest
```

> **Multi-Architecture Support (`linux/amd64` & `linux/arm64`):** Docker automatically pulls the native image for your host—including x86_64 Linux/Windows, Apple Silicon (M-series) Macs, and ARM64 Linux servers (such as AWS Graviton or Raspberry Pi)—without emulation. Pass `--platform linux/amd64` or `--platform linux/arm64` only if you need to force a specific architecture.

* **Administrator Setup Token:** Check the container logs upon first startup to retrieve your one-time setup token:
  ```bash
  docker logs wvbagent
  ```
* **Access Console:** Open `http://localhost:8051/wvb/console` in your browser to complete initial administrator setup.

---

## 9. First-Time Installation

After installation, the WiseWeb extension is **enabled by default**, and its default action is **Allow**.

As a result, installing WiseWeb does not prevent normal browsing.

If you need unrestricted internet access while completing your initial configuration:

1. Open the **Management Console**.
2. Set the **Enable** status to **False**.
3. Configure your policies and rules.
4. Re-enable the extension when your configuration is ready.

If you want to use WVB Agent with WiseWeb:

1. Install WVB Agent.
2. Install WiseWeb.
3. Obtain and install a valid WiseWeb license.
4. Configure the WVB Agent address as the **Approval Server** in the WiseWeb management interface.
5. Configure your AI provider if AI classification is desired.
6. Configure your policies.

---

## 10. Hardware Recommendations

Hardware requirements depend on the selected AI provider.

### Local AI with Ollama

Recommended:

* **macOS:** Apple Silicon M4 or newer, 16 GB memory or higher.
* **Windows:** Intel Core i5 or newer, 16 GB memory or higher.

Actual performance depends on the selected model.

### Cloud AI

When using Gemini, OpenAI, or Anthropic, the Agent itself has relatively modest hardware requirements. 8 GB of memory is generally sufficient for the Agent service.

---

## 11. System Dependencies

WVB Agent supports multiple configurable AI providers.

### Browser Analysis Engine

**Google Chrome** is required by the web analysis engine.

### AI Providers

AI classification is optional and configurable:

* **Local AI — Ollama:** Recommended for users who want maximum privacy and local processing.
* **Cloud AI — Gemini, OpenAI, Anthropic:** Available for users who prefer cloud-hosted AI services.

When using a cloud AI provider, website classification information may be sent to that provider according to the provider's API and privacy policies.

---

## 12. Configuring the AI Engine

The WVB Agent AI engine can be configured through the Management Console.

### Default Configuration

* **Provider:** Ollama
* **Model:** `qwen3.5:9b` (set in the bundled `config.md`; if `Model` is omitted, the agent's internal fallback is `qwen3.5:4b`)

### Option A: Local AI — Ollama

1. Install Ollama for your operating system.
2. Pull the configured model (`qwen3.5:9b` by default in packaged/Docker installs, or `qwen3.5:4b` if using the built-in fallback):

    ```bash
    ollama pull qwen3.5:9b
    ```

3. In the WVB Console, set:

   * Provider: **Ollama**
   * Model: **qwen3.5:9b** (or **qwen3.5:4b**)

Local AI is recommended when maximum privacy is desired.

### Option B: Cloud AI

WVB Agent can also use cloud AI providers such as Gemini, OpenAI, or Anthropic.

1. Obtain an API key from your selected provider.
2. In the WVB Console:

   * Select the AI provider.
   * Select the desired model.
   * Enter the API key.
3. The API key is encrypted and stored locally in the Agent configuration.

No API key is required when using local Ollama models.

---

## 13. Quick Start Basics

Once WiseWeb is installed and configured, use the WVB Console to manage policies and filtering behavior.

### Default Actions

* **Allow:** Websites are permitted unless specifically blocked by policy.

* **Block:** Websites are blocked unless specifically allowed by policy.

* **Allow & Follow:** Unknown websites are allowed immediately. The URL is sent asynchronously to the WVB Agent configured as the Approval Server for classification. Once classification is available, WiseWeb evaluates the policy again and applies the resulting decision.

This allows website classification to occur without putting AI processing directly in the critical path of page loading.

The **WiseWeb policy engine always makes the final access decision**.

---

## 14. Verification & Supply Chain Security

To ensure absolute authenticity and user trust, official releases (Docker container images and desktop installer packages) are cryptographically signed using the official project public key ([package_public_key.pem](./package_public_key.pem)).

### 14.1 Docker Image & Vulnerability Scan Verification

All official Docker container images published to `ghcr.io/wvbapp/wvbagent` are automatically scanned for CVE security flaws using **Aqua Trivy** and cryptographically signed using **Cosign**.

Anyone can verify the authenticity and certified security audit of the image before running it.

#### 1. Install Cosign (if not installed):
```bash
# macOS
brew install cosign

# Linux
# See https://docs.sigstore.dev/cosign/system_config/installation/
```

#### 2. Verify Image Signature:
Verify that the container image was genuinely built and published by the official maintainer:
```bash
cosign verify --key package_public_key.pem ghcr.io/wvbapp/wvbagent:latest
```

#### 3. Verify Vulnerability Scan Certification (Trivy CVE Audit):
Verify that the image passed automated vulnerability scanning during the official build:
```bash
cosign verify-attestation --key package_public_key.pem --type vuln ghcr.io/wvbapp/wvbagent:latest
```

To view and inspect the decoded vulnerability audit report:
```bash
cosign verify-attestation --key package_public_key.pem --type vuln ghcr.io/wvbapp/wvbagent:latest \
  | jq -r '.payload' | base64 -d | jq .
```

---

### 14.2 Installer & Package Signature Verification

A database file (`urldb-1k.db`) containing 1,000 pre-classified URLs and category definitions is provided with the system.
The database includes a digital signature that can be verified using the included tools and `package_public_key.pem`.

Release packages in `release` (such as the macOS `.pkg` and Windows `.msi` installers) include companion `.sig` signature files that can be verified using the scripts below and [package_public_key.pem](./package_public_key.pem).

#### macOS

```bash
./scripts/verify_macos.sh release/wvb-agent-macos-<version>.pkg package_public_key.pem
```

#### Windows

```powershell
.\winscripts\verify_windows.ps1 -PackageFile release\wvb-agent-windows-<version>.msi -PublicKeyFile package_public_key.pem
```

---

## 15. End User License Agreement

By installing or using this software, you agree to be bound by the terms of the **End User License Agreement**. Please read the full agreement in [EULA.txt](./EULA.txt) before proceeding.

---

## Privacy

WVB Agent is designed with a **local-first privacy model**.

Browsing information and management data are processed and stored locally by default. WVB Agent does not transmit your browsing history to the developer.

If you configure a cloud AI provider, information required for website classification may be sent to that provider. The choice of AI provider is controlled by the user.


---

## 16. Automated Email PDF Insight Reports

WVB Agent can now generate and send automated PDF insight reports.

### Key Features:
- **Scheduled Reports:** Configure daily delivery of detailed activity reports at a chosen hour of the day (`0:00`–`23:00`).
- **Manual Trigger:** Generate reports instantly via the Management Console.
- **Visual Reports:** PDF reports include pie charts, bar charts, and tabular data (Domain, Category, Age Group, Risk Score, Duration).
- **Optimized Dispatch:** Multiple plugin reports are bundled into a single email for efficiency.
- **Automatic Cleanup:** Generated reports are securely deleted after dispatch.

Configure your notification settings in the Management Console under the "Email Notification Settings" section.

## 17. Recent Features & Enhancements

* **Generic License Support:** Extensions can now obtain a temporary generic license for streamlined activation.
* **Proactive License Cleanup:** Implemented an 8-hour Time-To-Live (TTL) for cached licenses with an automatic, thread-safe background cleanup task that proactively reclaims slots.
* **Enhanced Autopilot Responsiveness:** Configuration changes for the Approval Server now take effect immediately, eliminating delays in the browser extension's status indicator.
* **OAuth 2.0 Support:** Added robust OAuth 2.0 support for secure, authenticated access to management APIs, including credential management and concurrent token limit enforcement.

---
## About
Built by Carelum Lab.
Website: [https://www.carelumlab.com](https://www.carelumlab.com)
Contact: [support@carelumlab.com](mailto:support@carelumlab.com)

