# Git Day 7 — Resolving Merge Conflicts

## Uygulama

Main ve feature/git-day7 branch'lerinde aynı dosyayı
farklı şekilde değiştirerek merge conflict oluşturdum.

- Ortak başlangıç sürümü: 1.0
- Main branch sürümü: 2.0
- Feature branch sürümü: 3.0
- Çakışma çözümünde seçilen sürüm: 3.0

## Kullanılan Komutlar

```bash
git branch feature/git-day7
git switch feature/git-day7
git switch main
git merge feature/git-day7
git status
git add conflict-practice.txt
git commit -m "fix(git): resolve day 7 merge conflict"
git log --oneline --graph --all -8
```

Merge conflict çözüldü ve 49824c5 ID'li merge commit
oluşturuldu.

## Öğrendiklerim

- Merge conflict, uyumsuz değişiklikler nedeniyle oluşur.
- git status ile çakışan dosyalar tespit edilir.
- HEAD mevcut branch'in değişikliklerini gösterir.
- Conflict işaretleri manuel olarak kaldırılmalıdır.
- git add ile çakışma çözüldü olarak işaretlenir.
- git commit ile merge işlemi tamamlanır.
- git merge --abort ile devam eden merge iptal edilebilir.
- Three-way merge ve fast-forward merge arasındaki farkı öğrendim.
- git mv ile takip edilen dosyalar taşınabilir.

## Status

Day 7 completed. Next: Connecting to a Remote.
