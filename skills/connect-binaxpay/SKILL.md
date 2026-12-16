---
name: connect-binaxpay
description: Create or connect a BinaxPay account through hosted BinaxPay Identity OAuth and work with the connected user's scoped Business registration draft.
---

# Connect BinaxPay

Use `connect_binaxpay_account` when the user asks to create a BinaxPay account,
sign in, or connect BinaxPay to GitHub Copilot.

- Let GitHub Copilot perform the normal remote MCP OAuth flow against
  `https://agents.binaxpay.com/mcp`. Hosted BinaxPay Identity handles
  authorization at `https://id.binaxpay.com`.
- Send the user to hosted BinaxPay Identity when OAuth opens. On that hosted
  page, the user enters their email address, requests and enters the one-time
  email code, and approves the displayed scopes.
- A verified new email creates an account; a verified existing email signs the
  user in. The flow is passwordless.
- The public Gateway requests only the `registration.read` and
  `registration.write` tool scopes.
- Never ask the user to paste a password, OTP/email code, recovery code, TOTP
  code, Turnstile proof, mailbox credential, or token into Copilot chat.
- After OAuth succeeds, use only the BinaxPay tools returned by the connected
  server and report only what those tools return.
- Keep legal acceptance, plan selection, payment, KYB, and money movement on
  hosted BinaxPay pages.
