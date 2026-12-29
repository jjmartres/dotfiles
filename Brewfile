## Configure where our applications go
cask_args appdir: "/Applications" if OS.mac?

## Taps
tap "AlexsJones/llmfit", trusted: true                                                           # Formulae for Homebrew
tap "aquasecurity/trivy", trusted: true                                                          # Tap for the Trivy security scanner
tap "doganarif/tap", trusted: true                                                               # Formulae for Homebrew
tap "fairwindsops/tap", trusted: true                                                            # Formulae for Homebrew
tap "hashicorp/tap", trusted: true                                                               # Tap for Hashicorp tools
tap "jundot/omlx", "https://github.com/jundot/omlx", trusted: true if OS.mac?                    # Tap for omlx
tap "lusingander/tap", trusted: true                                                             # Formulae for Homebrew
tap "robusta-dev/homebrew-krr", trusted: true                                                    # Formulae for Homebrew
tap "safedep/tap", trusted: true                                                                 # Tap for safedep
tap "vladkens/tap", trusted: true                                                                # Formulae for Homebrew
tap "anomalyco/tap", trusted: true                                                               # Formulae for Homebrew
tap "terraform-linters/tap", trusted: true                                                       # Tap for TFLint
tap "wxtsky/tap", trusted: true                                                                  # Formulae for Homebrew
tap "kosmorro/tap", trusted: true                                                                # Formulae for Homebrew (Kosmorro)
tap "ARahim3/mlx-dspark", "https://github.com/ARahim3/mlx-dspark", trusted: true                 # Tap for MLX DSpark
tap "funstuie-bit/jukeboxcli", "https://github.com/funstuie-bit/JukeboxCli.git", trusted: true if OS.mac? # Tap for Jukebox CLI
tap "jjmartres/tap", trusted: true                                                               # Personal tap (apollosim)

## Fonts
cask "font-iosevka-nerd-font"
cask "font-jetbrains-mono-nerd-font"
cask "font-sf-mono" if OS.mac?
cask "font-sf-pro" if OS.mac?
cask "sf-symbols" if OS.mac?

## Shell Utilities
brew "aria2"                                    # A modern, lightweight, and efficient download utility
brew "ast-grep"                                 # Structural search and replace for code
brew "atuin"                                    # Sync, search and backup shell history with Atuin
brew "bat"                                      # Cat clone with syntax highlighting and Git integration
brew "binutils"                                 # Collection of binary tools
brew "btop"                                     # A monitor of resources
brew "coreutils"                                # Basic command-line utilities (ls, cp, etc.)
brew "curl"                                     # Tool to transfer data from/to a server
brew "dnstracer"                                # Traces DNS query paths
brew "eza"                                      # ls replacement easy to use and simple to install
brew "fastfetch"                                # Fast system information script
brew "fd"                                       # Simple, fast and user-friendly alternative to find
brew "findutils"                                # Utilities for finding files
brew "fish"                                     # Fish shell (alternative to zsh)
brew "fisher"                                   # Plugin manager for fish
brew "fzf"                                      # Fuzzy finder for the command line
brew "gawk"                                     # GNU version of the awk text processing tool
brew "gmp"                                      # GNU Multiple Precision Arithmetic Library
brew "gnu-getopt"                               # GNU version of getopt for command-line options
brew "gnu-indent"                               # GNU program for indenting C code
brew "gnu-sed"                                  # GNU stream editor for text manipulation
brew "gnu-tar"                                  # GNU version of the tar archiving utility
brew "gnutls"                                   # GNU Transport Layer Security library
brew "go-task"                                  # Task runner / simpler Make alternative written in Go
brew "grep"                                     # Command-line utility for searching plain-text data sets
brew "httpie"                                   # Command line HTTP client
brew "macmon" if OS.mac?                        # Monitor CPU, memory, network, disk, and process activity on your Mac
brew "moreutils"                                # Additional Unix utilities
brew "nmap"                                     # Network exploration tool and security scanner
brew "nushell"                                  # Modern shell for the GitHub era
brew "openssh"                                  # OpenBSD Secure Shell tools (ssh, scp, etc.)
brew "pstree"                                   # Displays running processes as a tree
brew "readline"                                 # Library for interactive command-line editing
brew "rename" if OS.mac?                        # Utility for batch renaming files
brew "ripgrep"                                  # Line-oriented search tool that recursively searches directories
brew "rlwrap"                                   # Adds readline input editing to other utilities
brew "rsync"                                    # Utility for synchronizing files and directories
brew "shfmt"                                    # Shell formatter with support for bash and zsh
brew "socat"                                    # Multipurpose relay tool
brew "sqlite3"                                  # Command-line interface for SQLite databases
brew "ssh-copy-id"                              # Copies your public key to a remote host for passwordless login
brew "sslscan"                                  # Tests SSL/TLS services to find supported cipher suites
brew "starship"                                 # Cross-shell prompt for any shell
brew "stow"                                     # Manages symbolic links for package installation
brew "superfile"                                # Terminal-based file manager
brew "tmux"                                     # Terminal multiplexer
brew "tree"                                     # Displays directory contents in a tree-like format
brew "uni2ascii"                                # Converts Unicode strings to ASCII equivalents
brew "vivid"                                    # Generator for the LS_COLORS environment variable
brew "watch"                                    # Executes a program periodically, showing output in full screen
brew "wget"                                     # Tool to download files from the web
brew "z"                                        # Jump to frequently used directories
brew "zlib"                                     # Compression library
brew "zoxide"                                   # Smarter cd command, learns your habits

