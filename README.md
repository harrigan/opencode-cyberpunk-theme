# Cyberpunk Theme for Opencode

![Screenshot](assets/screenshot.png)

A dark theme for Opencode inspired by the [Cyberpunk
Theme](https://github.com/n3mo/cyberpunk-theme.el) for Emacs.

## Installation

### Global Installation

1. Create the themes directory:

```bash
mkdir -p ~/.config/opencode/themes
```

2. Download the theme file:

```bash
curl -o ~/.config/opencode/themes/cyberpunk.json https://raw.githubusercontent.com/harrigan/opencode-cyberpunk-theme/master/.opencode/themes/cyberpunk.json
```

That's it!

## Usage

### Using the Theme

Open Opencode and type `/theme` and select `cyberpunk`.

Or, add it to your `opencode.json` config:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "theme": "cyberpunk"
}
```

### Terminal Requirements

For best results, ensure your terminal supports **truecolor** (24-bit
color).

## License

MIT License - see [LICENSE](LICENSE) file for details.

## Acknowledgments

- Inspired by
  [cyberpunk-theme.el](https://github.com/n3mo/cyberpunk-theme.el) by
  Nicholas M. Van Horn
