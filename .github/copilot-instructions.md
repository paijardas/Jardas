# Copilot Instructions for Jardas

## Project Overview
**Jardas** is a streamer portfolio/hub project for PaiJardas, a Portuguese-speaking content creator. Currently, it contains a single static HTML page embedded in `README.md` showcasing:
- Upcoming stream schedules
- Casino/partnership information
- Social media links (Twitch, TikTok, Discord)

This is an early-stage project with significant room for growth and expansion.

## Architecture & Structure
- **Current State**: Single-file HTML page (embedded in README.md)
- **Future Direction**: Expected to evolve into a proper web application
- **No external dependencies** currently configured
- **No build process** currently established

When expanding this project, consider:
1. Extracting HTML to separate files (if using HTML/CSS/JS)
2. Establishing a web framework (if upgrading to Node.js/React/Vue/Python)
3. Adding environment configuration for social media links and partnership data

## Key Patterns & Conventions
- **Language**: Portuguese content (pt-BR/pt-PT)
- **Styling**: Dark theme (`#111` background, `#f90` orange accents)
- **Content Structure**: Sections for events, partnerships, and social links
- **Responsive Design**: Uses viewport meta tag, max-width: 900px containers

## Development Workflow
- **No build system**: Currently edit README.md directly for HTML changes
- **Version Control**: Simple git-based workflow (initial commit)
- **Testing**: Not yet implemented; establish when project grows

## Important Notes for AI Agents
1. **Multilingual Content**: Keep Portuguese variable names, comments, and content intact
2. **Social Media URLs**: Currently hardcoded in HTML; plan for environment variables or config file if expanding
3. **Placeholder Content**: Image URLs and live links marked with "---" or "PASTE_HERE" - preserve these markers during updates
4. **Styling Approach**: All CSS is inline within `<style>` tags - consolidate if extracting to separate files

## Next Steps (Not Yet Implemented)
- Hosting/deployment configuration
- Backend API (if needed for dynamic content)
- Database (if needed for scheduled events or partnerships)
- Testing framework
- Build process

When adding features, document new conventions in this file to keep future AI agents informed.
