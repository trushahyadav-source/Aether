# MyAI (web version)

A single-file chat app (`index.html`) you can host for free on **GitHub Pages**.
It can talk to a model on your own computer (Ollama) or run a small model directly in your browser.

## Publish on GitHub Pages

1. Create a new public repository on github.com (for example `my-own-ai`).
2. Upload `index.html` and this `README.md` (use **Add file > Upload files**, or git).
3. Go to **Settings > Pages**. Under **Build and deployment**, set **Source** to *Deploy from a branch*, choose branch `main` and folder `/ (root)`, then **Save**.
4. After a minute your site is live at `https://YOUR-USERNAME.github.io/my-own-ai/`.

Using git instead:

```bash
git init
git add .
git commit -m "MyAI web app"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/my-own-ai.git
git push -u origin main
```

## Option A: In-browser model (easiest, no install)

Choose **In-browser model** in the header. The first message downloads the model (about 0.5 to 2 GB) and caches it. It then runs fully on your device using WebGPU. Works best in desktop Chrome or Edge.

## Option B: Local Ollama (more powerful models)

1. Install [Ollama](https://ollama.com/download) and run `ollama pull llama3.2`.
2. Allow your website to talk to Ollama, then start it:

   **Mac / Linux**
   ```bash
   OLLAMA_ORIGINS="*" ollama serve
   ```
   **Windows (PowerShell)**
   ```powershell
   $env:OLLAMA_ORIGINS="*"; ollama serve
   ```
   (Quit the Ollama tray app first if it is already running.)
   For better security, replace `*` with `https://YOUR-USERNAME.github.io`.

3. Open your GitHub Pages site, choose **Local Ollama**, and click **Test connection**.

Your chats go from your browser straight to your own computer. Nothing is sent to GitHub.
Note: Safari may block a secure site from calling `http://localhost`. Use Chrome, Edge or Firefox.

## Use your own documents

Open **Settings**, choose `.txt` or `.md` files, and ask questions. The app finds the most relevant parts and gives them to the model. Files stay in your browser and are never uploaded. Don't put private documents in the repository itself.

## Customize

- **Personality:** edit the system prompt in Settings, or change the default text in `index.html`.
- **More in-browser models:** add options to the `webllmModel` dropdown. IDs are listed at https://mlc.ai/models.
