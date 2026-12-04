---
layout: post
title: Component-Specific CSS in Blazor Themes | Syncfusion®
description: Learn how to reference component-specific theme CSS files directly from Syncfusion Blazor NuGet packages.
platform: Blazor
component: Appearance
documentation: ug
---

# Component-Specific CSS in Blazor Themes

Syncfusion&reg; Blazor components ship their theme CSS files directly inside their respective NuGet packages. Instead of loading a centralized theme bundle, you reference only the component-specific CSS files required by your application from the corresponding NuGet package.

## Reference format

Each component stylesheet is served as a static web asset from its NuGet package using the following path format:

```html
<link rel="stylesheet" href="_content/Syncfusion.Blazor.PackageName/theme/component/component.css" />
```

## Supported themes

The following themes and dark variants are supported:

| Theme | Light variant | Dark / High Contrast variant |
| --- | --- | --- |
| Bootstrap 5.3 | `bootstrap5.3` | `bootstrap5.3-dark` |
| Tailwind 3 | `tailwind3` | `tailwind3-dark` |
| Fluent 2 | `fluent2` | `fluent2-dark` |
| Fluent 2 High Contrast | — | `fluent2-highcontrast` |
| Material 3 | `material3` | `material3-dark` |

## Component-specific CSS references

Add a `<link>` tag for each Syncfusion&reg; Blazor component used in your application.

### Button and Grid components

The following example references the **Button** and **Grid** component stylesheets from `Syncfusion.Blazor.Buttons` and `Syncfusion.Blazor.Grids` using the `fluent2` theme:

```html
<link rel="stylesheet" href="_content/Syncfusion.Blazor.Buttons/fluent2/button/button.css" />
<link rel="stylesheet" href="_content/Syncfusion.Blazor.Grids/fluent2/grid/grid.css" />
```

## Where to reference the styles

Add the component-specific `<link>` tags to the `<head>` section of your application's host file:

* **Blazor Web App** (Server, WebAssembly, or Auto render modes): **`~/Components/App.razor`**
* **Blazor WebAssembly standalone app**: **`~/wwwroot/index.html`**

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <base href="/" />

    <link rel="stylesheet" href="_content/Syncfusion.Blazor.Buttons/fluent2/button/button.css" />
    <link rel="stylesheet" href="_content/Syncfusion.Blazor.Grids/fluent2/grid/grid.css" />
</head>
<body>
    ...
</body>
</html>
```

Ensure that `UseStaticFiles()` is called in `~/Program.cs` for a **Blazor Web App** server project so static web assets from NuGet packages are served. A standalone **Blazor WebAssembly** app does not require server-side middleware configuration.
