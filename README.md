# Maerlyn's Rainbow (`wizmann.top`)

[![Deploy static content to Pages](https://github.com/Wizmann/wizmann.github.com/actions/workflows/static.yml/badge.svg)](https://github.com/Wizmann/wizmann.github.com/actions/workflows/static.yml)

Built with [Hugo](https://gohugo.io/) and [Anubis2](https://github.com/hugo-theme-anubis2/hugo-theme-anubis2).

## Local Development

```bash
git submodule update --init --recursive
hugo server -D
```

## Production Build

```bash
hugo --gc --minify
```
