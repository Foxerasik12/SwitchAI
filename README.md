[README.md](https://github.com/user-attachments/files/36279692/README.md)
# ✳ SwitchAI — Universal Desktop LLM Hub

![Python](https://shields.io)
![UI](https://shields.io)
![License](https://shields.io)
![Platform](https://shields.io)

**SwitchAI** — лёгкое и минималистичное десктопное приложение на Python для мгновенного переключения между любыми языковыми моделями (DeepSeek, GigaChat, OpenAI, OpenRouter, Groq, Ollama) в едином окне чата.

> Вдохновлено эстетикой тёплого минимализма Claude Desktop. Никакого Docker, тяжёлого Electron и сложных настроек окружения — просто вставьте свои API-ключи и работайте.

---

## ✨ Возможности

- **Мульти-API роутер:** поддержка любых OpenAI-совместимых провайдеров (`DeepSeek`, `OpenRouter`, `Groq`, локальная `Ollama`) и нативного протокола **Сбер GigaChat**.
- **Переключение на лету:** меняйте нейросеть прямо посреди диалога (например, начните задачу в GigaChat и продолжите в DeepSeek R1).
- **Потоковый вывод (Streaming):** ответы печатаются в реальном времени с поддержкой рассуждающих моделей.
- **Работа с файлами:** прикрепляйте сразу несколько файлов (`.py`, `.txt`, `.md`, `.json`, `.csv`, `.pdf`, `.docx`) в виде компактных плашек.
- **Менеджер профилей и тест API:** встроенная проверка соединения в 1 клик и автосохранение всех ключей.
- **Локальная история чатов:** все диалоги надёжно хранятся в локальной базе SQLite.

---

## 🚀 Быстрый старт из исходного кода

1. **Клонируйте репозиторий:**
   ```bash
   git clone https://github.com
   cd SwitchAI
   ```

2. **Установите зависимости:**
   ```bash
   pip install -r requirements.txt
   ```
   *(Опционально для чтения PDF и Word документов: `pip install pypdf python-docx`)*

3. **Запустите приложение:**
   ```bash
   python main.py
   ```

4. Нажмите **«Настройки API и моделей»** в левом нижнем углу, добавьте свои ключи и нажмите **«Проверить API»**.

---

## 📦 Сборка в самостоятельный `.exe` (Windows)

Вы можете собрать приложение в один исполняемый файл, не требующий установленного Python:

```bash
pip install pyinstaller
pyinstaller --noconfirm --onefile --windowed --name "SwitchAI" --collect-all customtkinter main.py
```
Готовый файл появится в папке `dist/SwitchAI.exe`.

---

## 📁 Структура проекта

```text
SwitchAI/
├── main.py              # Точка входа, High DPI, логирование и проверка среды
├── requirements.txt     # Список зависимостей
├── core/
│   ├── api_router.py    # Маршрутизатор стриминговых запросов к LLM
│   ├── config.py        # Управление профилями и config.json
│   └── database.py      # Работа с локальной БД SQLite
└── ui/
    ├── app.py           # Главное окно чата и управление файлами
    └── settings.py      # Окно управления API-ключами и тестом соединения
```
