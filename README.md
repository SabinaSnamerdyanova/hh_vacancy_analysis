# HH.ru Vacancy Salary Analysis

Проект по сбору и анализу данных вакансий с hh.ru  
с приведением зарплат к единому формату (рубли в месяц)  
и интерактивной визуализацией.

---

##  Project Description

Проект состоит из двух частей:

1. **Парсинг данных**
   - Сбор вакансий с hh.ru
   - Сохранение данных в SQLite базу данных
   - Обработка зарплат в разных валютах и форматах

2. **Анализ и визуализация**
   - Перевод всех зарплат в рубли за месяц
   - Анализ топ-10 самых высоких зарплат
   - Анализ самых востребованных профессий
   - Анализ распределения вакансий по городам
   - Интерактивные графики с использованием `ipywidgets`

---

##  Project Structure

```text
parser.ipynb          # парсинг hh.ru + создание базы данных
project.ipynb         # анализ данных и визуализация
data/
 └── sample_vacancy.csv   # пример данных
README.md
requirements.txt
.gitignore
```
---
## Technologies Used
* Python
* pandas
* numpy
* matplotlib
* ipywidgets
* SQLite
* BeautifulSoup
---

## How to Run
### 1. Клонировать репозиторий
```bash
git clone https://github.com/USERNAME/REPOSITORY_NAME.git
cd REPOSITORY_NAME
```
### 2. Установить зависимости
```bash
pip install -r requirements.txt
```
### 3. Запустить Jupyter Notebook
```bash
jupyter notebook
```
### 4. Выполнение
### Сначала запустить parser.ipynb (создаёт join.db)
### Затем запустить project.ipynb

---

## Data

### Файл sample_vacancy.csv содержит часть данных и используется для демонстрации структуры данных.

### Полная база данных не включена в репозиторий и создаётся локально при запуске парсера.