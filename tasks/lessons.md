# Lessons

## Staff copy is not visitor copy (2026-10-30)

EDB recipe text was shown verbatim on the public brew guides ("Servér i stor
kop med hank", "justeres dagligt efter shot-tid").

- Data sourced from an internal system (EDB, POS) gives you the facts, not the
  words. Before rendering any string from it on the public site, ask who it was
  written for.
- Product names and descriptions are an explicit exception (CLAUDE.md); do not
  generalise that rule to other EDB endpoints.
- When the site writes its own copy over internal data, fail closed: leave the
  item out if copy is missing, never fall back to the internal text.
