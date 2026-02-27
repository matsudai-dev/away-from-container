# Away From Docker

## Getting Started

### Prerequisites

[mise](https://mise.jdx.dev/) をインストール

```sh
# Mac
brew install mise

# Windows（PowerShell）
winget install jdx.mise
```

### Setup

Node.js, Bun, pnpm をインストール

```sh
mise install
```

依存関係をインストール

```sh
pnpm install
```

### Development

(初回のみ)マイグレーションを実行

```sh
pnpm --filter server db:migrate
```

client と server を同時に起動

```sh
pnpm dev
```

個別に起動する場合

```sh
pnpm --filter client dev
```

```sh
pnpm --filter server dev
```

### Type Check / Lint

```sh
pnpm typecheck
pnpm lint
```

### Build

client と server を同時にビルド

```sh
pnpm build
```

個別にビルドする場合

```sh
pnpm --filter client build
```

```sh
pnpm --filter server build
```
