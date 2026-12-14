[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mandrus-ai/introduction-to-ai-labs/blob/main/lab1/notebooks/lab1.ipynb)

# Практическое занятие 1. Рабочее окружение

В папке `data` хранится таблица Titanic, в `notebooks` — ноутбук `lab1.ipynb`.
В `requirements.txt` записаны версии установленных пакетов.

В папке `lab1` создайте окружение командой `python -m venv .venv`,
активируйте его и выполните `python -m pip install -r requirements.txt`.
Откройте `notebooks/lab1.ipynb` в VS Code и выберите ядро из `.venv`.

## Сравнение сред

| Параметр | VS Code / локальное ядро | Colab |
|---|---|---|
| Версия Python | 3.12.10 | 3.13.18 |
| Версия pandas | 3.1.2 | 2.2.3 |
| Где хранятся файлы | Windows, папка lab1 | Временная файловая система Linux, /content |
| Что потребовалось для запуска | Ядро из .venv с pandas, matplotlib и ipykernel | Подключить стандартную среду Python 3 и выполнить все ячейки |
