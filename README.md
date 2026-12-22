# Deep Learning: учебный репозиторий

Материалы курса: конспекты лекций и семинаров и решения домашних заданий.

## Структура

Все темы находятся в `src/` и расположены в порядке изучения:

- `src/01 Введение в NLP. Эмбеддинги слов/`
- `src/02 Рекуррентные нейронные сети (RNN)/`
- `src/03 Языковое моделирование/`
- `src/04 Машинный перевод и механизм attention/`
- `src/05 Архитектура Transformer/`
- `src/06 Предобучение и дообучение языковых моделей/`
- `src/07 От GPT до GPT-3. Zero-shot learning/`
- `src/08 GPT-2/`
- `src/09 GPT-3/`
- `src/10 RAG/`
- `src/11 Интерпретируемость трансформеров/`
- `src/12 LLM-агенты/`

Разделы содержат материалы лекций, семинаров и домашние задания. Часть файлов пока содержит только заголовки и будет заполняться по мере прохождения курса.

## Работа в VS Code

Откройте папку репозитория в VS Code. Для работы с блокнотами установите расширения Python и Jupyter и выберите Python-ядро; зависимости будут определяться заданиями.

### Запуск блокнота первого семинара в VS Code

Откройте в VS Code корневую папку проекта и блокнот семинара. В правом верхнем углу блокнота выберите **Select Kernel → Jupyter Kernel → Python (Deep Learning)** (или **Python Environments → .venv**). Затем запускайте ячейки последовательно. Расширения Python и Jupyter должны быть включены.

Для восстановления окружения на macOS с Python 3.12 в терминале из корня проекта:

```bash
python3.12 -m venv .venv
.venv/bin/python -m pip install -r requirements-seminar-01.txt
.venv/bin/python -m spacy download en_core_web_sm
.venv/bin/python -m nltk.downloader punkt_tab stopwords wordnet
.venv/bin/python -m ipykernel install --user --name deep-learning-course --display-name "Python (Deep Learning)"
```

При первом использовании могут скачиваться 20 Newsgroups и предобученные векторы GloVe; потребуется интернет и свободное место. Зарегистрированное ядро привязано к пути `.venv`: после перемещения проекта или пересоздания окружения повторите последнюю команду. Если VS Code уже запомнил другой интерпретатор, выберите `.venv/bin/python` через **Python: Select Interpreter**.
