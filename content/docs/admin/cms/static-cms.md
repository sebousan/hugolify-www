---
isIndex: false
title: Static CMS
description: Open-source content management Git-based.
image:
  src: https://res.cloudinary.com/uncinq/image/upload/v1758126045/logo-static-cms_us9twk.svg
status:
  text: Archived
  state: light
---
{{< badge text="Version 4" state="dark" >}}
{{< badge text="Available in production" state="success" >}}
{{< badge text="Archived CMS" state="light" >}}

{{< alert-block title="Warning: Not supported features" state="warning" >}}
- Cloud assets
- Nested pages
{{< /alert-block >}}

## Enable Static CMS

{{< alert text="`/config/_default/params.yaml`" state="light" >}}

```yaml
admin:
  cms: staticcms
```

## Entry list

The table view shows the columns of [`summary_fields`](/docs/admin/collections/#add-summary-fields). The list opens sorted by the field carrying `default_sort` in [`sortable_fields`](/docs/admin/collections/#add-sortable-fields): v1 sorted every list by commit date.

```yaml
admin:
  collections:
    posts:
      summary_fields: [summary, date, draft]
      sortable_fields:
        - field: date
          default_sort: desc
        - title
```

## Documentation

- [Hugolify Admin setup](/docs/admin/setup/)
- {{< blank_link link="https://staticjscms.netlify.app/" text="https://staticjscms.netlify.app/" >}}
