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