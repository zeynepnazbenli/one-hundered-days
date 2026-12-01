# Git Day 4 — Ignoring Files

## Uygulama

Ana repository dizininde .gitignore dosyası oluşturdum.
Gereksiz sistem, bağımlılık ve geçici dosyalar için
ignore kuralları ekledim.

```bash
touch .gitignore
cat .gitignore
git status
git check-ignore -v Learning/.DS_Store
```

.DS_Store dosyalarının artık git status çıktısında
görünmediğini doğruladım.

## Öğrendiklerim

- `.gitignore`, Git'in yok sayacağı dosyaları belirler.
- `.DS_Store`, macOS sistem dosyasıdır.
- `node_modules/`, bağımlılık klasörlerini yok sayar.
- `.env`, hassas bilgiler içerebilir.
- `*.log`, log uzantılı dosyaları yok sayar.
- `.gitignore`, takip edilen dosyaları etkilemez.
- Ignore edilen dosyalar bilgisayardan silinmez.
- `git check-ignore -v`, uygulanan ignore kuralını gösterir.

## Status

Day 4 completed. Next: Branching.
