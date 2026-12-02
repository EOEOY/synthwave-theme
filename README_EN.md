# Synthwave Drive Theme

[中文](README.md) | English

A synthwave/retrowave sample built on DiceFrame's v3 full theme contract: sunset gradient, perspective neon grid, chrome headings and magenta-cyan glow, with night-run copy overrides and whitelisted region reordering. Pure CSS, no external assets.

> Requires DiceFrame **4.0.0** or newer (v3 full theme contract).

## Capabilities

- `theme.tokens`: synthwave palette and a wide display face.
- `theme.style`: a full stylesheet covering panels, buttons, inputs, scrollbars and the overview surface.
- `copy`: zh/en overrides for the overview title, subtitle and night-run archive label.
- `layout`: hides the getting-started card and orders stats above the featured adventure.

The theme ships no script: copy can only override existing i18n keys, and layout can only touch host-whitelisted regions.

## Package and install

```powershell
git clone https://github.com/EOEOY/synthwave-theme.git
python scripts\package_plugin.py path	o\synthwave-theme --overwrite
```

After installation and enablement, select `Synthwave Drive` under **Management → Plugins → Themes**.

## Security model

A full stylesheet shares the main app origin, so it is trusted code: it can restyle every surface and make outbound requests. Verify the author before installing a theme from an untrusted source; marketplace distribution still goes through artifact-hash review. The theme capability never includes JavaScript.