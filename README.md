# Python_Language

![License](https://img.shields.io/github/license/svetlyobg/Python_Language)
![GitHub repo size](https://img.shields.io/github/repo-size/svetlyobg/Python_Language)
![GitHub top language](https://img.shields.io/github/languages/top/svetlyobg/Python_Language)
![GitHub language count](https://img.shields.io/github/languages/count/svetlyobg/Python_Language)
![GitHub pull requests](https://img.shields.io/github/issues-pr/svetlyobg/Python_Language)
![GitHub issues](https://img.shields.io/github/issues/svetlyobg/Python_Language)
![Twitter Follow](https://img.shields.io/twitter/follow/svkosev?style=social)

[Български](#български) · [English](#english)

---

## Български

Архив с учебни скриптове и упражнения на Python 3 от 2016–2017 г., включващ задачи от курса по Python в SoftUni (юли 2016 г.), рисуване с модула `turtle` и скрипт за честотен анализ на числата от тото 6/49 (2017 г.).

### Съдържание

#### Основна папка

| Файл | Описание |
| --- | --- |
| `Lists.py` | Преброява честотата на изтеглените числа в 50 тиража (`t1`–`t50`) на 6/49 за 2017 г. чрез `collections.Counter` и извежда най-често срещаните. |
| `setup.py` | Конфигурация за `cx_Freeze` за компилиране на `Lists.py` в Windows `.exe` (заедно с `autorun.inf` и `lottery.png`). |
| `dataInput.py` | Чете възраст от конзолата с `input()` и я отпечатва. |
| `dateTimeBDay.py` | Чернова за парсване на рождена дата (`mm/dd/yyyy`) с `datetime.datetime.strptime` и пресмятане на разлика в дни. |
| `testpy.py` | Упражнение с основи на Python: променливи, типове, ключови думи (`keyword.kwlist`), оператори, `if`, `for`/`continue`, функции и форматиране на числа. |
| `tiraj.py` | Отпечатва `Тираж 1` до `Тираж 100` чрез вложени `for` цикли. |
| `trainYourBrain.py` | Пресмята приоритета на операциите за `6-1*0+2/2` и `3-3*6+2`. |
| `videoLessons` | Текстов файл с два YouTube линка към видео уроци по Python. |

#### `SoftUniJuly2016/`

| Файл / папка | Описание |
| --- | --- |
| `1/` | Лекция 1 (14.07.2016): бележки и упражнения по основи на Python (`Основи на Python.py`, `test.py`) и рисуване с `turtle` (`demoTurtle.py`, `taskDrawLenAndAngle.py`, `taskSquare.py`). |
| `2 Стрингове, вградени структури данни/` | Лекция 2: работа със стрингове (`strings.py`) и задача за съкращаване на текст до 10 символа (`task_text_10_symbols.py`). |
| `3. Функции, параметри, изключения, файлове/` | Лекция 3: скрипт с линк към видео лекцията (`first.py`). |
| `chessBoard.py` | Чернова за рисуване на шахматна дъска с `turtle`. |
| `problem5.py` | Рисува геометрична фигура с `turtle` по зададен брой стъпки (завой 134°, дължина 120). |
| `problem6.py` | Рисува безкрайна многоцветна спирала с `turtle`. |
| `triagle.py` | Рисува редица от 8 редуващи се запълнени и празни триъгълника с `turtle`. |

### Изисквания

- Python 3 (включително вградения модул `turtle` / `tkinter` за графичните скриптове)
- По избор: `cx_Freeze`, ако искате да компилирате отново `setup.py`

### Употреба

Изпълнете избрания скрипт от главната папка на хранилището:

```bash
python Lists.py
python testpy.py
python SoftUniJuly2016/triagle.py
```

### Бележки

- Скриптовете от 2016–2017 г. са запазени в оригиналния си вид като учебен архив.
- Две чернови са недовършени в архива: `dateTimeBDay.py` (липсват `import datetime` и дефиниция на `currentDate`) и `SoftUniJuly2016/chessBoard.py` (има синтактични грешки на редове 7 и 9).
- `SoftUniJuly2016/1/taskDrawLenAndAngle.py` и `SoftUniJuly2016/problem6.py` използват безкраен `while True` цикъл — затворете прозореца на `turtle` или натиснете `Ctrl+C`, за да ги спрете.

### Лиценз

Този проект е лицензиран под [MIT лиценза](LICENSE).

---

## English

An archive of Python 3 learning scripts and practice exercises from 2016–2017, including tasks from the SoftUni July 2016 Python course, `turtle` graphics exercises, and a frequency counter for Bulgarian 6/49 lottery draws (2017).

### Contents

#### Root Directory

| File | Description |
| --- | --- |
| `Lists.py` | Counts the frequency of numbers drawn across 50 draws (`t1`–`t50`) of Bulgarian 6/49 (year 2017) using `collections.Counter` and prints the most common numbers. |
| `setup.py` | `cx_Freeze` configuration for packaging `Lists.py` into a Windows `.exe` (together with `autorun.inf` and `lottery.png`). |
| `dataInput.py` | Prompts for an age using `input()` and prints it. |
| `dateTimeBDay.py` | Draft snippet for parsing a birthday (`mm/dd/yyyy`) with `datetime.datetime.strptime` and calculating a difference in days. |
| `testpy.py` | Python basics practice covering variables, types, keywords (`keyword.kwlist`), operators, `if`, `for`/`continue`, functions, and float formatting. |
| `tiraj.py` | Prints `Тираж 1` through `Тираж 100` using nested `for` loops. |
| `trainYourBrain.py` | Evaluates operator precedence for `6-1*0+2/2` and `3-3*6+2`. |
| `videoLessons` | Text file containing two YouTube links to Python video tutorials. |

#### `SoftUniJuly2016/`

| File / Folder | Description |
| --- | --- |
| `1/` | Lecture 1 (14.07.2016): Python basics notes and exercises (`Основи на Python.py`, `test.py`) and `turtle` drawing scripts (`demoTurtle.py`, `taskDrawLenAndAngle.py`, `taskSquare.py`). |
| `2 Стрингове, вградени структури данни/` | Lecture 2: string operations (`strings.py`) and a task that truncates input text to 10 characters (`task_text_10_symbols.py`). |
| `3. Функции, параметри, изключения, файлове/` | Lecture 3: script printing a link to the video lecture (`first.py`). |
| `chessBoard.py` | Draft `turtle` script for drawing a chessboard. |
| `problem5.py` | Draws a `turtle` geometric pattern for a user-specified number of steps (134° turn, length 120). |
| `problem6.py` | Draws an infinite multi-color spiral with `turtle`. |
| `triagle.py` | Draws a row of 8 alternating filled and unfilled triangles with `turtle`. |

### Requirements

- Python 3 (with built-in `turtle` / `tkinter` support for the graphics scripts)
- Optional: `cx_Freeze` if rebuilding `setup.py`

### Usage

Run any script from the repository root:

```bash
python Lists.py
python testpy.py
python SoftUniJuly2016/triagle.py
```

### Notes

- The 2016–2017 scripts are preserved as-is as a learning archive.
- Two draft scripts are incomplete in the archive: `dateTimeBDay.py` (missing `import datetime` and `currentDate`) and `SoftUniJuly2016/chessBoard.py` (contains syntax errors on lines 7 and 9).
- `SoftUniJuly2016/1/taskDrawLenAndAngle.py` and `SoftUniJuly2016/problem6.py` run infinite `while True` loops — close the `turtle` window or press `Ctrl+C` to stop them.

### License

This project is licensed under the [MIT License](LICENSE).
