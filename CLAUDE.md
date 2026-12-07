# Project Instructions

## Stack and structure
- Python CLI downloader; `setup.py` declares Python >= 3.8 and the `anikoto` console entry point.
- `anikoto/anikoto.py` handles CLI arguments, episode discovery, provider extraction, subtitles, and downloader selection.
- `anikoto/reliable_download.py` handles integrity-first yt-dlp HLS downloads.
- `tests/` contains offline unittest fixtures, a benchmark, and a baseline comparison; `docs/download-integrity.md` explains their scope.
- `.github/workflows/main.yml` builds platform binaries and publishes a release after all builds succeed.

## Run and test
- Install locally: `python3 -m pip install -e .`
- CLI help: `anikoto --help`
- Regression suite: `python3 -m unittest discover -s tests -v`
- HLS benchmark: `python3 tests/benchmark_hls.py`
- Tests and MP4 validation require `ffmpeg` and `ffprobe` on PATH; tests use synthetic local HLS rather than a live provider.
- No configured linter or coverage command was found.

## Working conventions
- Follow existing Python snake_case naming and `unittest` test patterns. The CLI primarily uses synchronous requests and logging.
- Preserve strict fragment failure, isolated retry directories, full media validation, and no-overwrite publication in the yt-dlp path. Other download paths do not share all these guarantees.
- Avoid logging signed media URLs or credentials when adding error reporting.
- The full decode validation adds time; benchmark performance changes and verify completeness, not just transfer speed.
- Git history uses short, informal commit messages; no consistent commit or PR convention was established.
