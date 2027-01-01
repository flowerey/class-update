# class-update

A fork of class-update that is faster.

## Performance

Benchmark conducted against `Materialistic.css` using the official `Changes.txt` dataset.

| Version | Execution Time |
| :--- | :--- |
| Fork | 183.6 ms |
| Non-forked | 3427.8 ms |

This version processed the theme in **183.6ms** compared to **3427.8ms** for the original, making it approximately **19x faster**.

## Migrating

Change the step to:

```yml
- uses: flowerey/class-update@main
```
