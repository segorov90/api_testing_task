# API Testing Project for QA Engineer Position
## Этот проект содержит полное решение тестового задания на позицию QA Engineer / Инженер по качеству с фокусом на тестировании REST API.

### Оглавление
- Описание проекта

- Тестируемое API

- Структура проекта

- Установка и запуск

- Результаты тестирования

- Найденные баги

- Тест-кейсы

- Используемые инструменты

- Архитектура тестов

### Описание проекта
Цель: Протестировать API, предоставляющее функционал авторизации, выполнения транзакций и завершения сессии.

#### Задачи:

- Изучить спецификацию API

- Разработать набор тест-кейсов (позитивные/негативные сценарии)

- Создать автоматические тесты в Postman

- Оформить баг-репорты (при обнаружении дефектов)

### Тестируемое API
Базовый URL: https://apitests.nyc.wf

### Эндпоинты:
#### 1. Авторизация
text
POST /authorization
Content-Type: application/json
{
    "username": "admin",
    "password": "qazWSXedc"
}

#### 2. Транзакции
text
POST /transaction
Content-Type: application/json
X-Api-Key: <token>
{
    "action": "withdraw",
    "amount": 10.00
}

#### 3. Завершение сессии
text
GET /logout
X-Api-Key: <token>

## Установка и запуск
### Требования
- Python 3.10+

- pip (менеджер пакетов Python)

- Доступ к интернету (для запросов к API)

### Установка
1. Клонируйте или скачайте проект

2. Установите зависимости:

bash
pip install -r requirements.txt

### Запуск тестов
#### Вариант 1: Python скрипт (рекомендуется)
bash
python api_tester.py
### Вариант 2: Bash скрипт (требуется jq)
bash
chmod +x scripts/test_api.sh
./scripts/test_api.sh
### Вариант 3: Postman коллекция
- Импортируйте файл postman/AQA_Test_Task.postman_collection.json в Postman

- Установите переменную окружения base_url = https://apitests.nyc.wf

- Запустите коллекцию через Runner

### Результаты тестирования
После запуска тестов будут сгенерированы:

1. Консольный отчет

2. JSON отчеты
- test_report.json - детальные результаты всех тестов

- bugs_report.json - описание найденных багов (если есть)

### Используемые инструменты
#### Основные:
- Python 3.10+ - основной язык программирования

- requests - библиотека для HTTP запросов

- Postman - инструмент для ручного и автоматического тестирования API

#### Дополнительные:
- jq - для обработки JSON в bash-скриптах

- pytest - фреймворк для unit-тестирования (альтернативная реализация)

#### Методологии:
- Black-box testing - тестирование без знания внутренней реализации

- Positive/Negative testing - проверка валидных и невалидных данных

- Boundary value analysis - анализ граничных значений

- Error guessing - предположение о возможных ошибках

### Архитектура тестов
#### 1. Класс APITester
Основной класс, инкапсулирующий всю логику тестирования:

python\
class APITester:

    def __init__(self, base_url: str):
        self.base_url = base_url
        self.token = None
        self.balance = None
        self.test_results = []
        self.bugs_found = []

#### 2. Структура TestCase
Dataclass для описания тест-кейсов:

python

@dataclass\
class TestCase:

    id: str
    name: str
    description: str
    endpoint: str
    method: str
    headers: Dict[str, str]
    payload: Dict[str, Any]
    expected_status: int
    expected_result: str
    expected_fields: list
    priority: str
    category: str
#### 3. Процесс тестирования
1. Инициализация - проверка доступности API

2. Тестирование авторизации - получение токена

3. Тестирование транзакций - проверка бизнес-логики

4. Тестирование логаута - проверка завершения сессии

5. Генерация отчетов - создание детальных отчетов

#### 4. Система отчетности
- Цветной консольный вывод - для быстрого анализа

- JSON отчеты - для автоматической обработки

- Детализация багов - для разработчиков