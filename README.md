## 🧪 Тестирование (Unit Tests)

В проекте реализованы unit-тесты для проверки бизнес-логики сервиса. 

**Ссылка на репозиторий:** [https://github.com/Ryoq4l/marketplace-wallet](https://github.com/Ryoq4l/marketplace-wallet)

### Где посмотреть тесты
Посмотреть код тестов можно в директории:
`src/test/java/com/adelok/wallet_service/`

Структура тестов:
- **`entity/WalletTest.java`** — unit-тесты, покрывающие логику работы сущности кошелька (валидация данных, изменения баланса и т.д.).
- **`WalletServiceApplicationTests.java`** — базовый контекстный тест для проверки корректности запуска Spring Boot приложения.

### Как запустить тесты локально
1. Склонируйте репозиторий:
   ```bash
   git clone https://github.com/Ryoq4l/marketplace-wallet.git
2.Перейдите в директорию проекта

Запустите тесты с помощью Maven

``./mvnw test
``
