# whitenoise-cli

Read `CLAUDE.md` first: it covers the architecture and the real-time audio rules.

## Code Review Rules

### Audio must stay safe to listen to

- Treat anything that could output non-finite or unbounded samples, or start louder than the user asked for, as P1.
- No allocation, blocking, file decoding, printing or blocking mutex in the audio callback.
- Older settings files must stay readable.

### Dependency updates

- For a major update, or a minor one below 1.0, read the release notes of every version in between and check each place `src/` uses the package.
- For an update to a GitHub Action, compare the inputs and outputs the files in `.github/` use with the new version, and check whether it needs another runner, Node version or token permission. Actions stay pinned to a full commit hash with the version in a comment.
- `Cargo.lock` must match `Cargo.toml`, because CI builds with `--locked`.
