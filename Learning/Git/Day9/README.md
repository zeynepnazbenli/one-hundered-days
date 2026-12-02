# Git Day 9 — Pushing Changes

## Uygulama

Yerel main branch'indeki 13 commit'i GitHub
üzerindeki kendi fork repoma gönderdim.

Day 1 ile Day 8 arasındaki eğitim dosyalarının
GitHub'a başarıyla yüklendiğini doğruladım.

Feature/git-day7 branch'ini de uzak repoya
gönderdim ve upstream bağlantısını oluşturdum.

## Kullanılan Komutlar

```bash
git remote -v
git status
git push origin main
git branch -r
git push -u origin feature/git-day7
git branch -a
git branch -vv
```

## Öğrendiklerim

- git push, yerel commitleri uzak repoya gönderir.
- Commit ve push birbirinden farklı işlemlerdir.
- Origin remote ismi, main ise branch ismidir.
- git push -u ile upstream bağlantısı oluşturulur.
- git branch -r ile remote-tracking branchler listelenir.
- git branch -a ile yerel ve uzak takip branchleri listelenir.
- git branch -vv ile upstream bağlantıları kontrol edilir.
- Commit edilmemiş değişiklikler push ile gönderilmez.
- Pull Request kavramının temel amacını öğrendim.

## Status

Day 9 completed. Next: Pulling Changes.
