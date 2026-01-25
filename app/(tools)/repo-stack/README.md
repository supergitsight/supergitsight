# 🔍 RepoStack — GitHub Repository Tech Stack Scanner

<p align="center">
  <strong>Discover the tech stack of any GitHub repository in seconds</strong>
</p>

---

## 📌 Overview

**RepoStack** is a powerful tool that analyzes GitHub repositories to detect technologies, frameworks, tools, databases, and infrastructure. Scan any public repository without cloning or setup to instantly understand what technologies power the codebase.

RepoStack is part of the SuperGitSight platform, designed to help developers understand technology stacks and make informed decisions about dependencies, frameworks, and tools.

---

## ✨ Features

### 🚀 **Complete Stack Detection**
Detects the full tech stack used in a repository across multiple layers:
- **Languages & Runtimes** - Programming languages, runtime environments
- **Frameworks & Libraries** - Frontend, backend, and full-stack frameworks
- **Databases & Storage** - SQL, NoSQL, and storage solutions
- **DevOps & Infrastructure** - CI/CD, cloud platforms, containerization
- **AI & ML Libraries** - Machine learning and AI frameworks
- **Frontend & UI** - UI libraries, CSS frameworks, design systems
- **Developer Tooling** - Build tools, linters, formatters
- **SaaS & Platform Tools** - Third-party services and integrations

### ⚡ **Instant Analysis**
- Scan repositories in **~2 seconds** without cloning
- No setup or installation required
- Just paste the GitHub repository URL and view results

### 📊 **Comprehensive Detection**
RepoStack analyzes:
- **Dependencies** - Package managers (npm, pip, cargo, go.mod, etc.)
- **Configuration files** - Framework and tool configuration files
- **File patterns** - Technology-specific file signatures and patterns
- **File extensions** - Language and framework file extensions
- **Lock files** - Dependency lock files for accurate version detection

### 📥 **Export Results**
Export the detected tech stack in multiple formats:
- **JSON** - Structured data for programmatic use
- **Markdown** - Clean, readable format for documentation
- **PNG** - Shareable image format

---

## 🎯 Use Cases

- **Research & Discovery**: Understand what technologies popular projects use
- **Dependency Analysis**: Evaluate dependencies before adopting a library
- **Learning**: Discover tech stacks used in well-known repositories
- **Documentation**: Generate tech stack documentation for your projects
- **Recruitment**: Understand technology requirements for projects

---

## 📋 Repository Requirements

To ensure quality and accuracy, repositories must meet the following criteria:

- ✅ **Public repositories only** (no private repos)
- ✅ **Not a template or fork**
- ✅ **Not archived**
- ✅ **More than 10 stars**
- ✅ **Active in the last 2 years**
- ✅ **Less than 2GB in disk size**

---

## 🚀 Usage

### Web Interface

1. Visit the [RepoStack tool](https://www.supergitsight.com/repo-stack)
2. Paste a GitHub repository URL (e.g., `https://github.com/vercel/next.js`)
3. Click "Scan Repository"
4. View the detected tech stack organized by category
5. Export results in your preferred format

### Example Repositories

Try scanning these popular repositories:
- `vercel/next.js` - Next.js framework
- `facebook/react` - React library
- `microsoft/vscode` - VS Code editor
- `nodejs/node` - Node.js runtime

---

## 🔧 How It Works

RepoStack uses an advanced scanning system that:

1. **Fetches Repository Data**: Retrieves repository structure and files via GitHub API
2. **Pattern Matching**: Analyzes file names, extensions, and content patterns
3. **Dependency Parsing**: Reads package manager files (package.json, requirements.txt, Cargo.toml, etc.)
4. **Configuration Detection**: Identifies framework and tool configuration files
5. **Technology Mapping**: Maps detected signals to known technologies
6. **Categorization**: Organizes technologies by type (language, framework, database, etc.)

The detection system is continuously updated to support the latest technologies and tools.

---

## 🛠️ Technology Detection

RepoStack maintains a comprehensive database of technologies with native support for:

- **50+ Programming Languages**
- **100+ Frameworks & Libraries**
- **30+ Databases & Storage Solutions**
- **40+ DevOps & Infrastructure Tools**
- **20+ AI & ML Libraries**
- **And many more...**

---

## 📝 Contributing

If you don't see a well-known technology in the detection list, you can help improve RepoStack:

1. **Make a Feature Request**: [Open an issue](https://github.com/supergitsight/supergitsight/issues/new?template=feature_request.yml) describing the technology
2. **Contribute Directly**: [Fork the repository](https://github.com/supergitsight/supergitsight) and add detection patterns
3. **Report Issues**: [Report bugs](https://github.com/supergitsight/supergitsight/issues/new?template=bug_report.yml) or false positives

---

## 🔗 Related Links

- **Main App**: [SuperGitSight](https://www.supergitsight.com)
- **About Page**: [Learn more about RepoStack](https://www.supergitsight.com/repo-stack/about)
- **GitHub Repository**: [@supergitsight/supergitsight](https://github.com/supergitsight/supergitsight)

---

## 📄 License

Part of the SuperGitSight platform. See the main [LICENSE](../../../LICENSE) file for details.

---

<div align="center">

Made with ❤️ as part of SuperGitSight

[⭐ Star on GitHub](https://github.com/supergitsight/supergitsight) • [🌐 Visit Website](https://www.supergitsight.xyz)

</div>
