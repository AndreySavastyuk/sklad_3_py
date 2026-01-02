# Инвентаризация склада (Python, Windows)

## Запуск в разработке

```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

## Сборка офлайн (PyInstaller)

1) На компьютере с интернетом скачайте колеса:

```powershell
pip download -r requirements.txt -d wheels
pip download pyinstaller -d wheels
```

2) Перенесите папку `wheels/` на офлайн ПК и установите:

```powershell
python -m venv .venv
.venv\Scripts\activate
pip install --no-index --find-links wheels -r requirements.txt
pip install --no-index --find-links wheels pyinstaller
```

3) Соберите приложение:

```powershell
pyinstaller --noconfirm --name InventoryApp --onefolder --windowed main.py
```

Готовая папка будет в `dist/InventoryApp/`. База и настройки сохраняются в `data/`.

## Важно

- Бэкап SQLite делается каждый час (настройка в приложении).
- Принтер должен поддерживать TSPL и работать в RAW-режиме через Windows драйвер.
- Формат бирки 57x40 и QR-строка соответствуют `QR_LABEL_EXPORT`.
# sklad_3_py
