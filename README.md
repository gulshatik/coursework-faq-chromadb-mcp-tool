>>>FILE: README.md
# Повторный экзамен: FAQ‑бот — ChromaDB + один MCP‑tool

## Описание проекта

В этом репозитории реализован **FAQ‑бот**, который отвечает на вопросы по локальным конспектам курса (хранящимся в Markdown) и при необходимости обращается к внешнему *MCP‑подобному* сервису, выдающему метаданные о курсе.  
Бот построен с использованием:

- **ChromaDB** – хранение эмбеддингов локальных документов.
- **LangChain / LangGraph** – создание агента и маршрутизация запросов.
- **Ollama** (`nomic‑embed-text`) – генерация эмбеддингов.
- **httpx** – вызовы внешнего MCP‑сервиса (или статического JSON).

> ⚠️ В отличие от задания «Chroma + Tavily web search» здесь используется только один внешний инструмент.

## Структура репозитория

```
├── data/                     # Markdown‑файлы с FAQ курса
│   ├── lecture1.md
│   ├── lecture2.md
│   └── glossary.md
├── chroma_faq/               # Папка, куда сохраняется ChromaDB (создаётся автоматически)
├── main.py                   # Точка входа: CLI и агент
├── data_loader.py            # Загрузка данных в Chroma + поиск
├── mcp_tool.py               # Обёртка над HTTP‑запросом к MCP‑сервису
├── .env                     # Переменные окружения (необязательно)
└── README.md                 # Это файл
```

## Быстрый старт

1. **Клонируйте репозиторий**  
   ```bash
   git clone https://github.com/your-username/faq-bot.git
   cd faq-bot
   ```

2. **Создайте виртуальное окружение и установите зависимости**  
   ```bash
   python -m venv .venv
   source .venv/bin/activate      # Windows: .venv\Scripts\activate
   pip install --upgrade pip
   pip install langchain langchain-chroma langchain-ollama chromadb httpx python-dotenv
   ```

3. **Загрузите модель Ollama**  
   ```bash
   ollama pull nomic-embed-text
   ```

4. **Запустите локальный MCP‑сервер (или используйте статический JSON)**  
   - *Опция 1 – HTTP‑mock*  
     ```bash
     python -m http.server 8000 --directory mock_server
     ```
     В каталоге `mock_server` разместите файл `meta.json`. Пример:
     ```json
     {
       "schedule": [
         {"lecture": "Lecture 1", "date": "2024-07-01"},
         {"lecture": "Lecture 2", "date": "2024-07-08"}
       ],
       "instructor": "Dr. Иванов"
     }
     ```
   - *Опция 2 – статический JSON*  
     В файле `mcp_tool.py` можно заменить вызов HTTP на чтение этого файла.

5. **Загрузите данные в Chroma** (первый запуск)  
   ```bash
   python -c "from data_loader import load_faq_to_chroma; load_faq_to_chroma()"
   ```

6. **Запустите бота**  
   ```bash
   python main.py
   ```

## Как это работает

### 1. Загрузка данных в Chroma (`data_loader.py`)

```python
def load_faq_to_chroma():
    # Читаем все .md файлы из data/
    texts = []
    for path in Path("data").glob("*.md"):
        with open(path, "r", encoding="utf-8") as f:
            texts.append(f.read())

    # Разбиваем на чанки
    splitter = RecursiveCharacterTextSplitter(chunk_size=500, chunk_overlap=50)
    chunks = splitter.split_text("\n".join(texts))

    # Генерируем эмбеддинги через Ollama
    embeddings = OllamaEmbeddings(model="nomic-embed-text")

    # Сохраняем в Chroma
    chroma_client = Chroma(persist_directory="./chroma_faq")
    chroma_client.add_texts(chunks, embedding=embeddings)
    chroma_client.persist()
```

### 2. Поиск по локальным документам

```python
def search_course_docs(query: str, k: int = 3) -> List[str]:
    client = Chroma(persist_directory="./chroma_faq")
    results = client.similarity_search_with_score(query, k=k)
    return [doc.page_content for doc, _ in results]
```

### 3. MCP‑стиль инструмент

```python
async def fetch_course_meta(query: str) -> Dict:
    # Пример GET к локальному mock
    url = f"http://localhost:8000/meta?query={urllib.parse.quote_plus(query)}"
    async with httpx.AsyncClient() as client:
        resp = await client.get(url)
        resp.raise_for_status()
        return resp.json()
```

> Если вы используете статический JSON, замените запрос на чтение файла.

### 4. Агент

- **Системный промпт**:  
  ```
  Ты FAQ‑бот для курса. Используй только один из инструментов:
  - search_course_docs: поиск по локальным конспектам
  - fetch_course_meta: получение метаданных (расписание, преподаватель и т.д.)
  Не вызывай оба инструмента одновременно.
  В ответе обязательно укажи source: chroma | mcp_meta.
  ```

- **Маршрутизация**:  
  На основе ключевых слов (`schedule`, `date`, `instructor`) бот решает, какой инструмент вызвать. Это реализовано в цепочке LangChain через `toolkits`.

### 5. CLI

`main.py` содержит:

1. Три предопределённых вопроса:
   - *"Что будет на следующем занятии?"* → MCP‑метаданные.
   - *"Какой материал нужно прочитать для лекции 2?"* → Chroma.
   - *"Опиши термин 'объектно‑ориентированное программирование'."* → Chroma.

2. Интерактивный режим: пользователь вводит вопрос, бот отвечает с указанием источника. Ввод `exit` завершает программу.

## Как добавить новые данные

1. Добавьте новый `.md` файл в папку `data/`.
2. Перезапустите загрузчик:
   ```bash
   python -c "from data_loader import load_faq_to_chroma; load_faq_to_chroma()"
   ```
3. Запускайте бота – он автоматически использует обновлённый индекс.

## Тесты

```bash
python -m unittest discover tests
```

> В репозитории есть простые тесты, проверяющие корректность загрузки и работы инструментов.

## FAQ

| Вопрос | Ответ |
|--------|-------|
| Как изменить модель эмбеддингов? | Измените параметр `model` в `OllamaEmbeddings`. |
| Где хранится ChromaDB? | По умолчанию в папке `./chroma_faq`. Можно переопределить через переменную окружения `CHROMA_PATH`. |
| Как добавить новый MCP‑инструмент? | Создайте функцию, зарегистрируйте её как tool в LangChain и обновите системный промпт. |

## Лицензия

MIT © 2026

--- 

**Приятного кодинга!**
