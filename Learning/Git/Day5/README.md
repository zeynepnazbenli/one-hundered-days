# Git Day 5 — Branching

## Uygulama

feature/git-day5 adında yeni bir branch oluşturdum.
Bu branch'e geçerek branch-practice.txt dosyasını
oluşturdum ve commit ettim.

```bash
git branch feature/git-day5
git switch feature/git-day5
git add branch-practice.txt
git commit -m "docs(git): add day 5 branch exercise"
git log --oneline --graph --all -6
```

Commit ID: `22d9bfb`

Main branch'ine geçerek yeni dosyanın orada
bulunmadığını, feature branch'ine döndüğümde
ise tekrar erişilebilir olduğunu kontrol ettim.

## Öğrendiklerim

- Branch, bağımsız bir geliştirme koludur.
- `git branch`, branch oluşturur veya listeler.
- `git switch`, branch değiştirmeyi sağlar.
- `git checkout`, branch değiştirmek için de kullanılabilir.
- `git switch -c`, branch oluşturur ve ona geçer.
- HEAD, mevcut çalışma konumunu gösterir.
- Bir branch üzerindeki commit diğer branch'e otomatik aktarılmaz.
- `git log --graph`, commit bağlantılarını gösterir.

## Status

Day 5 completed. Next: Merging.
