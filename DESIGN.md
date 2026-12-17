# kikaw-cdata-count design notes

These design notes explain why kikaw-cdata-count keeps its cdata count report sorted, small and free of runtime dependencies.

Goal: cdata count for XML documents. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Attribute order is not significant, so canonical form needs sorting, so this case is handled explicitly.
