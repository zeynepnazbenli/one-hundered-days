# Git Day 6 — Merging

## Uygulama

Main branch'ine geri döndüm ve feature/git-day5
branch'indeki çalışmaları main ile birleştirdim.

```bash
git checkout main
git merge feature/git-day5
git log --oneline --graph --all -8
git status
```

Fast-forward merge gerçekleşti. Main ve feature
branch'lerinin fa2dbcd commit'ini gösterdiğini doğruladım.
Day 5 dosyalarının main üzerinde bulunduğunu kontrol ettim.

## Öğrendiklerim

- `git merge`, farklı geliştirme geçmişlerini birleştirir.
- Merge öncesinde hedef branch'e geçmek gerekir.
- Fast-forward merge, branch işaretçisini ileri taşır.
- Fast-forward işleminde yeni bir merge commit oluşmaz.
- Three-way merge, ayrışan geliştirme geçmişlerini birleştirir.
- Merge işlemi kaynak branch'i otomatik olarak silmez.
- `git log` ve `git status` ile merge sonucu doğrulanabilir.

## Status

Day 6 completed. Next: Resolving Merge Conflicts.
