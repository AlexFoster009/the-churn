# Development guidelines

- Preserve the dependency-free browser runtime unless a dependency is explicitly justified and approved.
- Keep simulation state, rendering and input behavior clearly separated when modifying code.
- Prefer readable, maintainable JavaScript and CSS; avoid unnecessary abstraction.
- Preserve mouse, keyboard and touch controls and responsive layouts.
- Verify the entire batch workflow, reset behavior, both session modes, audio controls and mobile layout after relevant changes.
- Check the browser console for errors and document test evidence and untested scenarios honestly.
- Keep secrets, local configuration and generated test artifacts out of Git.
- Do not deploy publicly or change repository settings without owner authorization.
- Document meaningful gameplay, simulation and UI changes.
