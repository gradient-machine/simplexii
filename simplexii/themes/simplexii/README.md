# Simplexii Theme

A professional Hugo theme designed for Computing Science, Mathematics, and AI content.

## Features

- **Math-Friendly Typography**: Optimized for mathematical equations and LaTeX
- **Syntax Highlighting**: Code blocks with proper language support
- **Dark/Light Mode**: Built-in theme toggle
- **Clean Academic Layout**: Focused reading experience
- **Responsive Design**: Mobile-friendly layout
- **KaTeX Integration**: Beautiful math rendering
- **Prism.js Support**: Syntax highlighting for code

## Usage

```toml
# config.toml
theme = "simplexii"

[params]
  author = "Your Name"
  description = "Notes on CS, Math, and AI"
```

## Available Shortcodes

### Equation
```markdown
{{< equation id="eq-label" >}}
$$
\\int_0^\\infty e^{-x^2} dx = \\frac{\\sqrt{\\pi}}{2}
$$
{{< /equation >}}
```

### Image Resize
```markdown
{{< img-resize src="image.png" display_width="60%" title="Title" caption="Figure 1: Description" >}}
```

## Configuration

See the main `hugo.toml` for available parameters.