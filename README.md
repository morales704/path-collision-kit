# path-collision-kit

Generates non-clobbering filenames by appending numeric or timestamp suffixes when target paths already exist.

## Usage

```js
import { PathCollisionResolver } from "path-collision-kit";

// For production use, pass a thin adapter over fs.existsSync:
import { existsSync } from "node:fs";

const resolver = new PathCollisionResolver(
  { existsSync },
  { strategy: "numeric" } // default; also "timestamp"
);

resolver.resolve("report.pdf"); // "report.pdf" if free, else "report (1).pdf", "report (2).pdf", ...

// Timestamp strategy (requires a clock function so tests stay deterministic):
const tsResolver = new PathCollisionResolver(
  { existsSync },
  { strategy: "timestamp", now: () => Date.now() }
);
// => "report-1700000000123.pdf", falling back to "report-1700000000123 (2).pdf" on same-ms collisions.
```

## Why this exists

Writing a file to a path that already exists usually means either silently overwriting something the user wanted to keep, or failing the operation and pushing the decision back onto them. This library finds the next free variant of the requested name so the write succeeds without clobbering. It is deliberately small: no file writing, no promise of cross-filesystem atomicity, no symlink chasing. The caller decides when and whether to call `resolve`, then does the write.

## Exports

- `resolveUniquePath(originalPath, fsAdapter, options)` — functional entry point.
- `PathCollisionResolver` — class that binds `fsAdapter` and `options` for reuse.
- `generateNumericSuffix(path, counter)` — pure helper, returns `"file (n).ext"`.
- `generateTimestampSuffix(path, timestamp, fallback?)` — pure helper, returns `"file-<ts>.ext"` (or `… (n).ext` when `fallback > 1`).

`fsAdapter` is any object with `existsSync(path) -> boolean`. Tests typically pass a fake backed by a `Set`.

## Interpreting the brief

One ambiguity worth naming: "path" could mean a full filesystem path or a bare filename. This library treats the input as an opaque string and only splits on the last `/` and the last `.` so directory components and multi-dot extensions behave sensibly. It does not normalise separators, resolve symlinks, or canonicalise `..` — the caller is expected to hand it an already-normalised path.

## Awkward edges

- **Case-insensitive filesystems** (macOS APFS default, Windows NTFS default). "Report.pdf" and "report.pdf" collide on disk but not in a plain `Set`. Pass a `transform` (typically `p => p.toLowerCase()`) so the existence check uses the same view the filesystem does. The returned path keeps the original case.
- **Dotfiles.** `.bashrc` has no extension by this library's convention; the suffix goes at the end: `.bashrc (1)`.
- **Timestamp collisions.** Two calls within the same millisecond produce the same suffix. The timestamp strategy detects this and appends a numeric fallback (`(2)`, `(3)`, …) so the result is still unique.

## Performance

The window keeps a bounded buffer, so `push` is constant time and memory does not
grow with the length of the stream. `peak` and `trough` are linear in the window
size, which is the trade that keeps `push` cheap.

## Limitations

Values are coerced to floats, so very large integers lose precision. If you need
exact integer aggregates over a window, this is the wrong tool.

## Design notes

The window stores values eagerly rather than keeping running aggregates. Running
sums drift with floating point over long streams, and recomputing from a small
buffer is cheap enough that the drift is not worth the speed.

## Contributing

Issues and pull requests are welcome. Please keep the dependency list empty —
that constraint is the point of the project, not an oversight.

