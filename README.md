# Simplexii

A professional Hugo static site for notes on Computing Science, Mathematics, and Artificial Intelligence.

## Features

- **Math-Friendly Typography**: Optimized for mathematical equations and LaTeX
- **Syntax Highlighting**: Code blocks with proper language support
- **Dark/Light Mode**: Built-in theme toggle
- **Clean Academic Layout**: Focused reading experience
- **Responsive Design**: Mobile-friendly layout
- **KaTeX Integration**: Beautiful math rendering
- **Prism.js Support**: Syntax highlighting for code

## Development

### Prerequisites

- [Hugo](https://gohugo.io/getting-started/installing/) (extended version recommended)
- Git

### Build & Preview

```bash
# Clone the repository
git clone https://github.com/gradient-machine/simplexii.git
cd simplexii

# Initialize submodules (if any)
git submodule update --init --recursive

# Start development server
hugo server -D

# Build for production
hugo --minify
```

### Deployment

This site is automatically deployed to GitHub Pages via GitHub Actions when changes are pushed to the `main` branch.

## Project Structure

```
simplexii/
├── content/              # Site content
│   ├── _index.md         # Homepage
│   └── posts/            # Blog posts
│       ├── ai-fundamentals/
│       ├── mathematics/
│       └── computing-science/
├── layouts/              # Page templates
│   ├── _default/         # Default layouts
│   └── shortcodes/       # Custom shortcodes
├── static/               # Static assets
├── themes/               # Hugo themes
│   └── simplexii/        # Custom theme
└── hugo.toml             # Configuration
```

## Writing Content

### Post Frontmatter

```toml
+++
title = "Your Post Title"
date = 2026-12-06T10:00:00Z
draft = false
description = "Brief description"
tags = ["tag1", "tag2"]
categories = ["Category"]
math = true  # Enable KaTeX for math rendering
+++
```

### Available Shortcodes

#### Equation
```markdown
{{< equation id="eq-label" >}}
$$
\\int_0^\\infty e^{-x^2} dx = \\frac{\\sqrt{\\pi}}{2}
$$
{{< /equation >}}
```

#### Image
```markdown
{{< img-resize src="image.png" display_width="60%" title="Title" caption="Figure 1: Description" >}}
```

## Adding New Content

1. Create a new post folder in `content/posts/`:
   ```bash
   mkdir -p content/posts/your-category
   hugo new posts/your-category/your-post.md
   ```

2. Edit the frontmatter:
   - Set `draft = false` to publish
   - Add relevant tags and categories
   - Set `math = true` for math content

3. Push changes to GitHub:
   ```bash
   git add .
   git commit -m "Add new post"
   git push origin main
   ```

## Customization

Edit `hugo.toml` for site-wide settings:

- `author` - Site author
- `description` - Site description
- `params.typography` - Font settings
- `params.layout` - Layout preferences

## License

MIT License

---

Generated with [Claude Code](https://claude.com/claude-code)
