# 从零导入 Claude API 密钥

[English](claude-api.md) · [下载 Snapper Assist 0.10.5 内测版](https://github.com/shian493719730-art/snapper-assist/releases/tag/v0.10.5-beta.1) · [安装指南](install.zh-CN.md)

用一条自己编的短句走完流程。**API 密钥**是一串像密码的凭据，授权 Snapper Assist 使用你在 Anthropic 的 API 账户。API 用量单独记录并可能扣费，先在控制台确认你的组织和可用额度。[Claude API 账单说明](https://support.claude.com/en/articles/8977456-how-do-i-pay-for-my-claude-api-usage)

## 1. 在 Anthropic 创建密钥

1. 打开 [Claude Console 的 API Keys 页面](https://platform.claude.com/settings/keys)，登录或注册。若页面要求选择组织或工作区，选择你有 API 使用权限的那个。
2. 打开 [Billing（账单）](https://platform.claude.com/settings/billing)，查看组织的可用额度和付款设置。你可以先完成密钥保存，准备好额度后再试用。
3. 回到 [API Keys](https://platform.claude.com/settings/keys)，点击 **Create Key（创建密钥）**，名字填 `Snapper Assist`，方便日后找到它。创建后复制整串密钥，直接到下一步粘贴。请把它当密码保管，截图和求助信息里都应遮住。

**完成标志**：API Keys 列表出现刚命名的密钥，且你已复制密钥原文。

## 2. 把密钥保存到 Snapper Assist

1. 打开 Snapper Assist，在屏幕顶部找到菜单栏的 **S**，点击 **AI 连接…**。
2. 在「选择 AI 连接」下拉菜单中选 **Claude · Anthropic 官方 API**。
3. 把刚才复制的密钥贴进 **粘贴 Anthropic API 密钥** 输入框，点 **保存连接**。这个模式直接使用官方 Anthropic 服务，模型为 **Claude Sonnet 5.5**，只需填写密钥。银子等第三方中转站密钥无法用于这个入口。

**完成标志**：窗口显示「已选择 Claude Sonnet 5.5」，再次打开设置可看到「已保存密钥；留空继续使用」。密钥保存在 macOS 钥匙串。**此时只完成了本地保存，服务是否接受这把密钥要到第 3 步才知道。**

## 3. 用一条短句验证连接

1. 在 Mac 的「文本编辑」里输入下句，用鼠标选中并复制。也可以用任意能复制纯文本的编辑器。

   > 帮我把这句话改得更清晰，保留原意，只写一句。

2. 点 **菜单栏 S → 处理已复制文字**。弹窗会预览刚复制的文字，这条路径无需辅助功能权限。
3. 核对预览后点 **Claude 完善**。**从这一点击起，选文会发给 Anthropic，可能产生费用。** 界面会显示选方法和改写的进度。等建议出现，点 **复制**，再粘贴到原编辑器。

**完成标志**：预览出现 Claude 的改写建议，且你能把它复制回来。想先免费熟悉流程，可在预览点 **⋯ → 使用本地草稿**。

## 卡住时查哪里

| 看到的情况 | 可以做什么 |
| --- | --- |
| 没找到菜单栏的 S | 从「应用程序」打开 Snapper Assist，再看屏幕顶部。首次打开的问题见[安装指南](install.zh-CN.md)。 |
| 提示请填写 Anthropic 官方 API 密钥 | 回[官方密钥页面](https://platform.claude.com/settings/keys)确认复制的是整串官方密钥。持有共享邀请码时，请选「共享 AI · 邀请码」。 |
| 「Claude 未接受这把密钥或没有模型访问权限」 | 检查密钥仍有效、所属工作区正确，并向组织管理员确认模型权限。有新密钥时在同一输入框重新保存。 |
| 提示额度不足或请求限制 | 先查看 [Billing](https://platform.claude.com/settings/billing) 和控制台的使用限制，避免连续重复点击。[Anthropic 错误说明](https://platform.claude.com/docs/en/api/errors) |
| 自动浮条没出现 | 先复制文字，再用 **S → 处理已复制文字**。 |

要换一把密钥，在同一输入框粘贴新的并保存。要移除本机保存的密钥，在 **AI 连接…** 选择官方 Claude 连接后点 **移除 Claude 密钥**。若密钥已泄露，还应在 [Claude Console](https://platform.claude.com/settings/keys) 撤销它。
