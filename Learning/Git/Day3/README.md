# Git Day 3 — Checking Status & History

## Uygulama

Git deposunun mevcut durumunu ve commit geçmişini inceledim.

```bash
git status
git log
git log --oneline -5
git log --graph -5
git log --oneline --graph --all -10
```

Yerel main dalının origin/main dalından iki commit ileride olduğunu gördüm. Modified ve untracked dosyaları inceledim.

## Öğrendiklerim

- `git status`: Deponun mevcut durumunu gösterir.
- `git log`: Commit geçmişini gösterir.
- `--oneline`: Commit'leri tek satırda özetler.
- `--graph`: Commit geçmişindeki bağlantıları gösterir.
- `--all`: Tüm referanslardan erişilebilen commit'leri gösterir.
- `-5`: Çıktıyı en fazla beş commit ile sınırlar.
- HEAD, mevcut çalışma konumunu gösterir.
- Commit hash, commit'in benzersiz kimliğidir.
- origin/main, uzak dalın bilinen son durumunu gösterir.

## Status

Day 3 completed. Next: Ignoring Files.
