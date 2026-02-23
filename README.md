# Onkology-championat-case

ИИ-ассистент для проверки текущего лечения онкобольных на соответствие клиническим рекомендациям Минздрава.

## Архитектура (RAG)

```
PDF-гайдлайны → Парсинг → Чанки → Embeddings + BM25 → Гибридный поиск → LLM → Ответ
```

### 1. Парсинг и чанкинг
- Все PDF из папки `gidelines/` загружаются автоматически (рус + англ)
- `RecursiveCharacterTextSplitter` — chunk_size=1000, overlap=150
- Метаданные: имя файла + номер страницы сохраняются для цитирования

### 2. Embeddings (векторный поиск)
- Модель: `intfloat/multilingual-e5-small` — бесплатная, 100+ языков
- Хранилище: ChromaDB (in-memory)

### 3. BM25 (поиск по ключевым словам)
- `rank_bm25` — классический лексический поиск
- Хорошо ловит точные термины, которые семантика может пропустить

### 4. Гибридный поиск (Ensemble)
- Weighted Reciprocal Rank Fusion: 50% семантика + 50% BM25
- Кастомный `EnsembleRetriever` (стандартный убран в langchain 1.x)

### 5. LLM (генерация ответа)
- **Groq** (Llama 3.3 70B) — бесплатный, быстрый
- temperature=0.1 для точных медицинских ответов

### 6. RAG-цепочка
- Системный промпт: отвечает только по контексту, указывает источники, не выдумывает
- `hybrid_retriever → format_docs → prompt → llm → StrOutputParser`

## Установка

```bash
pip install langchain langchain-community langchain-text-splitters pypdf sentence-transformers chromadb rank_bm25 langchain-groq
```

## Запуск

1. Положите PDF-гайдлайны в папку `gidelines/`
2. Получите API-ключ Groq: https://console.groq.com/keys
3. Вставьте ключ в ячейку 2 ноутбука `rag_system.ipynb`
4. Запустите ячейки последовательно

