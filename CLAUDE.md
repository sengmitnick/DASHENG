# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a personal website replication project that recreates Andrej Karpathy's personal website (https://karpathy.ai/) in Chinese. The project is a static HTML/CSS website with no build process or frameworks.

## Project Structure

- `index.html` - Main Chinese version of the website
- `index.ak.html` - Alternative version (appears to be identical or near-identical to index.html)
- `files/` - Contains all static assets (images, CSS, SVG icons)
  - `style.css` - Main stylesheet for the website
  - Images: profile photos, logos, talk thumbnails
  - SVG icons: social media icons (Twitter, GitHub, RSS, email)
- `提示词.md` - Contains prompts used for AI-assisted development
- `clacky 问题总结/` - Documentation of issues encountered during development

## Development Workflow

This project uses AI-assisted development. Based on the project documentation:

1. **Image-to-HTML Conversion**: The website was created by providing screenshots to AI and requesting high-fidelity HTML replicas using Tailwind CSS (though the actual implementation uses vanilla CSS)
2. **Iterative Refinement**: Issues are documented in the `clacky 问题总结/` directory

## Common Tasks

Since this is a static website with no build tools:

- **View the website**: Open `index.html` directly in a browser, or use Docker (see below)
- **Edit content**: Modify `index.html` directly
- **Edit styles**: Modify `files/style.css`
- **Add images**: Place files in the `files/` directory and reference them

### Docker Deployment

The project includes Docker support for easy deployment:

```bash
# Build and run using Docker Compose (recommended)
docker-compose up -d

# Or build and run manually
docker build -t dasheng-ai-web .
docker run -d -p 3000:3000 --name dasheng-ai-web dasheng-ai-web

# Stop the container
docker-compose down
# or
docker stop dasheng-ai-web

# View logs
docker-compose logs -f
# or
docker logs -f dasheng-ai-web
```

After starting, the website will be available at: http://localhost:3000

**Docker Files:**
- `Dockerfile` - Uses nginx:alpine to serve static files
- `nginx.conf` - Nginx configuration for port 3000
- `docker-compose.yml` - Simplified startup configuration
- `.dockerignore` - Excludes unnecessary files from the Docker image

## Known Issues

Based on the documentation in `clacky 问题总结/index.md`:

1. **Image Loading**: Two implementation approaches exist - direct loading in HTML vs. TypeScript-controlled loading
2. **Text Overflow**: Code text overflow issues may occur in certain sections
3. **Manual + AI Edits**: When manually editing code and then asking AI to make further changes, AI may revert manual changes. Clear context before AI edits to avoid this.

## Important Notes

- This is a purely static site - no JavaScript frameworks, no build process, just HTML and CSS
- The website is intentionally lightweight and framework-free
- All text content is in Chinese (translated from the original English Andrej Karpathy website)
- The project includes Microsoft Translator attributes (`_msttexthash`, `_msthash`) suggesting some content was machine-translated
