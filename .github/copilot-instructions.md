# GitHub Copilot instructions

## Repository overview

This is `sermonaudio.py`, a Python package that provides the `sapy` library and command-line tool.
It searches SermonAudio, resolves sermon/speaker/series/broadcaster targets, and downloads or lists audio and video.

- `sapy/` contains the package implementation.
- `sapy/api.py` contains HTTP/API access and API-key handling.
- `sapy/resolve.py` resolves URLs and user input into targets.
- `sapy/download.py` contains sermon models, format selection, file layout, metadata, and download logic.
- `sapy/cli.py` contains argparse, interactive menus, and command dispatch.
- `sapy/config.py` contains user configuration and platform-specific config paths.
- `tests/test_core.py` contains the main unit tests.
- `pyproject.toml` defines packaging, dependencies, and the `sapy` entry point.

## Development workflow

- Use Python 3.9 or newer.
- Keep changes small and focused.
- Preserve the library and CLI behavior unless the request explicitly changes it.
- The package and entry point are named `sapy`.
- Install a development checkout with `pip install -e .`.
- Run tests with `python -m unittest discover -s tests`.
- GitHub Actions also supports the suite through `python -m pytest -q tests`, although pytest is not a runtime dependency.
- Do not add or remove dependencies unless required; update `pyproject.toml` and verify the package still installs.

## Code conventions

- Follow the existing Python style and use standard-library `unittest` patterns.
- Keep public API behavior straightforward and preserve existing function and class signatures unless intentionally changing them.
- Prefer the existing `Sermon` model and target/download helpers instead of introducing parallel abstractions.
- Reuse `api`, `resolve`, `download`, `cli`, and `config` responsibilities:
  - API and network access in `sapy/api.py`
  - URL/name/ID resolution in `sapy/resolve.py`
  - Download and file operations in `sapy/download.py`
  - Terminal interaction and argument parsing in `sapy/cli.py`
  - Configuration in `sapy/config.py`
- Use `Path` for local filesystem paths.
- Clean filenames and directories with the existing `clean()` and `target_path()` helpers when relevant.
- Avoid Unicode characters in source code unless they are already used for user-facing output or are necessary for a test.

## CLI and download behavior

- Audio defaults to high quality; `low` is the small/muffled option.
- Video defaults to 720p and falls back to an available lower/other quality.
- Preserve `-n`, `-l`, `-y`, `-j`, `-F`, `-s`, `--small`, `--video`, and `-q` semantics.
- Existing files should be skipped.
- Partial downloads should remain resumable.
- Ctrl+C and interrupted downloads should not delete partial files.
- Bulk operations should preserve parallelism and report failures clearly.
- Add or update MP3/MP4 tags through the existing download code rather than separate tagging logic.

## API and security

- Never attach the SermonAudio API key to a shared `requests.Session` header.
- The API key may only be sent to the `api.sermonaudio.com/v2/node` host.
- Preserve environment/config precedence: `SAPY_API_KEY`, then `api_key` in config, then the cached public site key.
- Do not log, print, or include API keys in tests or fixtures.
- Preserve retry behavior for rate limits and transient HTTP failures.
- Refresh public site keys after a 401; reject user-provided or environment-provided keys without replacing them.

## Configuration

- Supported settings are `download_dir`, `api_key`, `quality`, `video_quality`, and `workers`.
- Respect `XDG_CONFIG_HOME` before platform defaults.
- On Windows, fall back to `%APPDATA%` only when `XDG_CONFIG_HOME` is unset.
- Redirected/piped output can have limited encodings; avoid making CLI operations crash when Unicode output cannot be encoded.

## Testing

- Add focused `unittest` cases for behavior changes, especially URL resolution, quality fallback, API key handling, config paths, file layout, and series numbering.
- Mock HTTP responses and filesystem locations rather than making live SermonAudio requests in tests.
- Use `tempfile.TemporaryDirectory()` or pytest/tmp-style isolation instead of writing into real user config or download directories.
- Run the full unit suite after code changes.
