# Installation Guide

### Prerequisites
* **Inference Server:** You need [llama.cpp](https://github.com/ggerganov/llama.cpp) installed.
* **Rust:** (For the high-performance client) Install via `rustup`.
* **Python 3.10+:** (For the simple client).

### Step-by-Step Setup

1. **Clone the Repository**
   ```bash
   git clone [https://github.com/your-username/yuki_client.git](https://github.com/your-username/yuki_client.git)
   cd yuki_client

```

2. **The Global Directory**
Yuki stores all data in `~/yuki_client`. The Rust client will attempt to create these folders automatically on first run:
* `/history`
* `/chats`
* `/backups`


3. **Running the Rust Client**
```bash
cd rust
cargo run --release

```



