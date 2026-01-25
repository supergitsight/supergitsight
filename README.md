# 🚀 **SuperGitSight — Data-Driven Intelligence for GitHub Profiles**

<p align="center">
  <img src="./public-assets/supergitsight.png" width="96" alt="SuperGitSight Logo" />
</p>

<h1 align="center">SuperGitSight</h1>

<p align="center"><strong>Data-Driven Intelligence for GitHub Profiles</strong></p>

<p align="center">
  <a href="https://www.supergitsight.xyz" target="_blank" rel="noopener noreferrer">🌐 Live Demo</a> • 
  <a href="#-features">✨ Features</a> • 
  <a href="#-how-it-works">📊 How It Works</a> • 
  <a href="#-tech-stack">🧩 Tech Stack</a> • 
  <a href="#-tools">🛠️ Tools</a> • 
  <a href="#-contributing">🤝 Contribute</a>
</p>

<p align="center">
  <img src="https://img.shields.io/github/stars/supergitsight/supergitsight?style=social" />
  <img src="https://img.shields.io/github/license/supergitsight/supergitsight" />
  <img src="https://img.shields.io/github/last-commit/supergitsight/supergitsight" />
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" />
  <img src="https://img.shields.io/twitter/follow/supergitsight?style=social" />
</p>

---

## 📌 Overview

**SuperGitSight** is a comprehensive platform that evaluates GitHub profiles using data-driven intelligence and advanced scoring systems. Whether you're a developer showcasing your work, a recruiter evaluating candidates, or an open-source maintainer understanding contributors — SuperGitSight provides objective metrics, contribution patterns, and developer signals.

The platform analyzes GitHub profiles using **KCRIM** (Consistency, Contribution, Reliability, Impact, Mastery) and **ACID** scoring frameworks to deliver comprehensive insights into developer activity, consistency, and impact.

---

## ✨ Features

### 🔍 **Profile Analysis**
- Comprehensive GitHub profile evaluation with KCRIM scoring
- Detailed metrics on contributions, consistency, reliability, impact, and mastery
- Contribution calendar and activity patterns
- Repository analysis and project health metrics

### 📊 **Developer Comparison**
- Side-by-side comparison of multiple GitHub profiles
- Ranking and insights generation
- Objective metrics for fair evaluation

### 🧩 **Tech Stack Analysis**
- Automatic detection of technologies used across repositories
- Language and framework identification
- Infrastructure and tooling insights

### 📈 **Contribution Analytics**
- Monthly contribution trends
- Open source contribution tracking
- Pull request and issue analysis
- Collaboration metrics

### 🎯 **Work Style Analysis**
- Coding patterns and collaboration style
- Project health indicators
- Development workflow insights

### 🏆 **Leaderboard**
- Rank developers based on KCRIM scores
- Discover top contributors and maintainers

### 🔍 **Search & Discovery**
- Search for developers by username
- Filter and explore profiles

---

## 📊 How It Works

### **KCRIM Scoring Framework**

SuperGitSight uses the **KCRIM** scoring system to evaluate GitHub profiles across five key dimensions:

- **Consistency (K)**: Regular participation and steady engagement patterns
- **Contribution (C)**: Active participation and breadth of involvement
- **Reliability (R)**: Completion rates and repository ownership strength
- **Impact (I)**: Ecosystem influence and reach of contributions
- **Mastery (M)**: Year-over-year growth and expertise development

### **ACID Scoring Framework**

The **ACID** framework provides additional evaluation metrics for comprehensive profile analysis.

### **Data Processing Pipeline**

1. **Data Collection**: Fetches profile data from GitHub GraphQL API
2. **Processing**: Analyzes contributions, repositories, and activity patterns
3. **Scoring**: Calculates KCRIM and ACID scores
4. **Storage**: Caches results for fast retrieval
5. **Visualization**: Presents insights through interactive dashboards

---

## 🛠️ Tools

SuperGitSight includes two powerful independent tools:

### 1. **RepoStack** 🔍
Discover the tech stack of any GitHub repository in seconds. Scan repositories to detect frameworks, tools, databases, and infrastructure without cloning or setup.

📖 [Read RepoStack Documentation](./app/(tools)/repo-stack/README.md)

### 2. **Stargazer Clip** 🎬
Generate beautiful animated videos celebrating the people who starred your GitHub repository. Create shareable clips perfect for social media and demos.

