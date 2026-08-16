# `try_files` fallbacks

Symptom: hitting `https://<your-domain>/about` returns 404 even
though Hugo emits `/about/index.html`.

## Cause

`try_files $uri $uri/ =404` only looks for the **literal** path on
disk. `/about` on disk is `/about/index.html`, not `/about`. Without
an explicit `location = /about`, a bare-URI request falls through.

## Fix

The Hugo routes snippet has the fallbacks already:

```nginx
location = /about { try_files /about.html /about/index.html =404; }
location /about/ { try_files $uri $uri/index.html /about.html =404; }
```

Same pattern for `/blog` and `/projects`. If a new section
(`/projects/lunch-tracker/`, say) is added, no extra rule is needed —
the prefix `location /projects/` covers it.

## When a new section DOES need a rule

If you add a **directory section** that lives outside the existing
prefix list, add it explicitly:

```nginx
location = /notes { try_files /notes.html /notes/index.html =404; }
location /notes/ { try_files $uri $uri/index.html /notes.html =404; }
```

## See also

- [Hugo routes snippet](../../infrastructure/nginx/snippets/hugo_routes.conf.md)
- [Server block routing](server-block-routing.md)