# devphp

Lightweight PHP Development Server Manager for Linux.

`devphp` is a small Bash CLI tool that simplifies working with PHP's built-in development server.  
It adds process management, logging, colored output, and convenient commands like `status`, `stop`, and `logs`.

---

## ✨ Features

- Automatically finds a free port (starting from 8000)
- Optionally allows custom port (`--port=9000`)
- Automatically stops previous running instance
- Stores PID and port in `/tmp`
- Streams logs
- Cleans log file
- Colored CLI output
- Simple and fast — no nginx required

---

## 📦 Requirements

- Linux
- Bash
- PHP installed
- `lsof` installed
- `xdg-open` (optional, for auto-opening browser)

---

## 🚀 Installation

### 1. Create script file

```bash
nano ~/bin/devphp
```

Paste the script inside.

---

### 2. Make it executable

```bash
chmod +x ~/bin/devphp
```

---

### 3. Ensure `~/bin` is in your PATH

Add this to your `~/.bashrc` if needed:

```bash
export PATH="$HOME/bin:$PATH"
```

Reload:

```bash
source ~/.bashrc
```

Now you can run:

```bash
devphp
```

---

## 🧠 How It Works

When started, `devphp`:

1. Stops any previously running `devphp` server
2. Finds a free port (if not specified)
3. Starts PHP built-in server (`php -S`)
4. Stores:
   - PID → `/tmp/devphp.pid`
   - Port → `/tmp/devphp.port`
5. Logs all output to:
   ```
   /tmp/devphp.log
   ```

---

## 📘 Usage

### Start server (current directory)

```bash
devphp
```

---

### Start specific directory

```bash
devphp public
```

---

### Start with custom port

```bash
devphp --port=9000
```

or

```bash
devphp public --port=8080
```

---

### Start without opening browser

```bash
devphp --no-browser
```

---

## 🔧 Commands

### Stop server

```bash
devphp stop
```

Stops running instance and cleans PID/port files.

---

### Show status

```bash
devphp status
```

Displays:

- Running state
- PID
- URL
- Log file location

---

### Stream logs

```bash
devphp logs
```

Uses `tail -f` to show real-time logs.

Exit with:

```
Ctrl + C
```

---

### Delete log file

```bash
devphp clean-logs
```

Removes `/tmp/devphp.log`.

---

### Show help

```bash
devphp help
```

Displays built-in usage documentation.

---

## 🗂 Files Used

| File | Purpose |
|------|---------|
| `/tmp/devphp.pid`  | Stores running process ID |
| `/tmp/devphp.port` | Stores active port |
| `/tmp/devphp.log`  | Stores server logs |

---

## 🔄 Typical Workflow

```bash
cd my-project
devphp
# develop...
devphp status
devphp logs
devphp stop
```

---

## 🎯 Why Use devphp?

Instead of:

- Writing nginx configs
- Managing ports manually
- Losing track of background processes

You get:

- One simple command
- Clean process management
- Real-time logs
- Zero configuration

Perfect for:

- Testing PHP snippets
- Small experiments
- Quick API mockups
- Learning new PHP features

---

## 🛠 Future Ideas

- `--host=0.0.0.0`
- Router auto-detection
- Multi-instance mode
- Version flag
- Packaging as installable CLI tool

---

## 📝 License

MIT (or use however you like).

---

Happy hacking 🚀
