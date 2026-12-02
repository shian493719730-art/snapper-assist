# Connect your first Claude API key

[简体中文](claude-api.zh-CN.md) · [Download Snapper Assist beta](https://github.com/shian493719730-art/snapper-assist/releases) · [Installation guide](install.md)

An **API key** is a password-like credential that lets Snapper Assist make requests on your Anthropic API account. Check your organization's available credits before trying a request. [Claude API billing](https://support.claude.com/en/articles/8977456-how-do-i-pay-for-my-claude-api-usage)

## 1. Create a key

1. Sign in or create an account on the [Claude Console API Keys page](https://platform.claude.com/settings/keys). Choose an organization and workspace where you have API access if prompted.
2. Open [Billing](https://platform.claude.com/settings/billing) to check available credits and payment settings. You can save a key before running a first request.
3. Back on [API Keys](https://platform.claude.com/settings/keys), choose **Create Key**, name it `Snapper Assist`, and copy the full key. Paste it directly into the app in the next step. Keep it out of screenshots and support messages.

## 2. Save the key in Snapper Assist

1. Open Snapper Assist. In the Mac menu bar, click **S → AI 连接…** (AI Connections).
2. Select **Claude · Anthropic 官方 API** (official API) from the connection dropdown.
3. Paste the key in **粘贴 Anthropic API 密钥** (paste Anthropic API key), then click **保存连接** (Save connection). This mode uses the official Anthropic service and Claude Sonnet 5.5. A third-party gateway key won't work in this field.

In 0.10.6 the window displays **已在本机保存连接** (connection saved locally). In 0.10.5 it displays **已选择 Claude Sonnet 5.5**. The key is saved in macOS Keychain. Saving it checks local setup. Anthropic authenticates the key when you run a request.

## 3. Test with a harmless sentence

1. Type and copy a short example in TextEdit such as “Make this sentence clearer while keeping it to one sentence.”
2. Click **S → 处理已复制文字** (Process copied text) and review the preview. This route works without Accessibility permission.
3. Click **Claude 完善** (Refine with Claude). This sends the text to Anthropic and can incur a charge. Once you see a suggestion, click **复制** (Copy) and paste it back into your editor. To practice without contacting a model, choose **⋯ → 使用本地草稿** (Use local draft).

If the API rejects your key, verify its workspace and model access in [Claude Console](https://platform.claude.com/settings/keys). For a credit or rate-limit error, check [Billing](https://platform.claude.com/settings/billing) and the [Claude API error guide](https://platform.claude.com/docs/en/api/errors) before trying again.

To replace the key, paste a new one in the same field and save. To remove it from this Mac, select the Claude connection and click **移除 Claude 密钥** (Remove Claude key). If a key was exposed, revoke it in [Claude Console](https://platform.claude.com/settings/keys).
