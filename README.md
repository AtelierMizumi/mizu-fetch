# mizu-fetch

A system fetch for your terminal with two screens, like a Nintendo DS. It stays open and updates CPU, memory and swap as you watch.

- **Two screens** that fold into a compact layout in a small terminal
- **Live readings** instead of a single snapshot
- **Your colours,** set in a TOML file

## Install

With Rust 1.85 or newer:

```bash
git clone https://github.com/AtelierMizumi/mizu-fetch.git
cd mizu-fetch
cargo install --path .
```

Run `mizu`, and press `q` to quit.

## Configuration

mizu-fetch creates a configuration file at `~/.config/mizu-fetch/config.toml` on first run.

You can customize colors using standard names, HEX codes, or ANSI index numbers.

**Example Config (Catppuccin Mocha):**

```toml
[theme]
border_color = "#89b4fa"
title_color = "#cba6f7"
text_color = "#cdd6f4"
key_color = "#f38ba8"
value_color = "#fab387"
gauge_cpu_low = "#a6e3a1"
gauge_cpu_high = "#f38ba8"
gauge_ram = "#f9e2af"
```

## Built with

*   **Language**: Rust
*   **TUI Framework**: [Ratatui](https://github.com/ratatui-org/ratatui)
*   **System Info**: `sysinfo` crate
*   **Architecture**: TEA (The Elm Architecture) / Model-View-Update pattern.

## License

GPL-3.0, see [LICENSE](LICENSE).
