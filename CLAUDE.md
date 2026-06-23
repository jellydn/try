# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

### Development & Testing
- `./try.rb --help` - Show all available commands and options
- `./try.rb cd [query]` - Launch interactive selector with optional search query
- `./try.rb init ~/src/tries` - Generate shell function for integration
- `rake -f tests/Rakefile` - Run the Ruby test suite
- `rake -f tests/Rakefile test` - Same as above (explicit test task)

### Nix Package Management
- `nix run . -- --help` - Run packaged CLI with help
- `nix build` - Build binary derivation (output at `./result/bin/try`)
- `nix run . -- cd` - Run interactive selector via Nix

### Manual Testing Workflows
- `TRY_PATH=$(mktemp -d) ./try.rb cd` - Test with temporary directory
- `./try.rb clone https://github.com/user/repo.git` - Test clone functionality
- Change file `mtime`/`ctime` to validate scoring and directory ordering

## Architecture

### Single-File Ruby CLI Structure
This is a self-contained Ruby CLI with no external gem dependencies. The main components:

- **`UI` module** - Token-based UI system with double buffering for TTY/non-TTY output
- **`TrySelector` class** - Core interactive directory selector and TUI
- **Shell Integration** - Emits shell-neutral scripts for `cd` operations across bash/zsh/fish

### Key Design Patterns

**Token-Based UI System**: All UI output uses tokens like `{highlight}`, `{reset}`, `{bold}` that expand to ANSI codes in TTY mode and strip to plain text in non-TTY contexts. Add new tokens to `UI::TOKEN_MAP`.

**Shell Output Separation**: UI goes to STDERR (stays connected to TTY), shell commands go to STDOUT (capturable by shell functions). Use `UI.emit_tasks_script` for shell emission rather than handcrafted scripts.

**Fuzzy Search Algorithm**: Directory scoring combines:
- Date prefix bonus (`YYYY-MM-DD-` format gets +2.0)
- Fuzzy matching with word-boundary and proximity bonuses
- Time-based scoring using creation/modification timestamps
- Length penalty favoring shorter names

**Git Integration**: Supports cloning with auto-generated directory names (`YYYY-MM-DD-user-repo`) and worktree creation for local repos via `try .` command.

### Configuration
- `TRY_PATH` environment variable controls workspace root (default: `~/src/tries`)
- `--path PATH` flag overrides root for individual commands
- Home Manager module available via `flake.nix` for Nix users

### Testing Strategy
Tests are located in `tests/` directory with manual flow validation:
- Test UI tokens and non-TTY output behavior
- Validate directory creation, deletion (with `YES` confirmation), and scoring
- Test clone workflows with various Git URI formats
- Use `TRY_PATH=$(mktemp -d)` for isolated testing

### Safety & Destructive Operations
- Directory deletion requires typing `YES` exactly
- All operations confined to `TRY_PATH` workspace
- Git clone operations shell out safely to system `git`