## Improve macOS UI Experience
brew "mole" if OS.mac?                          # Deep clean and optimize your Mac

## Versioning (Git)
brew "diff-so-fancy"                            # Compare anything with git
brew "gh"                                       # GitHub CLI
brew "git"                                      # Distributed version control system
brew "git-crypt"                                # Transparent file encryption in Git
brew "git-lfs"                                  # Git extension for versioning large files
brew "glab"                                     # GitLab CLI
brew "lazygit"                                  # Simple terminal UI for git commands
brew "mercurial"                                # Distributed revision control system
brew "serie"                                    # A rich git commit graph in your terminal
brew "tuicr"                                    # Code review in your terminal

## Development Tools
brew "asdf"                                     # Extendable version manager with support for Ruby, Node.js, Elixir, Erlang & more
brew "atac"                                     # A terminal client for the API
brew "cmake"                                    # Cross-platform build system generator
brew "csvkit"                                   # A suite of command-line tools for converting to and working with CSV
brew "gcc"                                      # GNU Compiler Collection
brew "glow"                                     # Render markdown on the terminal
brew "golangci-lint"                            # Fast linters runner for Go
brew "harper"                                   # Free grammar checker that respects your privacy
brew "jq"                                       # Lightweight and flexible command-line JSON processor
brew "libpq"                                    # PostgreSQL C client library
brew "lua"                                      # Powerful, lightweight programming language
brew "lua-language-server"                      # Language Server Protocol implementation for Lua
brew "luajit", args: ["HEAD"]                   # High-performance Lua JIT compiler (HEAD version)
brew "markdown-toc"                             # Generate table of contents for Markdown files
brew "mysql-client"                             # MySQL command-line client
brew "neovim"                                   # Hyperextensible Vim-based text editor
brew "nvm"                                      # Node.js version management
brew "pnpm"                                     # Fast, disk space efficient package manager
brew "poetry"                                   # Python dependency management and packaging tool
brew "prettier"                                 # Opinionated code formatter
brew "prettierd"                                # Opinionated code formatter (daemon)
brew "pydantic"                                 # Data validation and settings management using Python type hints
brew "python@3.11"                              # Required dependency for omlx
brew "python@3.13"                              # Required dependency for gcloud-cli
brew "rust"                                     # Systems programming language
brew "tree-sitter-cli"                          # CLI tool for managing Tree-sitter parsers
brew "uv"                                       # Fast Python package and project manager
brew "worktrunk"                                # CLI for git worktree management, designed for running AI agents in parallel
brew "yq"                                       # Portable command-line YAML processor
brew "herdr"                                    # The runtime coding agents
brew "tuios"                                    # A terminal window manager that knows what your agents are doing
brew "openjdk@17"                               # Open Java Development Toolkit

## For Reachy Mini
brew "gobject-introspection"                    # GObject introspection tools
brew "gstreamer"                                # GStreamer Multimedia Framework
brew "hf"                                       # Hugging Face CLI
brew "libnice-gstreamer"                        # ICE library for GStreamer
brew "pkg-config"                               # Package management tool for libraries

