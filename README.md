# Madock Integration

![Build](https://github.com/faradey/madock-idea-plugin/workflows/Build/badge.svg)

<!-- Plugin description -->
**Madock Integration** is a JetBrains IDE plugin for [Madock](https://github.com/faradey/madock) — a Docker-based development environment tool for web projects (PHP, Node.js, Python, Go, and more).

The plugin provides a tool window with 8 tabs to manage your Madock environment directly from the IDE, without switching to the terminal:

- **Actions** — run Bash, CLI, Composer, Magento, Node.js, and n98-magerun commands inside containers
- **Container** — start, stop, restart, rebuild containers; setup new projects with full configuration options
- **DB** — view database info, execute SQL queries, export/import databases, sync from remote environments (dev/stage/prod)
- **Debug** — enable/disable Xdebug and Profiler; auto-configure PhpStorm remote debug server
- **Config** — list and set project configuration parameters
- **Scopes** — manage project scopes
- **Services** — enable/disable individual services (nginx, redis, elasticsearch, rabbitmq, and more)
- **Other** — manage SSL, browser, snapshots, logs, cron, and Docker pruning

Each tab includes an embedded terminal showing command output in real time.
<!-- Plugin description end -->

## Requirements

- [Madock](https://github.com/faradey/madock) installed and available in `$PATH`
- Any JetBrains IDE version 2024.2+: PhpStorm, IntelliJ IDEA, WebStorm, PyCharm, GoLand, RubyMine, and others

> **Note:** The Debug tab's *PhpStorm Configure* button (automatic PHP Server and Remote Debug setup) is available only in PhpStorm.

## Configuration

Go to **Settings > Tools > Madock** to set the path to the Madock executable. The plugin will attempt to detect it automatically via `which madock`.

## Installation

- Using the IDE built-in plugin system:

  <kbd>Settings</kbd> > <kbd>Plugins</kbd> > <kbd>Marketplace</kbd> > <kbd>Search for "Madock Integration"</kbd> > <kbd>Install</kbd>

