
# Git Day 2 — Staging & Committing

## Uygulama

Day 1 README.md dosyasını staging area'ya ekledim,
değişiklikleri kontrol ettim ve ilk commit'imi oluşturdum.

```bash
git add README.md
git diff --cached
git commit -m "docs(git): complete day 1 exercises"
git status
```

Commit ID: `03f4146`

## Öğrendiklerim

- git add, değişiklikleri staging area'ya ekler.
- git commit, hazırlanan değişiklikleri Git geçmişine kaydeder.
- git diff --cached, commit edilecek değişiklikleri gösterir.
- git status, deponun mevcut durumunu gösterir.
- Staging sonrasında yapılan değişiklikler tekrar eklenmelidir.
- Conventional Commits, anlaşılır commit mesajları yazmayı sağlar.
- Commit yerel kayıt oluşturur, push uzak depoya gönderir.

## Status

Day 2 completed. Next: Checking Status & History.

