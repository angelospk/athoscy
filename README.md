# athoscy

Website for K.E. ATHO Ltd, a Byzantine church embroidery workshop in Nicosia, Cyprus. Live at [athoscy.vercel.app](https://athoscy.vercel.app).

Built with SvelteKit 2, Tailwind CSS, and Skeleton UI, deployed on Vercel.

## Structure

- Multilingual routes in Greek (`/`), English (`/en`), and Russian (`/ru`)
- Sections for company history (`/atho-ke-ltd`), exhibition catalog and item galleries (`/ekthesi`, `/ekthesi/[slug]`), video (`/video`), and contact (`/contact`)
- Product catalog pulled from a published Google Sheets XLSX workbook via `/api/data` using SheetJS (`xlsx`), with in-memory and CDN caching

## Development

Requires Node.js 24 and pnpm.

```bash
pnpm install
pnpm dev
```

Build and preview:

```bash
pnpm build
pnpm preview
```

Type-check and tests:

```bash
pnpm check
pnpm test:unit
pnpm test
```
