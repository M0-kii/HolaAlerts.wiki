# Filters

Back to [Messages & Alerts](Messages.md) | Next: [Commands & Permissions](Commands.md)

---

Manage bad words and advertisements censorship:

| Option | Description | Example |
|--------|-------------|---------|
| `bad-words-enabled` | Enable/disable swear word filtering | `true` |
| `ads-enabled` | Enable/disable advertisement filtering | `true` |
| `swear-words` | List of words to censor | `["example","test","badword"]` |
| `ads` | List of advertisement patterns to censor | `[".com",".net","example.org"]` |
| `ads-whitelist` | List of domains/patterns to ignore | `["example.com","example.net"]` |

**Tip:** You can dynamically update these lists with `/holaalerts filter` commands if you have permission.
