# Git Day 1 — Initializing a Repository

## Uygulama

Yeni bir proje klasörü oluşturdum ve Git deposunu başlattım.

```bash
mkdir -p Learning/Git/Day1
cd Learning/Git/Day1
git init
ls -a
```

Gizli `.git` klasörünün oluştuğunu doğruladım.

Ana proje zaten bir Git repository olduğu için oluşan nested repository'yi kaldırdım. `git rev-parse --show-toplevel` komutuyla ana deponun aktif olduğunu kontrol ettim.

## Öğrendiklerim

- Git, proje değişikliklerini takip eden bir version control system'dir.
- `git init`, yeni bir local repository oluşturur.
- `.git`, Git geçmişini ve metadata bilgilerini saklar.
- `ls -a`, gizli dosya ve klasörleri gösterir.
- `pwd`, bulunduğum dizini gösterir.
- Nested repository, bir Git deposunun içerisinde başka bir Git deposu oluşturulmasıdır.

## Status

Day 1 completed. Next: Staging & Committing.
