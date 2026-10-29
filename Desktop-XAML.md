# Desktop XAML

A desktop UI built on **Avalonia**, sharing its design language with [[Web UI]] — the same tokens
generate both, so a desktop app and a web app look like the same product.

> ### 🖥 [**Download the gallery app →**](https://github.com/Birko-Framework/Birko.Xaml.Gallery/releases/latest)
>
> Every Birko.Xaml control, live, in all four themes — built on every change for **Windows, Linux and macOS**, no .NET
> install needed. The desktop twin of the web [component gallery](https://birko-framework.github.io/Birko.Web.Playground/).

![The Birko.Xaml gallery — Controls, light theme](https://github.com/Birko-Framework/Birko.Xaml.Gallery/releases/latest/download/gallery-light-controls.png)

Three projects:

| Project | What it is |
|---|---|
| `Birko.Xaml.Core` | platform-neutral base view models and theming. **No Avalonia dependency** |
| `Birko.Xaml.Avalonia` | the Avalonia skin — token dictionaries and runtime theme switching |
| `Birko.Xaml.Shell` | the app shell: sidebar chrome, navigation, list/detail/split pages |

**Why `Core` is Avalonia-free:** so a future WPF skin can reference the same core rather than
duplicating it. If you write shared view-model logic, put it there.

## Referenced differently from the rest of Birko

⚠️ The Xaml projects are **real assemblies (`.csproj`)**, not shared projects (`.projitems`). You
reference them normally:

```xml
<ItemGroup>
  <ProjectReference Include="$(BirkoSrc)\Birko.Xaml.Core\Birko.Xaml.Core.csproj" />
  <ProjectReference Include="$(BirkoSrc)\Birko.Xaml.Avalonia\Birko.Xaml.Avalonia.csproj" />
</ItemGroup>
```

`$(BirkoSrc)` is the same property as everywhere else — see [[Getting Started]] step 2.

## What the shell gives you

`Birko.Xaml.Shell` mirrors the web shell's shape: sidebar chrome, navigation, and generic
**list / detail / split** page views bound to the `Birko.Xaml.Core` base view models. If you have
built a CRUD screen in Birko.Web, the desktop equivalent has the same structure.

## Theming

Themes come from `Birko.DesignTokens` — the same `tokens.json` that generates the web CSS also
generates the AXAML resource dictionaries, with runtime switching (light/dark and variants).

⚠️ **Do not hand-edit the files under `Themes/`.** They are generated, and a CI gate compares them
against a fresh generation from `tokens.json`. Edit the tokens and regenerate.

## Seeing it work

[Birko.Xaml.Gallery](https://github.com/Birko-Framework/Birko.Xaml.Gallery) shows every control in a card that says what
it is, which Birko.Web component it matches, and how it is written in AXAML. Its header is Birko's own ribbon: pick a
section, switch the theme, open the links.

| System | Download (latest build) |
|---|---|
| Windows x64 | [Birko.Xaml.Gallery-win-x64.zip](https://github.com/Birko-Framework/Birko.Xaml.Gallery/releases/latest/download/Birko.Xaml.Gallery-win-x64.zip) — unzip, run `Birko.Xaml.Gallery.exe` |
| Linux x64 | [Birko.Xaml.Gallery-linux-x64.tar.gz](https://github.com/Birko-Framework/Birko.Xaml.Gallery/releases/latest/download/Birko.Xaml.Gallery-linux-x64.tar.gz) — `tar -xzf`, run `./Birko.Xaml.Gallery/Birko.Xaml.Gallery` |
| macOS (Apple Silicon) | [Birko.Xaml.Gallery-osx-arm64.zip](https://github.com/Birko-Framework/Birko.Xaml.Gallery/releases/latest/download/Birko.Xaml.Gallery-osx-arm64.zip) — unzip, then `xattr -dr com.apple.quarantine Birko.Xaml.Gallery && ./Birko.Xaml.Gallery/Birko.Xaml.Gallery` |

⚠️ **The builds are not code-signed.** Windows SmartScreen asks once ("More info → Run anyway"); macOS refuses the file
until the quarantine flag is cleared as shown.

The same build in other themes and sections — CI renders them headlessly on every push, so these are always current:

| Dark | Neon | Finstat |
|---|---|---|
| ![Dark](https://github.com/Birko-Framework/Birko.Xaml.Gallery/releases/latest/download/gallery-dark-controls.png) | ![Neon](https://github.com/Birko-Framework/Birko.Xaml.Gallery/releases/latest/download/gallery-neon-controls.png) | ![Finstat](https://github.com/Birko-Framework/Birko.Xaml.Gallery/releases/latest/download/gallery-finstat-controls.png) |

| Viewers — object tree, XML, JSON diff | Composites — expander, kanban, chart |
|---|---|
| ![Viewers](https://github.com/Birko-Framework/Birko.Xaml.Gallery/releases/latest/download/gallery-light-viewers.png) | ![Composites](https://github.com/Birko-Framework/Birko.Xaml.Gallery/releases/latest/download/gallery-light-composites.png) |

From source: `dotnet run --project Birko.Xaml.Gallery`, in the `Birko/Consumers` + `Birko/Framework` layout.

## Next

- [[Web UI]] — the same design system on the web
- [[Core Concepts]] — the data layer a desktop app binds to
