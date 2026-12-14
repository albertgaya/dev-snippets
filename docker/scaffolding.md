# Docker Project Scaffolding

Create new projects from throwaway containers, with no Node, PHP, or Composer
on the host. Each command creates the project in the current directory.

## Next.js

TypeScript, Tailwind, ESLint, and App Router.

```bash
docker run --rm -it \
  -u "$(id -u):$(id -g)" \
  -e HOME=/tmp \
  -v "$PWD":/work -w /work \
  node:26-bookworm-slim \
  npx create-next-app@latest my-next-app \
    --ts --tailwind --eslint --app --src-dir --use-npm --skip-install
```

## Vite (React or Vue)

TypeScript. For Vue, use `--template vue-ts`.

```bash
docker run --rm -it \
  -u "$(id -u):$(id -g)" \
  -e HOME=/tmp \
  -v "$PWD":/work -w /work \
  node:26-bookworm-slim \
  npm create vite@latest my-vite-app -- --template react-ts
```

## Laravel

```bash
docker run --rm -it \
  -u "$(id -u):$(id -g)" \
  -v "$PWD":/work -w /work \
  composer:latest \
  create-project laravel/laravel my-laravel-app --no-install --no-scripts
```

After running `composer install` in the project, finish the setup:

```bash
cp .env.example .env
php artisan key:generate
```

## Flags

| Flag                             | Why                                                     |
| -------------------------------- | ------------------------------------------------------- |
| `--rm`                           | Delete the container when it exits                      |
| `-it`                            | Allow interactive prompts (drop `-t` in scripts and CI) |
| `-u "$(id -u):$(id -g)"`         | Make you the owner of the generated files, not `root`   |
| `-e HOME=/tmp`                   | Give npm a writable cache; avoids permission errors     |
| `-v "$PWD":/work -w /work`       | Write the project to the current directory              |
| `--skip-install`, `--no-install` | Skip dependencies so you can install them later         |
| `--no-scripts`                   | Skip Laravel setup scripts that need those dependencies |
