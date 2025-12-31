# Memory Management

Yuki handles memory in three distinct stages to ensure you never lose data while keeping the model's performance high.

### 1. History (The Active Context)
Stored in `history/history_[name].json`. This contains every single message exchanged in the current session. As this file grows, the model may become slower or hit its "Context Limit."

### 2. Summaries (The Compression)
When you type `summarize`, Yuki sends your entire history to the LLM and asks for a 4-point summary. 
* The **History** file is deleted.
* A new **Summary** file is created in `chats/`.
* On the next message, Yuki only sends the summary, freeing up thousands of tokens for new conversation.

### 3. Backups (The Archive)
Typing `clear` doesn't just delete your data. It moves your current history into `backups/` with a Unix timestamp (e.g., `log_chat_1735665360.json`). This allows you to recover important notes later.

```
