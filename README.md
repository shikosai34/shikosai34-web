# 第34回 茨香祭 Webサイト 🏮

茨城高専の学園祭「第34回 茨香祭」(2026年10月24日・25日開催) の公式 Web サイトです。Astro と React で構築し、Cloudflare Workers で配信しています。

## Site 🌐

サイトは以下の URL で公開しています。

- <https://34.shikosai.net>

## Setup locally 🖥️

開発環境をローカルで立ち上げる場合は以下の手順に従ってください。

### Attention

- 事前に [Node.js](https://nodejs.org) (v22.12.0 以上) と [Bun](https://bun.sh) をインストールしておく必要があります。

### 1. clone git repository

```bash
git clone "https://github.com/shikosai34/shikosai34-web" && cd "./shikosai34-web"
```

### 2. install dependencies

```bash
bun install
```

### 3. start development server

```bash
bun run dev
```

ブラウザで <http://localhost:4321> を開くとトップページが表示されます。

### 4. edit contents with CMS

お知らせやサークル、ステージ企画などのコンテンツは `./content/` の Markdown で管理しています。ローカルの CMS から編集する場合は、開発サーバーとは別のターミナルで以下を実行してください。

```bash
bunx decap-server
```

ブラウザで <http://localhost:4321/admin/index.html> を開くと編集画面が表示されます。

## Build 📦

```bash
bun run build
```

`./dist/` に静的サイトと OGP 画像が出力されます。ビルド結果は以下で確認できます。

```bash
bun run preview
```

型チェックは以下で実行できます。

```bash
bun run check
```

## Tech Stack 🛠️

- フレームワーク: [Astro](https://astro.build) / [React](https://react.dev)
- 言語: [TypeScript](https://www.typescriptlang.org)
- スタイリング: [Tailwind CSS](https://tailwindcss.com)
- アニメーション: [Framer Motion](https://motion.dev)
- 3D 表示: [Three.js](https://threejs.org) / [React Three Fiber](https://r3f.docs.pmnd.rs)
- OGP 画像生成: [Satori](https://github.com/vercel/satori) / [resvg-js](https://github.com/thx/resvg-js) / [sharp](https://sharp.pixelplumbing.com)
- CMS: [Decap CMS](https://decapcms.org)
- ホスティング: [Cloudflare Workers](https://workers.cloudflare.com) / [Cloudflare R2](https://www.cloudflare.com/developer-platform/products/r2/) (画像配信)
- パッケージマネージャー: [Bun](https://bun.sh)
