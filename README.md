# Replica

Replica is an advanced AI-powered developer tool that converts screenshots, mockups, Figma designs, and screen recordings into clean, functional, production-ready code.

---

## 🚀 Key Features

* **Design to Code**: Instantly generate clean code from any layout image.
* **Recording to Code**: Translate screen recordings of web interactions directly into functional prototypes.
* **Multi-Framework Support**: Works with standard modern web stacks.
* **Intelligent Asset Preservation**: Reuses real images and logos from original designs for visual fidelity.

### Supported Stacks
* HTML + Tailwind CSS
* HTML + Vanilla CSS
* React + Tailwind CSS
* Vue + Tailwind CSS
* Bootstrap
* Ionic + Tailwind CSS

### Supported AI Models
* **Gemini 3 Flash & Gemini 3.1 Pro** (Recommended for design analysis and asset extraction)
* **GPT-5.5 & GPT-5.4 Mini**
* **Claude 4.6 & 4.8**
* **Replicate (z-image-turbo)** (For fallback/in-situ image generation)

---

## 🛠 Getting Started

Replica runs with a FastAPI backend and a React/Vite frontend.

### 1. API Keys Configuration

You need at least one model provider key. Having all keys configured allows the app to cycle through various models to deliver the highest quality output.

| Provider Key | Role in Replica | Recommended Stack Usage |
| :--- | :--- | :--- |
| `OPENAI_API_KEY` | Powers GPT code generation variants | Optional |
| `ANTHROPIC_API_KEY` | Powers Claude code generation variants | Optional |
| `GEMINI_API_KEY` | Powers Gemini variants, assets extraction, and video parsing | **Highly Recommended** |
| `REPLICATE_API_KEY` | Powers image generation, background removal, and editing | **Highly Recommended** |

### 2. Setup the Backend

Ensure you have Python 3.10+ and Poetry installed.

```bash
cd backend

# Create .env and configure your keys
echo "GEMINI_API_KEY=your-gemini-key" > .env
echo "REPLICATE_API_KEY=your-replicate-key" >> .env
echo "OPENAI_API_KEY=your-openai-key" >> .env
echo "ANTHROPIC_API_KEY=your-anthropic-key" >> .env

# Install dependencies
poetry install

# Install Playwright Chromium (required for screenshot preview capability)
poetry run playwright install chromium

# Start the FastAPI server
poetry run uvicorn main:app --reload --port 7001
```

> **Note**: Screenshot preview automatically activates when Chromium is installed. This allows the backend to visually render the generated code and refine it before completion.

### 3. Setup the Frontend

Ensure you have Node.js and `pnpm` installed.

```bash
cd frontend

# Install package dependencies
pnpm install

# Run Vite dev server
pnpm dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser to start using Replica.

---

## 🐳 Docker Deployment

To run Replica using Docker:

1. Configure your keys in a `.env` file in the root directory:
   ```env
   OPENAI_API_KEY=sk-your-key
   GEMINI_API_KEY=your-key
   REPLICATE_API_KEY=your-key
   ```
2. Start the services:
   ```bash
   docker-compose up -d --build
   ```

The application will be accessible at [http://localhost:5173](http://localhost:5173).

---

## 🙋‍♂️ FAQs

* **How do I fix backend setup errors?**
  Refer to the [Troubleshooting Guide](https://github.com/arsonic-dev/Replica/blob/main/Troubleshooting.md) or open an issue on GitHub.
* **How do I get an OpenAI API key?**
  Follow the steps in [Troubleshooting.md](https://github.com/arsonic-dev/Replica/blob/main/Troubleshooting.md) to set up billing and tiers.
* **Can I run behind an OpenAI proxy?**
  Yes. Define `OPENAI_BASE_URL` in `backend/.env` or in the frontend Settings dialog (e.g., `https://your-proxy-domain.com/v1`).
* **How do I customize the backend host address?**
  You can set `VITE_HTTP_BACKEND_URL` and `VITE_WS_BACKEND_URL` in `frontend/.env.local`.
* **UTF-8 errors on Windows?**
  Ensure your `.env` file is saved with UTF-8 encoding (e.g., using Notepad++ or VS Code).

---

## 📚 Examples of Replications

* **New York Times**: Replicated layout grids, header elements, article directories, and typography.
* **Instagram**: Captured the feed container, login workflows, sidebars, and structural margins.
* **Hacker News**: Reproduced the minimalist table design, list pagination, and custom accent styles.