📖 [Read Stargazer Clip Documentation](./app/(tools)/stargazer-clip/README.md)

---

## 🧩 Tech Stack

- **Framework:** Next.js 16 (App Router)
- **Language:** TypeScript
- **UI:** Tailwind CSS, Radix UI, Shadcn/UI
- **Backend:** Next.js Server Actions, API Routes
- **Database:** PostgreSQL (Prisma ORM)
- **Caching:** Redis (ioredis)
- **Video Generation:** Remotion
- **Authentication:** Better Auth
- **Payments:** Dodo Payments
- **Analytics:** Vercel Analytics, Google Analytics
- **Infrastructure:** Vercel, Docker

---

## 🌐 Live Demo

👉 **[https://www.supergitsight.xyz](https://www.supergitsight.xyz)**  
Try SuperGitSight to analyze any GitHub profile and get comprehensive insights.

---

## 📦 Installation

Clone & run locally:

```bash
git clone https://github.com/supergitsight/supergitsight.git
cd supergitsight
npm install
```

### Prerequisites
- Node.js 18+
- PostgreSQL 16+
- Redis (for caching)
- GitHub Personal Access Token (for API access)

### Setup

1. **Configure environment variables** – copy `.env.example` to `.env.local`:
   ```bash
   cp .env.example .env.local
   ```
   
   Update `.env.local` with your configuration:
   ```env
   DATABASE_URL="postgresql://user:password@localhost:5432/supergitsight"
   REDIS_URL="redis://localhost:6379"
   NEXT_PUBLIC_APP_URL="http://localhost:3000"
   GITHUB_TOKEN="your_github_personal_access_token"
   
   # Authentication
   BETTER_AUTH_SECRET="your_secret_key"
   BETTER_AUTH_URL="http://localhost:3000"
   
   # Optional: AI providers for advanced features
   GEMINI_API_KEY="your_gemini_api_key"
   ```

2. **Generate GraphQL types and Prisma client**:
   ```bash
   npm run setup
   ```

3. **Prepare database**:
   ```bash
   npx prisma migrate dev
   npx prisma generate
   ```

4. **Start development server**:
   ```bash
   npm run dev
   # open http://localhost:3000
   ```

5. **(Optional) Docker setup**:
   ```bash
   docker-compose up -d
   ```

---

## 📚 Project Structure

```
supergitsight/
├── app/                    # Next.js App Router pages
│   ├── (dashboard)/       # Authenticated dashboard routes
│   ├── (public)/          # Public pages (home, search, compare)
│   └── (tools)/           # Independent tools (RepoStack, Stargazer Clip)
├── components/            # React components
├── lib/                   # Core library and utilities
│   ├── data/             # Data layer (GitHub API)
│   ├── processing/       # Processing layer (scoring, analysis)
│   ├── services/         # Service layer (orchestration)
│   └── utils/            # Shared utilities
├── prisma/               # Database schema
└── public/               # Static assets
```

For detailed architecture documentation, see [lib/README.md](./lib/README.md).

---

## 🤝 Contributing

Contributions, discussions, and feedback are welcome!

1. [Report an issue](https://github.com/supergitsight/supergitsight/issues/new/choose)
2. Fork the repo and create a feature branch
3. Make changes following the existing code style
4. Open a pull request with a clear description and screenshots where relevant

Open an issue or join the conversation in the Discussions tab.

---

## 📄 License

MIT License

Copyright (c) 2024 SuperGitSight

---

## 📫 Contact

* 🌐 Website: [https://www.supergitsight.xyz](https://www.supergitsight.xyz)
* 🐦 Twitter: [https://x.com/supergitsight](https://x.com/supergitsight)
* 💬 Discord: [Join Community](https://discord.gg/RdMYBFzQQn)
* 📧 Email: [supergitsight@gmail.com](mailto:supergitsight@gmail.com)
* 🐙 GitHub: [@supergitsight/supergitsight](https://github.com/supergitsight/supergitsight)

---

<div align="center">

Made with ❤️ by the SuperGitSight Team

[⭐ Star us on GitHub](https://github.com/supergitsight/supergitsight) • [🐛 Report a bug](https://github.com/supergitsight/supergitsight/issues/new?template=bug_report.yml) • [💡 Request a feature](https://github.com/supergitsight/supergitsight/issues/new?template=feature_request.yml)

</div>