## DevOps Tools
brew "ansible"                                  # Automation engine
brew "checkov"                                  # Static analysis tool for infrastructure-as-code
brew "dive"                                     # Tool for exploring each layer in a Docker image
brew "hadolint"                                 # Dockerfile linter
brew "hashicorp/tap/packer"                     # Tool for building machine images
brew "helm"                                     # The Kubernetes Package Manager
brew "helmfile"                                 # Declaratively manage Helm charts
brew "infracost"                                # Cloud cost estimation for Terraform
brew "istioctl"                                 # CLI tool for Istio service mesh
brew "jira-cli"                                 # Feature-rich interactive Jira command line client
brew "jsonnet"                                  # Configuration language for app and tool developers
brew "jsonnet-bundler"                          # Package manager for Jsonnet
brew "k9s"                                      # Kubernetes CLI to manage your clusters in style
brew "k9sight"                                  # Fast, keyboard-driven TUI for debugging Kubernetes workloads
brew "kubebuilder"                              # CLI tool for building Kubernetes APIs
brew "kubecolor"                                # Add colors to kubectl output
brew "kubie"                                    # Much more powerful alternative to kubectx and kubens
brew "kubectl"                                  # Kubernetes CLI tool
brew "kustomize"                                # Kubernetes native configuration management
brew "mongodb-atlas"                            # MongoDB Atlas CLI
brew "polaris"                                  # Validation of Kubernetes YAML
brew "pre-commit"                               # Framework for managing and maintaining multi-language pre-commit hooks
brew "redis"                                    # In-memory data structure store, often used for caching/brokerage
brew "robusta-dev/homebrew-krr/krr"             # Kubernetes Resource Recommender
brew "sipcalc"                                  # Simple IP calculator
brew "skaffold"                                 # Easy and repeatable Kubernetes development
brew "terraform-docs"                           # Generate documentation from Terraform modules
brew "terraform-ls"                             # Language Server Protocol for Terraform
brew "terrahelp"                                # Collection of helpful Terraform utilities
brew "tfenv"                                    # Terraform version manager
brew "tfsec"                                    # Security scanner for Terraform code
brew "colima"                                   # Container runtimes with minimal setup
brew "docker"                                   # Docker command-line client
# docker-completion removed — deprecated upstream; completions now bundled with docker formula
brew "docker-compose"                           # Define and run multi-container applications
brew "docker-buildx"                            # Docker CLI plugin for building and pushing container images

## Graphics
brew "asciinema"                                # Record and share terminal sessions
brew "chafa"                                    # Versatile and fast Unicode/ASCII/ANSI graphics renderer
brew "exiftool"                                 # Read and write meta information in various file formats
brew "ffmpeg"                                   # Complete, cross-platform solution to record, convert and stream audio and video
brew "gifsicle"                                 # Tool for creating, manipulating, and optimizing GIF animations
brew "graphviz"                                 # Open-source graph visualization software
brew "imagemagick"                              # Software suite to create, edit, compose, or convert bitmap images
brew "marp-cli"                                 # Markdown presentation ecosystem
brew "mpv"                                      # Media player based on MPlayer and mplayer2
brew "sdl2-compat"                              # Simple DirectMedia Layer
brew "yt-dlp"                                   # Feature-rich command-line audio/video downloader
brew "funstuie-bit/jukeboxcli/jukeboxcli" if OS.mac? # Jukebox CLI

## Security
brew "aquasecurity/trivy/trivy"                 # Simple and comprehensive vulnerability scanner
brew "tailscale"                                # Easiest, most secure way to use WireGuard and 2FA

## AI
brew "llmfit"                                   # Find which LLM models run on your hardware
brew "anomalyco/tap/opencode-v2"                # AI coding agent built for the terminal -- v2
brew "pi-coding-agent"                          # Pi coding agent
brew "omlx" if OS.mac?                          # Run AI models locally and privately using MLX
brew "rtk"                                      # CLI proxy that reduces LLM token consumption by 60-90% on common dev commands

## Astronomy
brew "kosmorro"                                 # A program to calculate your ephemerides
brew "jjmartres/tap/apollosim"                  # Terminal simulator of the Apollo missions

## Cask Applications
cask "cyberduck"                                # FTP, SFTP, WebDAV, S3, Azure, Google Drive and more
cask "gcloud-cli"                               # Command-line tool for Google Cloud Platform
cask "ghostty"                                  # Modern and customizable terminal emulator
cask "gitkraken"                                # Cross-platform Git GUI client
cask "gitkraken-cli"                            # Cross-platform Git CLI
cask "hiddenbar"                                # Utility to hide menu bar icons
cask "keymapp"                                  # ZSA keyboard firmware flasher (Voyager)
cask "maccy"                                    # Clipboard manager
cask "musicbrainz-picard"                       # Music tagger powered by MusicBrainz
cask "psysonic"                                 # Desktop client for Navidrome and Subsonic-compatible servers
#cask "soulseek"                                 # P2P music sharing client
cask "transmission"                             # Open-source BitTorrent client
#cask "steam"                                    # Steam client
#cask "codeisland"                               # Real-time AI coding agent status panel for macOS Dynamic Island (Notch)
cask "terraform-linters/tap/tflint"             # Terraform linter
#cask "mlx-dspark"                               # MLX Spark
cask "safedep/tap/vet"                          # Safely manage your dependencies
cask "pdfcraft"                                 # Reading, organizing and protecting PDFs · you are here
cask "photocraft"                               # Image editing: layers, masks, type and real PSD files
cask "lightcraft"                               # Photo library and raw development
cask "vectorcraft"                              # Vector illustration
cask "android-platform-tools"                   # Android Platform Tools
cask "claude-code@latest"                       # Claude Code
cask "android-commandlinetools"                 # Android emulator
cask "craft-anything"                           # Retro engineering tools
