# ReadBabel Web

Frontend for ReadBabel: library, reader and (from Phase 2) proofreading editor.

- **Framework:** Next.js 15, TypeScript (strict)
- **UI:** shadcn/ui with preset `b1FSjVzf6` + Tailwind CSS
- **EPUB reader:** foliate-js or epub.js
- **API client:** generated from the API's OpenAPI spec with `openapi-typescript` — do not hand-write fetch calls to the API

See [ADR 0002](../docs/adr/0002-rust-api-and-nextjs-frontend.md).

> The Next.js app has not been initialised yet. Next step: `npx create-next-app@15 . --ts --tailwind --app` in this folder.
