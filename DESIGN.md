# befig design notes

These design notes explain why befig keeps its dim fix report sorted, small and free of runtime dependencies.

Covers dim fix for measured quantities. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Floating-point rounding makes repeated unit conversion drift, so this case is handled explicitly.
