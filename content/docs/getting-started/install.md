---
isIndex: false
title: Install
description: Easy to install
weight: 2
icon: settings
---
## Quick start

1. Install the [prerequisites](/docs/getting-started/prerequisites/): Git, Go, Hugo 0.158.0 or later, and Node.js 24.5 or later (22.20 on Node 22).
2. Create your repository from the {{< blank_link link="https://github.com/Hugolify/hugolify-template" text="hugolify-template" >}}, then clone it: see [below](#use-github-template).
3. Download the modules and merge their npm dependencies:

```bash
yarn install:hugolify && yarn install
```

4. Launch the site with livereload, on `http://localhost:1313/`:

```bash
yarn watch
```

5. Add the sections your site needs in `/config/_default/module.yaml`: see [Setup](/docs/getting-started/setup/) and the list of [modules](/docs/getting-started/modules/).
6. Pick your CMS, served at `/admin/`: see [CMS](/docs/admin/cms/).
7. Build for production with `yarn build`, and deploy: see [Hosting](/docs/getting-started/hosting/).

{{< alert text="Run `yarn install:hugolify` again whenever you add, remove or update a module." state="info" >}}

## Architecture

{{< mermaid >}}
flowchart TD
    A[hugolify-template] -->|HTML + Core| B(hugolify-theme)
    A[hugolify-template] -->|Headless CMS| C(hugolify-admin )
    A[hugolify-template] -->|Specific modules| X(hugolify-theme-*)
    B --> |CSS + JS| B1[hugolify-theme-design-system]
    B --> |Icons| B2[hugolify-theme-icons]
    style A fill:#A90940,color:#fff,stroke:none
{{< /mermaid >}}

| Layer | Module | Role |
| --- | --- | --- |
| Project | hugolify-template | Your content, your config, your token overrides |
| Core | hugolify-theme | Templates, functions, layouts and vendors JS |
| Styling | hugolify-theme-design-system | CSS and JS, with tokens |
| Icons | hugolify-theme-icons | Lucide and Simple Icons |
| CMS | hugolify-admin | The CMS configuration, generated on each build |
| Sections | hugolify-theme-* | One module per type of content |

## Use Github template

This is the recommended way to install Hugolify. 

Go to our {{< blank_link link="https://github.com/Hugolify/hugolify-template" text="Github template repository" >}} and click to *use this template* button then *create a new repository*.

{{< figure src="https://res.cloudinary.com/uncinq/image/upload/v1758200696/screenshot-use-template_ppvywy.png" alt="screenshot of hugolify-template repository" legend="Hugolify template on Github" screenshot=true >}}

{{< button text="Use Github template" url="https://github.com/hugolify/hugolify-template/generate" blank="true" >}}

## Create a new repository

{{< figure src="https://res.cloudinary.com/uncinq/image/upload/v1758200666/screenshot-create-a-new-repository-blog_gvl2z7.png" alt="screenshot of Github" legend="Create a new repository on Github" screenshot=true >}}

## Clone repository localy

In your repository, click on *code* button and copy SSH git url.

{{< figure src="https://res.cloudinary.com/uncinq/image/upload/v1758200666/screenshot-clone-repository-blog_ye7kiz.png" alt="screenshot of Github" legend="Clone repository" screenshot=true >}}

### Command

In your terminal and where you want to install the repository.

```bash
git clone git@github.com:hugolify/hugolify-template.git
```

## Rename to your informations

### Module

{{< alert text="`/go.mod`" state="light" >}}

This part needs modify (use your repository name):

```yaml
module github.com/hugolify/hugolify-template
```

### Package

{{< alert text="`/package.json`" state="light" >}}

This part needs modify with your informations:

```json
{
  "name": "hugolify-www",
  "version": "1.2.3",
  "homepage": "https://www.hugolify.io",
  "repository": "https://github.com/sebousan/hugolify-www",
  "author": {
    "name": "Sébastien Moulène",
    "url": "https://www.sebastienmoulene.com/"
  }
}
```

## Install packages

With yarn

```bash
yarn
```

With npm

```bash
npm install
```
