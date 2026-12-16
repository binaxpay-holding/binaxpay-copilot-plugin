# BinaxPay for GitHub Copilot

![BinaxPay](assets/logo.png)

The official BinaxPay plugin for GitHub Copilot. It connects Copilot to the
BinaxPay Agent Gateway through hosted BinaxPay Identity OAuth so a user can
create or sign in to a BinaxPay account and work with a scoped Business
registration draft.

BinaxPay is a financial technology platform connecting people, businesses and
financial institutions through modern banking and payment infrastructure.

## Install

### GitHub Copilot CLI

```shell
copilot plugin marketplace add binaxpay-holding/binaxpay-copilot-plugin
copilot plugin install binaxpay@binaxpay
```

### VS Code

1. Open the Command Palette.
2. Run **Chat: Manage Plugin Marketplaces**.
3. Select **Add Marketplace...** and enter
   `binaxpay-holding/binaxpay-copilot-plugin`.
4. Open **Customize**, search for **binaxpay**, and select **Install**.

The public GitHub repository is a single-plugin marketplace named `binaxpay`.
It exposes one BinaxPay plugin only.

## Connect an account

Ask Copilot to create or connect a BinaxPay account, for example:

> Connect my BinaxPay account.

> Create a new BinaxPay account and connect it to GitHub Copilot.

GitHub Copilot starts the normal remote MCP OAuth flow. A browser opens hosted
BinaxPay Identity, where the user:

1. Enters their email address.
2. Requests the one-time email code and enters it on the hosted Identity page.
3. Approves the displayed BinaxPay scopes.

Verifying a new email creates the account. Verifying an existing email signs
the user in. The flow is passwordless. Never ask the user to paste an email
code, password, recovery code, or token into Copilot chat.

Authorization opens at `https://id.binaxpay.com` and the protected MCP endpoint
is `https://agents.binaxpay.com/mcp`.

## Available tools

The BinaxPay Gateway exposes only these five tools to the registered public
GitHub Copilot client:

| Tool | Purpose |
| --- | --- |
| `connect_binaxpay_account` | Confirms that the hosted OAuth connection succeeded. |
| `business_registration_start` | Starts or reopens the connected user's scoped Business registration draft. |
| `business_registration_read` | Reads the connected user's draft, missing fields, version, and review hash. |
| `business_registration_update` | Updates supported draft fields using the expected version and review rule. |
| `business_registration_status` | Reads the draft's provisioning status and next hosted action. |

The public plugin has no tool that accepts passwords, OTPs, email codes,
recovery codes, TOTP codes, mailbox credentials, or tokens.

## Security and privacy

- BinaxPay OAuth runs on hosted Identity with PKCE and an explicit consent page.
- GitHub Copilot completes the OAuth flow through BinaxPay's constrained
  public-client registration metadata for the approved Copilot client. The
  endpoint validates native client metadata, returns the pre-registered public
  client ID, and never creates a database client or enables general dynamic
  registration.
- The plugin package contains no OAuth client secret, mailbox credential, API
  key, password, OTP, or token.
- Access and refresh tokens stay in GitHub Copilot's OAuth credential store and
  are never returned by BinaxPay MCP tools.
- Tool access is limited to the connected user's own BinaxPay account and the
  `registration.read` and `registration.write` scopes.
- Legal acceptance, plan selection, payment, KYB, and money movement remain on
  hosted BinaxPay pages.
- See the [BinaxPay Privacy Policy](https://www.binaxpay.com/privacy-policy) and
  [BinaxPay MCP Privacy Notice](https://agents.binaxpay.com/privacy).

## Official BinaxPay

- Website: [www.binaxpay.com](https://www.binaxpay.com)
- Support: [support@binaxpay.com](mailto:support@binaxpay.com)
- LinkedIn: [uk.linkedin.com/company/binaxpay](https://uk.linkedin.com/company/binaxpay)
- X: [x.com/binaxpay](https://x.com/binaxpay)
- YouTube: [youtube.com/@Binaxpay](https://www.youtube.com/@Binaxpay)
- Instagram: [instagram.com/binaxpayltd](https://www.instagram.com/binaxpayltd/)
- Telegram: [t.me/binaxpay](https://t.me/binaxpay) and [t.me/binaxpayltd](https://t.me/binaxpayltd)
- WhatsApp: [BinaxPay channel](https://whatsapp.com/channel/0029VbCtuTm7j6g7b3sz6U3H)
