(venv) PS C:\Users\Владелец\invoice-pdf> .\.venv\Scripts\python.exe .\generate_invoice.py
Генерация PDF по чеку
Данные:    C:\Users\Владелец\invoice-pdf\data
Шаблоны:   C:\Users\Владелец\invoice-pdf\templates
Результат: C:\Users\Владелец\invoice-pdf\output

Файлы с данными
----------------------------------------------------
  1. invoices.csv
  2. invoices.json

HTML-шаблоны
----------------------------------------------------
  1. invoice.html
  2. receipt.html

Файл данных [1-2]: 2

HTML-шаблон [1-2]: 2

Доступные чеки
----------------------------------------------------
     Invoice id   Дата         Покупатель             Сумма
  1. INV-2107     10.12.2026   ООО «Луч»              37 200,00 ₽
  2. INV-2108     12.12.2026   Иванов Иван Иванович   5 000,00 ₽

Номер или invoice id [1-2]: 2

PDF сохранён: C:\Users\Владелец\invoice-pdf\output\INV-2108.pdf
Открываю файл в системной программе.
