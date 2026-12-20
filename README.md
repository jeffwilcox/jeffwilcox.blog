# Source of jeffwilcox.[com|dev|blog]

Next.js static site. Previously Jekyll. And WordPress. Inspired by [pilcrow](https://pilcrowonpaper.com/) and [vercel portfolio](https://vercel.com/templates/next.js/portfolio-starter-kit).

# Development

Use Node.js 24 (`nvm use` reads [.nvmrc](./.nvmrc)), matching CI.

```sh
npm ci
npm run dev
```

Run `npm run lint` and `npm run build` before submitting changes. The build
exports the static site to `out/`, which the nginx container serves.

Keep `next` and `eslint-config-next` on matching versions. ESLint remains on
9 because the React, import, and accessibility plugins used by Next.js do not
yet support ESLint 10. `npx tsc --noEmit` uses TypeScript 7; Next.js and
`typescript-eslint` still load the TypeScript 6 API through the `typescript`
compatibility alias. Node.js types track the Node.js 24 runtime.

For dependency updates, start from the committed `package-lock.json` and use
`--registry=https://registry.npmjs.org` on npm commands; do not change global npm
configuration or commit lockfiles rewritten by a corporate proxy. After updating
the versions in `package.json`, refresh compatible transitive dependencies with
`npm update --package-lock-only --registry=https://registry.npmjs.org`, then verify
with `npm ci --registry=https://registry.npmjs.org`, lint, and build. Run both
`npm audit --registry=https://registry.npmjs.org` and
`npm audit --omit=dev --registry=https://registry.npmjs.org`; report unresolved
development-only findings separately rather than forcing incompatible upgrades
or downgrading the toolchain.

# Identity

In 2018 the primary hostname changed from `jeff.wilcox.name` to `jeffwilcox.blog` and `jeffwilcox.com`. I guess `jeffwilcox.dev` at some point, too.

# License

MIT for the code, CC BY for content.
