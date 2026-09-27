# VoiceBerry legal pages (GitHub Pages)

Публикуй как репозиторий **`legal`** у аккаунта / организации **`pelilka-apps`**.

Итоговые URL:

- https://pelilka-apps.github.io/legal/privacy-policy.html
- https://pelilka-apps.github.io/legal/terms-of-use.html
- https://pelilka-apps.github.io/legal/support.html

## Что куда класть

В корне репозитория `legal` должны лежать ровно эти файлы (уже есть в этой папке):

```
legal/
  privacy-policy.html
  terms-of-use.html
  support.html
  README.md   (можно не публиковать, не мешает)
```

## Как выложить

```bash
cd /Users/evgeniiripachev/myprojects/Production/voiceberry-legal
git init   # если ещё не init
git add privacy-policy.html terms-of-use.html support.html README.md
git commit -m "Add VoiceBerry privacy and terms"
git branch -M main
git remote add origin git@github.com:pelilka-apps/legal.git
git push -u origin main
```

Потом на GitHub: **Settings → Pages → Source: Deploy from a branch → `main` / root (/**) → Save**.

Через 1–2 минуты открой `https://pelilka-apps.github.io/legal/privacy-policy.html`.

Support email в HTML: `pelilka.apps@gmail.com` (тот же, что в приложении).
