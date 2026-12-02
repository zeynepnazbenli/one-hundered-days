# Git Day 8 — Connecting to a Remote

## Uygulama

Mevcut origin bağlantısını kontrol ettim.
GitHub üzerinde git-day8-practice isimli boş bir
private repository oluşturdum.

Git remote add komutuyla practice isimli yeni
bir uzak depo bağlantısı ekledim.

## Kullanılan Komutlar

```bash
git remote
git remote -v
git remote add practice https://github.com/zeynepnazbenli/git-day8-practice.git
gh auth login
gh auth setup-git
gh auth status
git ls-remote practice
echo $?
```

GitHub kimlik doğrulama hatasını GitHub CLI
kullanarak çözdüm.

Bağlantı testinin çıkış kodu 0 olarak doğrulandı.
Origin bağlantısı değiştirilmedi.

## Öğrendiklerim

- Local ve remote repository arasındaki fark.
- Origin, varsayılan remote bağlantı ismidir.
- Main bir branch, origin ise bir remote ismidir.
- git remote add ile yeni bağlantı eklenebilir.
- git remote -v ile bağlantılar kontrol edilebilir.
- Bir Git reposunun birden fazla remote bağlantısı olabilir.
- Remote eklemek commitleri otomatik olarak göndermez.
- GitHub CLI ile kimlik doğrulaması yapılabilir.
- Fetch ve push işlemlerinin temel farkları.

## Status

Day 8 completed. Next: Pushing Changes.
