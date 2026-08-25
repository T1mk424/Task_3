# Task_3


UI-автотесты на **Pytest + Selenium + POM + Allure** для учебного сервиса «Stellar Burgers": https://qa-stellarburgers.education-services.ru

## Структура проекта

```
Task_3/
├── allure_report/                   # Результаты тестов (JSON, TXT, HTML) для Allure
├── locators/                        # Определение локаторов веб-элементов
│   ├── account_page_locators.py     # Локаторы личного кабинета
│   ├── login_page_locators.py       # Локаторы страницы авторизации
│   ├── main_page_locators.py        # Локаторы главной страницы
│   ├── order_page_locators.py       # Локаторы страниц оформления заказа
│   └── password_recovery_locators.py# Локаторы страницы восстановления пароля
│
├── pages/                           # Реализация классов страниц (Page Objects)
│   ├── base_page.py                 # Базовый класс страницы с общими методами
│   ├── account_page.py              # Действия на странице личного кабинета
│   ├── login_page.py                # Действия на странице авторизации
│   ├── main_page.py                 # Действия на главной странице
│   ├── order_page.py                # Действия со страницами заказов
│   └── password_recovery_page.py    # Действия со страницей восстановления пароля
│
├── tests/                           # Сценарии автотестов
│   ├── test_account_page.py         # Тесты функционала личного кабинета
│   ├── test_main_page.py            # Тесты главной страницы
│   ├── test_order_page.py           # Тесты оформления заказа и корзины
│   └── test_recovery_password_page.py # Тесты восстановления пароля
│
├── conftest.py                      # Конфигурационный файл pytest (фикстуры драйвера, хуки)
├── data.py                          # Статические тестовые данные(драйверы)
├── helpers.py                       # Вспомогательные утилиты и методы
├── requirements.txt                 # Список внешних зависимостей проекта
├── urls.py                          # Константы адресов страниц приложения (URL)
└── README.md                        # Документация проекта
```
## Технологический стек
* **Язык**: Python 3.14+
* **Тест-раннер**: Pytest 8.3.5
* **Инструмент автоматизации UI:** Selenium WebDriver
* **Отчетность**: Allure 2.13.5

**Установка зависимостей**
```bash
pip install -r requirements.txt
```

## Запуск тестов
Запуск всех тестов с Allure:

```bash
pytest tests/ --alluredir=allure-results
```

Генерация Allure отчета:

```bash
allure generate allure-results -o allure-report --clean
```

Открытие Allure отчета:

```bash
allure open allure-report
```

Запуск конкретного тестового класса:

```bash
pytest tests/test_create_order.py -v
```