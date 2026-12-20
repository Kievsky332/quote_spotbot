# quote_spotbot

<p align="right">
  <b>🇷🇺 RU</b> | <a href="README_en.md">🇺🇸 EN</a>
</p>

Сервис импортирует ваш плейлист из Spotify, находит тексты песен и позволяет экспортировать их в структурированный JSON-файл или продолжить общение с ИИ. Нейросеть проанализирует скрытый смысл, определит общий вайб треков , используя вашу музыку как контекст.

![Static Badge](https://img.shields.io/badge/Kievsky332-quote_spotbot-blue)
![GitHub top language](https://img.shields.io/github/languages/top/Kievsky332/quote_spotbot)
![GitHub](https://img.shields.io/github/license/Kievsky332/quote_spotbot)
![GitHub Repo stars](https://img.shields.io/github/stars/Kievsky332/quote_spotbot)

>[!TIP]
> Рекомендую использовать z-ai/glm-5.2:free вместро openrouter/free




# Запуск локально

 В файле index.py замените ключ openrouter на настоящий<br>
 https://openrouter.ai/ -- Создать можно тут

1. Склонируйте репозиторий:
```bash
git clone https://github.com/Kievsky332/quote_spotbot.git
```
2. Перейдите в папку проекта:
```bash
cd quote_spotbot
```

3. Установите зависимости
```bash
pip install -r requirements.txt
```

4. Запустите.
```bash
  python3 menu.py
```
> [!WARNING]
> Возможно не работает т.к OpenRouter заблокировал пользователей из России. Используйте ВПН

# Какие зависимости

| Библиотека | Назначение |
| :--- | :--- |
| **`spotifyscraper`** | **Получение данных из Spotify** (парсинг треков, плейлистов или профилей). |
| **`openai`** | **Общение с искусственным интеллектом** (отправка запросов к моделям вроде ChatGPT). |

# В данной программе можно :
- Экспортировать всю лирику в json формате
- Функция, где ии общается цитатами из ваших песен.

## Поддержка и обратная связь

Если у вас есть идеи, или вы нашли баг, создайте [Issue](https://github.com/Kievsky332/quote_spotbot/issues/new) в этом репозитории или свяжитесь со мной:
- **Telegram:** [@imyrj](https://t.me/imyrj)
- **Email:** admin@sorav.ru

---

<p align="center">
  <sub>© 2026 kievsky332.<br> Сделано с любовью</sub>
</p>

