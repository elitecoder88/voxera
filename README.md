# Voxera 🎙️  
**Self-Hosted AI Voice Cloning & Text-to-Speech Platform**

Voxera is a full-stack AI application that enables users to generate speech from text and clone voices from short audio samples. The system is designed as a self-hosted, production-style SaaS with scalable infrastructure, GPU-based inference, and usage-based billing.

---

## 🚀 Features

- **Text-to-Speech (TTS)**  
  Generate high-quality speech with adjustable parameters (expression, flow, variation)

- **Zero-Shot Voice Cloning**  
  Clone a voice from a short audio sample directly in the browser (no fine-tuning required)

- **Voice Library**  
  Manage custom and prebuilt voices across multiple categories and locales

- **Waveform Audio Player**  
  Interactive playback with seek, pause/play, and download support

- **Generation History**  
  Store and replay previous generations with metadata

- **Multi-Tenant Architecture**  
  Team-based access with authentication and data isolation

- **Usage-Based Billing**  
  Metered pricing system based on characters generated and voice creation

- **Fully Responsive UI**  
  Mobile-first design with adaptive layouts and controls

---

## 🏗️ Tech Stack

- **Frontend:** Next.js, TypeScript, TailwindCSS  
- **Backend:** tRPC, Node.js  
- **Database:** PostgreSQL (Prisma ORM)  
- **Storage:** Cloudflare R2 (S3-compatible)  
- **AI Models:** Hugging Face (Chatterbox TTS)  
- **GPU Inference:** Modal (serverless GPU deployment)  
- **Authentication:** Clerk  
- **Billing:** Polar  

---

## ⚙️ System Architecture

Voxera is built as a modular system:

- Frontend handles user interaction, audio playback, and voice management  
- Backend manages API routing, authentication, and business logic  
- AI inference is handled via a GPU-deployed service  
- Audio files are stored in object storage (R2)  
- Billing and usage tracking are integrated into the workflow  

---

## 🛠️ Getting Started

### Prerequisites

- Node.js 20+
- PostgreSQL database
- Cloudflare R2 bucket
- Modal account (for GPU inference)
- Clerk account (authentication)
- Polar account (billing)

---

### Installation

```bash
git clone https://github.com/your-username/voxera.git
cd voxera
npm install