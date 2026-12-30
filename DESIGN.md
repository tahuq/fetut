# todoz design notes

These design notes explain why todoz keeps its nearest summary report sorted, small and free of runtime dependencies.

Covers nearest summary for color values. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- SRGB values are gamma-encoded, so averaging them darkens the result, so this case is handled explicitly.
