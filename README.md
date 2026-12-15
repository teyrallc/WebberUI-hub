<p align="center">
  <a href="https://webberui.com">
    <img src="https://webberui.com/og.png" alt="WebberUI: animated React components and Tailwind CSS templates" width="100%">
  </a>
</p>

<h1 align="center">WebberUI</h1>

<p align="center">
  Animated React components and full-page Tailwind CSS templates.<br>
  Pick a component. Add it to your project.
</p>

<p align="center">
  <a href="https://webberui.com"><b>Website</b></a> ·
  <a href="https://webberui.com/components">Components</a> ·
  <a href="https://webberui.com/templates">Templates</a> ·
  <a href="https://webberui.com/docs">Docs</a> ·
  <a href="https://webberui.com/pricing">Pricing</a> ·
  <a href="https://webberui.com/zh-tw">繁體中文</a>
</p>

---

This is the public hub for WebberUI: what it is, how to install components, and where to find everything. Component source is delivered by the WebberUI CLI and is not stored in this repository.

## What you get

| | Count (December 2026) |
|---|---|
| Animated components | 574, of which 431 are free |
| Full-page Tailwind templates | 114 |
| Interactive "Plays" built around real shop scenarios (prize draws, bookings, repair requests) | 100 |
| Industry UI Starter Kits | 11 |

Components are written for **React**, **Tailwind CSS v4** and **Motion**. They are installed into your project as plain source files, so there is no runtime package to depend on and no version lock. Animations respect the user's reduced-motion setting.

## Quick start

You need Node.js, npm and a React project that already uses Tailwind CSS v4. The docs use the Next.js App Router.

```bash
# 1. Set up once, in the folder that holds package.json
npx webberui@latest init

# 2. Add a component
npx webberui@latest add split-text.en
```

The CLI writes the component's `.tsx` file and anything it needs (such as `lib/utils.ts` and `motion`) into your project. By default files go to `components/ui/`, or `src/components/ui/` if you use a `src` folder. See [examples/](examples/) for the shorter `@webberui/...` names.

Full guide: [webberui.com/docs](https://webberui.com/docs)

## Component categories

27 categories, including page sections, cards and grids, backgrounds, text animation, form inputs, overlays, data display and data storytelling, **CJK localisation** (Chinese, Japanese and Korean text that handles IME input correctly), **AI application UI**, e-commerce, app shells, navigation, scroll effects, kinetic typography, carousels and scrollytelling.

Browse them all at [webberui.com/components](https://webberui.com/components).

### A few free components to try

| Component | Docs |
|---|---|
| Split Text | [webberui.com/docs/split-text](https://webberui.com/docs/split-text) |
| Blur-In Headline Hero | [webberui.com/docs/blur-in-headline-hero](https://webberui.com/docs/blur-in-headline-hero) |
| Particle Field Hero | [webberui.com/docs/particle-field-hero](https://webberui.com/docs/particle-field-hero) |
| Count-Up Stats Hero | [webberui.com/docs/count-up-stats-hero](https://webberui.com/docs/count-up-stats-hero) |
| Film Strip Hero | [webberui.com/docs/film-strip-hero](https://webberui.com/docs/film-strip-hero) |
| Magnetic Lattice Hero | [webberui.com/docs/magnetic-lattice-hero](https://webberui.com/docs/magnetic-lattice-hero) |
| Browser Frame Hero | [webberui.com/docs/browser-frame-hero](https://webberui.com/docs/browser-frame-hero) |
| Team Grid Section | [webberui.com/docs/team-grid-section](https://webberui.com/docs/team-grid-section) |
| Newsletter Signup Section | [webberui.com/docs/newsletter-signup-section](https://webberui.com/docs/newsletter-signup-section) |

## Templates

Full pages you can start a site from, for example:

- [Developer Portfolio](https://webberui.com/templates/developer-portfolio)
- [SaaS Landing Page](https://webberui.com/templates/saas-landing)
- [AI Product Landing Page](https://webberui.com/templates/ai-product-landing)
- [Developer Tool Landing Page](https://webberui.com/templates/dev-tool-landing)
- [Startup Landing Page](https://webberui.com/templates/startup-landing)

More at [webberui.com/templates](https://webberui.com/templates). Templates, Pro components and Starter Kits are part of [WebberUI Pro](https://webberui.com/pricing).

## More tools on the site

- [Plays](https://webberui.com/plays): interactive scenarios that show components working together
- [Starter Kits](https://webberui.com/kits): industry UI kits
- [Composer](https://webberui.com/composer) and [Theme](https://webberui.com/theme): put pages together and tune the look
- [Guides](https://webberui.com/guides)

## Feedback and support

- Found a problem or want a component? [Open an issue](../../issues).
- Account, billing or license questions: support@webberui.com

## License

Components are covered by the [WebberUI license](https://webberui.com/license). You may use and change them in your own products and client work. You may not republish component source in public repositories or repackage it as another UI kit.

## About

WebberUI is made by [Teyra, LLC](https://www.teyrallc.com), a Wyoming limited liability company that also makes [GitBuilty](https://gitbuilty.com) and [ShrinkML](https://shrinkml.com).
