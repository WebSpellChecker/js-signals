# WebSpellChecker changes for JS-Signals

## 2026-12-21

### Build

- **Node.js support:** set `maxBuffer` for the `closure-compiler` Grunt task. Newer Node.js versions reject the previous undefined value with the "options.maxBuffer is out of range" error, which broke the minified build. Older Node.js versions are not affected.