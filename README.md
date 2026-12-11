# MarcusMedinaPro.github.io

Landing page for the [MarcusMedinaPro](https://github.com/MarcusMedinaPro) NuGet packages.

Plain static HTML and CSS. The only script is the "Copy install" button. There is no build step and no external requests: fonts are self-hosted in `fonts/`.

## Editing

- `index.html` holds everything. Each package is one `<li class="pkg">` row inside its group.
- To add a package, copy an existing row and change the package name, the description and the `data-cmd` command.
- Preview locally with `uv run python -m http.server` and open <http://localhost:8000>.

## Fonts

Familjen Grotesk and JetBrains Mono, both under the SIL Open Font Licence. See `fonts/LICENSE-*.txt`.
