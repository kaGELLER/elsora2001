---
{"dg-publish":true,"permalink":"/archivo-general-de-la-comision-de-seguridad-pan-ciudadana/","tags":["gardenEntry"],"noteIcon":"2","ctime":"2026-12-24T12:18:56.158+01:00","mtime":"2026-12-24T17:26:54.232+01:00","dg-note-properties":{}}
---

Acceso libre y público no restringido a la base de datos de la Comisión de Seguridad Pan-Ciudadana.

#### **Últimas incorporaciones a la base de datos:**

```base
views:
  - type: list
    name: View
    filters:
      and:
        - note["dg-publish"] == true
    order:
      - file.name
    sort:
      - property: file.mtime
        direction: DESC
    limit: 15
    indentProperties: false
    markers: bullet

```

