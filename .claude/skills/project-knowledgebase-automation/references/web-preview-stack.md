# Web Preview Stack Reference

Use this reference only when the user asks for a documentation preview/editor experience.

## Recommended layout

```text
docs/
  .vitepress/
    config.ts
    theme/
      index.ts
      Layout.vue
      components/
        DocsWorkbench.vue
        MermaidBlock.vue
  index.md
  knowledgebase/
    *.md
  guide/
    *.md
tools/
  editor-api.js
  docs-workbench.js
package.json
```

## Minimum requirements

- Use VitePress for static rendering.
- Support preview mode for normal navigation.
- Support edit mode for inline or side-panel editing.
- Persist edits through a local Node.js API that writes files back to disk.
- Check the local Node.js version before promising that `vitepress dev` is runnable.
- Document the required Node / npm commands and any unverified runtime assumptions.

## Suggested API contract

- `GET /api/file?path=...` -> return file content
- `PUT /api/file` -> save `{ path, content }`
- `GET /api/tree?root=...` -> return Markdown file tree
- `GET /health` -> return API status and docs root

## Implementation guidance

- Keep the editor API local-only by default.
- Restrict writable paths to the docs root.
- Normalize paths before reading or writing.
- Return clear error messages for missing files or unsafe paths.
- Generate `editor-api.js` with Express unless the repository already uses another local server stack.
- Prefer a dedicated editable workspace under `docs/` rather than mutating ad-hoc Markdown trees in place when the repository already contains legacy docs.
- Add `node_modules/`, `docs/.vitepress/cache/`, and `docs/.vitepress/dist/` to `.gitignore` when you create the site in-repo.
- If you add Mermaid rendering via custom components, keep it in Markdown and render client-side rather than replacing diagrams with screenshots.

## VitePress theme compatibility notes

- Avoid depending on named exports that may not exist across VitePress client bundles when a simpler component-level `window` guard is enough.
- If a generated theme fails in the browser but the dev server starts, inspect:
  - custom `Layout.vue` imports
  - `enhanceApp` registrations
  - browser console module export errors

## Mermaid rendering notes

- When passing Mermaid source through base64, decode it with UTF-8-safe logic such as `TextDecoder`; plain `atob()` can corrupt Chinese text.
- Set an explicit Mermaid font family that includes Chinese-capable fonts when the docs are in Chinese.
- Large diagrams need deliberate affordances:
  - scrollable container at minimum
  - zoom/fullscreen viewer preferred
- If node labels are clipped, check for CSS collisions from global typography styles such as `.vp-doc p`.
- Reset margins / padding / line-height on Mermaid label elements when necessary, and allow SVG / `foreignObject` overflow to remain visible.

## Runtime mismatch notes

- Your tool environment may not match the user's interactive shell.
- If the user reports a different Node version or different runtime behavior, trust the shell they actually use to launch the preview and adapt from there.

## Output expectations

- Include runnable setup commands.
- Include port and environment variable notes.
- Explain where preview mode lives and how edit mode is enabled.
- Note whether the generated docs are the canonical source or a copied working tree.
- Mention any version gate, such as Node being too old for the chosen VitePress version.
