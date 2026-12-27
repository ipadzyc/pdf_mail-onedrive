# Telegram PDF Mail

## 个人定制说明（Fork 自 moto1226/pdf_mail）

本仓库基于 [moto1226/pdf_mail](https://github.com/moto1226/pdf_mail) 修改，仅用于个人自动收集 Telegram 频道中的PDF。

### 相对上游的主要修改

1. PDF 保存路径去掉 `source_message_id` 数字子目录，直接保存为：
   `files/<chat_id>/<pdf_message_id>-文件名.pdf`
2. 新增 OneDrive 自动同步步骤，使用 `rclone` 将 `files/` 同步到 `OneDrive:TelegramPDFs`。
3. OneDrive 同步前会筛选最新 PDF，使 OneDrive 中 PDF 总大小不超过 `MAX_ONEDRIVE_GB`（默认 4.5GB），同时尽量保证每个频道至少保留最新 1 个文件。
4. `Persist scan state` 前增加 `mkdir -p state`，避免删除状态目录后复制失败。
5. 邮件 SMTP 使用 iCloud 配置示例：
   `SMTP_SERVER=smtp.mail.me.com`、`SMTP_PORT=587`、`SMTP_SECURE=false`、`SMTP_STARTTLS=true`。
6. **修复 Telegram 评论区限流（FloodWait）导致漏扫与状态误推进**
   - 修改 `scripts/scan_telegram_pdfs.py`。
   - Pyrogram 客户端增加 `sleep_threshold=600`，让较短时间的 `FloodWait` 自动等待后继续。
   - 重写 `get_replies()`：捕获 `FloodWait` 后按 Telegram 返回的等待秒数休眠并重试（最多 5 次）；其他异常或重试耗尽时返回 `None`，表示评论区读取失败。
   - 修改 `scan_source()`：只要某条消息的评论区读取失败，本轮立即停止继续扫描后续消息，并且**不推进 `last_message_id`**，继续保持为本次扫描起点。
   - 解决现象：PDF 发在评论区时，遇到限流被静默跳过，但状态仍推进到最新消息，导致以后每次运行都漏掉该期（例如财新周刊第50期）。
7. **OneDrive 同步增加 `--size-only`，避免每天重复上传已有 PDF**
   - 修改 `.github/workflows/pdf-mail.yml` 中 OneDrive 同步命令为：
     ```bash
     rclone sync /tmp/onedrive-sync OneDrive:TelegramPDFs --size-only --verbose

### 使用到的 Secrets / Variables

- `TELEGRAM_API_ID`
- `TELEGRAM_API_HASH`
- `TELEGRAM_SESSION_STRING`（Pyrogram 格式）
- `TELEGRAM_SOURCES`
- `SMTP_*`、`MAIL_*`
- `RCLONE_CONF`
- 可选：`SCAN_LIMIT`、`MAX_ONEDRIVE_GB`

请勿在本仓库提交任何密钥、Session String、邮箱授权码或 `rclone.conf` 明文。

### 免责声明

本项目仅用于个人订阅内容备份，请遵守 Telegram 频道规则及版权要求，不要公开分发受版权保护的 PDF。






GitHub Actions workflow that scans a Telegram chat/channel on a schedule, matches message text, captions, hashtags, filenames, and discussion comments with a regular expression, downloads matching PDF documents, saves them into this GitHub repository, and sends one email with raw GitHub download links.

The workflow does not commit Telegram sessions, SMTP credentials, or generated runtime files. It commits matched PDFs under `files/` and updates `state/pdf-mail-state.json` after a successful notification.

## Required Secrets

Set these in **Settings -> Secrets and variables -> Actions -> Secrets**:

- `TELEGRAM_API_ID`
- `TELEGRAM_API_HASH`
- `TELEGRAM_SESSION_STRING` or `TELEGRAM_SESSION_FILE_B64` or `TELEGRAM_BOT_TOKEN`
- `TELEGRAM_SOURCES`, or the legacy pair `TELEGRAM_CHAT_ID` and `MATCH_REGEX`
- `SMTP_SERVER`
- `SMTP_USERNAME`
- `SMTP_PASSWORD`
- `MAIL_FROM`
- `MAIL_TO`, unless every `TELEGRAM_SOURCES` group has its own `mail_to`

Optional mail secrets:

- `SMTP_PORT` defaults to `465`
- `SMTP_SECURE` defaults to `true`
- `SMTP_STARTTLS` defaults to `false` and is only used when `SMTP_SECURE` is `false`
- `MAIL_CC`
- `MAIL_BCC`

## Optional Variables

Set these in **Settings -> Secrets and variables -> Actions -> Variables** when needed:

- `SCAN_LIMIT` defaults to `200`
- `LOOKBACK_MESSAGES` defaults to `30`
- `DISCUSSION_REPLY_LIMIT` defaults to `100`
- `MATCH_IGNORE_CASE` defaults to `true`
- `MAIL_SUBJECT_PREFIX` defaults to `PDF 更新`
- `PDF_REPO_DIR` defaults to `files`
- `PUBLIC_BASE_URL` defaults to the current repository raw URL
- `MAX_REPO_FILE_MB` defaults to `95`, to stay below GitHub's 100 MiB hard file limit

Use `TELEGRAM_SOURCES` to scan multiple chats with different regular expressions and send all matches to the default `MAIL_TO`:

```json
[
  {
    "chat_id": "QiKan2026",
    "match_regex": "财新周刊|财新"
  },
  {
    "chat_id": "AnotherChannel",
    "match_regex": "#资料|#pdf|课程"
  }
]
```

Use grouped `TELEGRAM_SOURCES` when different chats or keywords should notify different recipients:

```json
[
  {
    "mail_to": "a@example.com",
    "sources": [
      {
        "chat_id": "QiKan2026",
        "match_regex": "财新周刊|财新"
      },
      {
        "chat_id": "AnotherChannel",
        "match_regex": "#资料|#pdf|课程"
      }
    ]
  },
  {
    "mail_to": "b@example.com,c@example.com",
    "sources": [
      {
        "chat_id": "MagazineChannel",
        "match_regex": "经济学人|The Economist"
      }
    ]
  }
]
```

`mail_cc` and `mail_bcc` can also be set on each group. If the same PDF matches multiple recipient groups, each group receives its own notification while the PDF file is saved only once.
Sources are grouped by `chat_id` at runtime, so the workflow fetches each Telegram chat once per run even if that chat appears in multiple recipient groups.

For a single chat, the legacy `TELEGRAM_CHAT_ID` and `MATCH_REGEX` secrets still work. `MATCH_REGEX` is a normal Python regular expression. Hashtags are just text, so a rule such as `#资料|#pdf|invoice` works.

## Schedule

The default schedule is `10 15 * * *`, which runs once per day at 00:10 Japan time. Edit `.github/workflows/pdf-mail.yml` if a different schedule is needed.

## State Behavior

The scanner writes a pending manifest to `run/pending-mails.json` and a proposed next state to `run/next-state.json`.

- If no PDFs are pending, the workflow commits the new scan state.
- If PDFs are pending, the workflow copies files within `MAX_REPO_FILE_MB` into `files/`, generates raw GitHub download links, and sends one notification email.
- PDFs over `MAX_REPO_FILE_MB` are not committed to the repository. They are listed as skipped in the email and marked as processed only after that email is sent successfully.
- After the notification succeeds, it commits the PDFs and the full next state.
- PDF files are committed and pushed one at a time, then the state file is committed last. This keeps each GitHub push smaller when one run finds several PDFs.
- If copying or SMTP notification fails, it does not commit new PDFs or mark unsent items as processed, so a later run can retry.

`LOOKBACK_MESSAGES` rechecks recent channel messages so comments added after a previous scan can still be matched.

The repository must be public if recipients should download raw links without logging in. PDFs are kept in Git history; this workflow does not delete or expire old files.
