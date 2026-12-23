# AWS SAA study workspace

Write for an experienced developer new to AWS certification. Target SAA-C03. Check aws.amazon.com/certification/coming-soon before switching exams. Skip obsolete rules such as S3 eventual consistency. Verify limits, prices and figures or flag uncertainty.

Use second person. Lead with the exam distinction, bold the deciding word and compare in tables.

## Editing and checks

- The app reads `content/*.json`. Run `npm run check` after any content change.
- Edit lecture body fragments in `lectures/_src/*.html` with `write-lecture`. Never edit generated `lectures/*.html`. Run `npm run lectures` after fragment or `content/curriculum.json` changes.
- App changes require `npm run test:ui` and `npm run build && npm run preview`. Check the rendered result. mise mirrors npm scripts (`mise run dev`, `mise run check`).
- Write to Mihai's `notes/` only as directed by study skills. The dev server mirrors local storage to `notes/progress.json`.

## Design

Use Linear polish, basement.studio editorial layout and coss.com UI. Inset the hairline-bordered `--background` panel over `--canvas` with its sidebar. Reserve colour for `--domain-*`, `--good` and `--bad`. Use `border` / `border-strong` and `foreground` / `muted-foreground` / `faint-foreground`.

- Use Inter for prose and UI, Geist Mono for labels, numbers and keys. Keep `app/src/index.css` and `lectures/_assets/lecture.css` tokens in sync. Use `eyebrow`, `mono`, `display`, `display-lg` and `pressable`.
- Open with `PageHeader`, group stats in one `StatRow`, use hairline `Rows` and group content in `Panel` from `app/src/components/parts.tsx`. Add primitives to `app/src/components/ui/` with `npx shadcn@latest add @coss/<name>` from `app/`.
- Follow `emil-design-eng` and `apple-design`. Animate only transform and opacity under 300 ms. Enter with `--ease-out`. Reserve `stagger` for one-time lists. Skip keyboard motion. Reduced motion keeps fades only.
- Base UI uses `render={<Comp />}` instead of `asChild`. `ToggleGroup` takes an array. Use `Choice` for single select, `*Popup` for Dialog/AlertDialog and `onClick` for Autocomplete-based Command items.
- Default to light. Map `localStorage["saa.theme"]` to app `.dark` and lecture `data-theme="dark"`. Register shortcuts through `useHotkeys` and list them in the `Shell.tsx` help dialog (`?`).
