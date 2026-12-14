<h1>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/okaapi-ui/okaapi/main/apps/docs/public/banner-dark.svg">
  <img src="https://raw.githubusercontent.com/okaapi-ui/okaapi/main/apps/docs/public/banner-light.svg" alt="Okaapi" width="380">
</picture>
</h1>

**One look. Every frontend.** Okaapi (أوكابي, "okapi") is an open-source, accessibility-first design system, in Arabic and English from the start, for Angular, React, Vue and plain HTML.

[![CI](https://img.shields.io/github/actions/workflow/status/okaapi-ui/okaapi/ci.yml?branch=main&label=CI)](https://github.com/okaapi-ui/okaapi/actions/workflows/ci.yml)
[![WCAG 2.2 A and AA: 38 of 55 supported](https://img.shields.io/badge/WCAG_2.2_A%2FAA-38_of_55_supported-0047cc)](https://okaapi.dev/accessibility/conformance/?utm_source=github&utm_medium=referral)
[![MIT licence](https://img.shields.io/badge/licence-MIT-0047cc)](https://github.com/okaapi-ui/okaapi/blob/main/LICENSE)

**[Read the docs](https://okaapi.dev/?utm_source=github&utm_medium=referral)** · [Get started](https://okaapi.dev/getting-started/?utm_source=github&utm_medium=referral) · [Theme builder](https://okaapi.dev/foundations/theme/?utm_source=github&utm_medium=referral) · [Source](https://github.com/okaapi-ui/okaapi)

- **76 components, 15 of them charts.** Same name and same options in Angular, React and Vue.
- **One stylesheet.** Every visual decision lives in one CSS file, so a fix there reaches every framework.
- **Tailwind optional.** `@import '@okaapi-ui/css/ui.css';` works on its own. With Tailwind CSS 4, the kit's tokens become the Tailwind theme.
- **Accessibility tested on every push.** axe on every docs page in light and dark, keyboard tests in Chromium, Firefox and WebKit, and text contrast measured to 7:1. The [conformance report](https://okaapi.dev/accessibility/conformance/?utm_source=github&utm_medium=referral) goes through WCAG 2.2 criterion by criterion.
- **Right to left without a second stylesheet.** `dir="rtl"` is enough.

## Packages

| Package | What it is |
| --- | --- |
| [`@okaapi-ui/angular`](https://www.npmjs.com/package/@okaapi-ui/angular)<br>[![@okaapi-ui/angular version](https://img.shields.io/npm/v/@okaapi-ui/angular?label=npm)](https://www.npmjs.com/package/@okaapi-ui/angular) ![@okaapi-ui/angular weekly downloads](https://img.shields.io/npm/dw/@okaapi-ui/angular?label=downloads) | Angular 22, on the Angular CDK |
| [`@okaapi-ui/react`](https://www.npmjs.com/package/@okaapi-ui/react)<br>[![@okaapi-ui/react version](https://img.shields.io/npm/v/@okaapi-ui/react?label=npm)](https://www.npmjs.com/package/@okaapi-ui/react) ![@okaapi-ui/react weekly downloads](https://img.shields.io/npm/dw/@okaapi-ui/react?label=downloads) | React 19, on React Aria |
| [`@okaapi-ui/vue`](https://www.npmjs.com/package/@okaapi-ui/vue)<br>[![@okaapi-ui/vue version](https://img.shields.io/npm/v/@okaapi-ui/vue?label=npm)](https://www.npmjs.com/package/@okaapi-ui/vue) ![@okaapi-ui/vue weekly downloads](https://img.shields.io/npm/dw/@okaapi-ui/vue?label=downloads) | Vue 3, on Reka UI |
| [`@okaapi-ui/css`](https://www.npmjs.com/package/@okaapi-ui/css)<br>[![@okaapi-ui/css version](https://img.shields.io/npm/v/@okaapi-ui/css?label=npm)](https://www.npmjs.com/package/@okaapi-ui/css) ![@okaapi-ui/css weekly downloads](https://img.shields.io/npm/dw/@okaapi-ui/css?label=downloads) | Plain HTML or any stack: fonts, tokens, styles |
| [`@okaapi-ui/icons`](https://www.npmjs.com/package/@okaapi-ui/icons)<br>[![@okaapi-ui/icons version](https://img.shields.io/npm/v/@okaapi-ui/icons?label=npm)](https://www.npmjs.com/package/@okaapi-ui/icons) ![@okaapi-ui/icons weekly downloads](https://img.shields.io/npm/dw/@okaapi-ui/icons?label=downloads) | Icons; arrows flip in right-to-left text |

Something broken? [Open an issue](https://github.com/okaapi-ui/okaapi/issues). Questions or ideas? [Discussions](https://github.com/orgs/okaapi-ui/discussions). Built by [Hatem Ahmad](https://github.com/tomavic). MIT licence.
