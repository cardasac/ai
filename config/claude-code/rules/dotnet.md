# .NET

- Prefer LINQ `Where` over a `foreach` that filters with an `if` (CodeQL `cs/linq/missed-where`). When the filter is a null or type check on a projected value, use `Select(...).OfType<T>()`.
- Never write loops that trigger this finding, and always try to fix them when you see them.
