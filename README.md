# MendayUI

A UI extension built on [stilo](https://github.com/neilmenday/stilo)
using [SystemSync](https://github.com/neilmenday/stilo/packages/systemsync).

## Getting started

```bash
npm install
npm run storybook
```

## Figma sync

Add your Figma token to `.env` (see `.env.example`), then:

```bash
npx @neilmenday/systemsync generate   # create Figma file from components
npx @neilmenday/systemsync compose    # read Figma compositions into code
npx @neilmenday/systemsync sync       # pull visual values from Figma
```

## Chromatic (optional)

Connect this repo at chromatic.com for hosted visual review and regression testing.