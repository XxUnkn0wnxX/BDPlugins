# Experiments.plugin.js

[`Experiments.plugin.js`](../Experiments.plugin.js) enables Discord experiment access and developer experiment UI in BetterDiscord.

It is a BetterDiscord-native runtime port modeled after [Equicord's Experiments plugin](https://github.com/Equicord/Equicord/blob/main/src/plugins/experiments/index.tsx).

## What It Does

- forces local developer access where Discord checks user flags
- refreshes experiment stores after patches are applied
- exposes Discord's experiment UI
- supports experiment and playground dev-link embeds
- adds a warning card to the experiments page
- hides or blocks the staff bug-report/help popout path when the toolbar developer menu is enabled
- restores local user flags when the plugin stops

## Settings

`Toolbar developer menu`

- shows Discord's developer toolbar/menu controls near the Help button
- may require reloading Discord if the toolbar does not update immediately

`DevTools shortcut`

- read-only display of Discord's built-in shortcut
- macOS: `cmd + opt + O`
- Windows/Linux: `ctrl + alt + O`

## Limitations

- Server-side experiment behavior cannot be enabled locally.
- Discord runtime changes can break experiment store patches, dev links, or toolbar behavior.
- Disable the plugin to remove injected UI and restore patched local state.

<details>
<summary>Development note</summary>

Adapted through Equicord Experiments commit [`f36f74612`](https://github.com/Equicord/Equicord/commit/f36f74612550a77703cc3986b0e0fe1b3df412df).

Reviewed through Equicord Experiments commit [`2fbecccfe`](https://github.com/Equicord/Equicord/commit/2fbecccfe286f82e6ef115989027c10b57493cfa) on 2026-09-23. No additional adaptation was needed: the later changes remove Equicord's managed stylesheet and unused imports. Our conditional Bug Report hiding is intentionally retained.

Reviewed through Equicord Experiments commit [`44484b725`](https://github.com/Equicord/Equicord/commit/44484b725ca219c393a6127457c9eeb793ab73c5) on 2026-11-02, with `main` at [`00abcbeea`](https://github.com/Equicord/Equicord/commit/00abcbeea2ddf4317e02843418f267db62bcb913). Since the previous review, the changes only migrate Equicord's heading components, adjust heading spacing, and add a README. No adaptation is needed for our BetterDiscord-native settings and DOM warning card. This was a source comparison; live validation against the ongoing BetterDiscord update is pending.

Reviewed through Equicord Experiments commit [`8e2b03020`](https://github.com/Equicord/Equicord/commit/8e2b030202b59dcfd72120cc075b4c7320f4077f) on 2026-11-09, with `main` at [`0d4da19fa`](https://github.com/Equicord/Equicord/commit/0d4da19faff378b7f62fd7fd31e78499a5e03e5b). Since the previous review, the only change replaces `BaseText` with `Text` in Equicord's settings information. No adaptation is needed for our BetterDiscord-native settings. This was a source comparison; live Discord validation remains pending.

Reviewed through Equicord Experiments commit [6d71af655](https://github.com/Equicord/Equicord/commit/6d71af65563427257b1856b8845f8890118f5d6b) on 2026-12-06, with `main` at [d4c6a3be8](https://github.com/Equicord/Equicord/commit/d4c6a3be8a2b40db5ff4342148aaa5912efce903). Since the previous review, Equicord has relocated the `Margins` import ([c0d125e75](https://github.com/Equicord/Equicord/commit/c0d125e75fc2356b42a2613d203a494fafdcf0f4)) and removed `persistKey` from the ExperimentStore type declaration ([c96c1b4fb](https://github.com/Equicord/Equicord/commit/c96c1b4fb891826c9f40b62eadddf2f7593f666f)). Neither change affects our BetterDiscord-native implementation. No adaptation is needed. This was a source comparison; live Discord validation remains pending.

Reviewed Equicord `main` through [7b12be620](https://github.com/Equicord/Equicord/commit/7b12be6202736ac74409e108c7073fb642f818d3) on 2026-12-16. None of the 70 commits since the previous review changed Experiments, which remains at [6d71af655](https://github.com/Equicord/Equicord/commit/6d71af65563427257b1856b8845f8890118f5d6b). Equicord’s Webpack and settings loader changes require no adaptation in our BetterDiscord plugin. This review covered source only. Live Discord validation remains pending.

</details>
