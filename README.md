# Hockey Edition Moscow Landing

Это полностью статический лендинг. Никакого npm, Vite, package.json и сборки не требуется.

## Как запустить локально
Просто откройте `index.html` в браузере.

## Как загрузить на GitHub + Vercel
1. Создайте новый репозиторий на GitHub.
2. Загрузите в него файлы из этой папки: `index.html` и `README.md`.
3. В Vercel импортируйте репозиторий.
4. Framework Preset: Other / Static, если Vercel спросит.
5. Build Command: оставить пустым.
6. Output Directory: оставить пустым или `.`.
7. Deploy.

Важно: не добавляйте package.json и package-lock.json. Тогда Vercel не будет запускать npm install.
