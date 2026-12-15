# Install examples

## Add one component

```bash
npx webberui@latest add split-text.en
```

## Use the shorter `@webberui` names

Merge this into your `components.json`:

```json
{
  "registries": {
    "@webberui": "https://webberui.com/r/{name}.json"
  }
}
```

Then:

```bash
npx webberui@latest add @webberui/split-text
```

## If the text does not animate

If reduced motion is turned on in your system settings, components show static text instead of animating. That is expected and does not mean the install failed.

Each component's page on [webberui.com/components](https://webberui.com/components) has a live preview and the exact install command.
