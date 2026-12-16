# rag-project-suprun
RAG-based assistant for selecting art materials and techniques using semantic search and local language models.

# RAG-система підтримки вибору художніх матеріалів і технік
Система призначена для допомоги користувачам у виборі
художніх матеріалів, інструментів і технік для реалізації
творчих задумів.

В основі системи лежить підхід Retrieval-Augmented
Generation (RAG), який поєднує семантичний пошук
інформації та генерацію відповідей на основі знайдених
текстових фрагментів.

## Сценарій використання

Користувач описує творчий задум природною мовою через
інтерфейс командного рядка.

Приклад запиту:

> Як перенести чорно-біле зображення на керамічну
> чашку перед нанесенням прозорої глазурі?
> Які матеріали для цього потрібні?

Очікувана відповідь містить назву рекомендованої техніки,
необхідні матеріали, послідовність виконання робіт
та посилання на джерела інформації.

## Архітектура системи

![Архітектура RAG-системи](reports/lab-1/architecture.drawio.svg)

## Структура проєкту

| Каталог | Призначення |
|---|---|
| src/ingestion/ | Отримання та підготовка даних |
| src/embeddings/ | Формування векторних представлень |
| src/retrieval/ | Пошук та генерація відповідей |
| src/evaluation/ | Оцінювання якості системи |
| config/ | Конфігураційні файли |
| reports/ | Звітна документація |

## Встановлення

### 1. Необхідне програмне забезпечення

- [Python 3.11](https://www.python.org/downloads/)
- [Git](https://git-scm.com/downloads)
- [Ollama](https://ollama.com/download)

### 2. Клонування репозиторію

```bash
git clone https://github.com/NureSuprunDaryna/rag-project-suprun.git
cd rag-project-suprun
```

### 3. Створення віртуального середовища Windows

```powershell
py -3.11 -m venv .venv
```

### 4. Встановлення залежностей

```powershell
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

### 5. Завантаження мовної моделі

Після встановлення та запуску Ollama виконати:

```bash
ollama pull qwen2.5:7b
```

Для перевірки роботи моделі:

```bash
ollama run qwen2.5:7b
```

### 6. Завантаження моделі ембедингів

```powershell
.\.venv\Scripts\python.exe -c "from sentence_transformers import SentenceTransformer; model = SentenceTransformer('intfloat/multilingual-e5-small'); print(model.get_sentence_embedding_dimension())"
```

Очікувана розмірність векторного представлення — 384.
