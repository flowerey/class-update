# class-update

A fork of class-update that is faster.

## Performance

Benchmark conducted against `Materialistic.css` using the official `Changes.txt` dataset.

| Version | Execution Time |
| :--- | :--- |
| Fork | 171.9 ms |
| Non-forked | 2973.5 ms |

This version processed the theme in **171.9ms** compared to **2973.5ms** for the original, making it approximately **17x faster**.

## Migrating

Change the step to:

```yml
- uses: flowerey/class-update@main
```
