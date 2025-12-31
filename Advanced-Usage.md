### Remote Inference (The GPU Tunnel)
If your GPU is on a powerful desktop or a cloud VM, but you want to chat from your laptop:

1. **Start llama-server on the Remote Machine:**
   ```bash
   ./llama-server -m model.gguf --port 8080

```

2. **Open a Tunnel on your Local Machine:**
```bash
ssh -L 8080:localhost:8080 user@remote-ip

```


3. **Run Yuki locally.** It will think the server is at `127.0.0.1:8080` and work perfectly.

### Troubleshooting

* **Connection Refused:** Ensure `llama-server` is actually running and the port matches `SERVER_URL` in `main.rs`.
* **Garbage Output:** Check that your model's GGUF chat template matches the format Yuki sends (Standard OpenAI Chat format).

```

---

### How to add this to your GitHub:
1. Go to your repo and click the **Wiki** tab.
2. Click **Create the first page**. Name it `Home` and paste the Home content.
3. On the right sidebar, click **New Page**.
4. Name the new pages exactly as they appear in the double brackets (e.g., `Installation Guide`) and paste the corresponding content.

**Would you like me to create a "Technical Specs" page that explains the Rust crates (Reqwest, Toki, etc.) you used?**

```