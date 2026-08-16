# Troubleshooting — <short title>

## Symptom

What the user sees. The exact error string is gold.

## Diagnosis ladder

```mermaid
flowchart TD
    A[Symptom] --> B{First check}
    B -- yes --> C[Path]
    B -- no --> D{Next check}
    D -- yes --> E[Path]
    D -- no --> F[... keep going ...]
```

## Most likely causes

In priority order:

1. **<most likely cause>** — `<how to confirm>` and `<how to fix>`.
2. **<second cause>** — ...
3. ...

## Useful one-liners

```bash
# ...
```

## Pitfalls to avoid

- <thing that looks like the cause but isn't>
- <thing you'll be tempted to try that does more harm than good>

## See also

- Links to the related incident, guide, or decision.
