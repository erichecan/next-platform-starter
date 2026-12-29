# Next.js on Netlify Platform Starter

![A Next.js application connected to Netlify platform primitives](assets/readme/netlify-starter-hero.svg)

> A Next.js 14 App Router starter that demonstrates Netlify’s platform features.

This starter combines Next.js, Tailwind CSS, and Netlify Core Primitives such as Edge Functions, the Image CDN, and Blob Store. A [live demo](https://nextjs-platform-starter.netlify.app/) is available.

## Develop locally

Requires Node.js and the Netlify CLI.

```bash
npm install
npm install netlify-cli@latest -g
netlify link
netlify dev
```

Open [http://localhost:8888](http://localhost:8888). Netlify’s Next Runtime v5 is required for the full platform feature set; check the site overview after deployment.

## 工程方法

我做复杂系统坚持架构先行：先定边界与契约，再用类型检查、单元测试和 CI 持续验证规则；每一步都可检查，最后由人审阅实际结果。
