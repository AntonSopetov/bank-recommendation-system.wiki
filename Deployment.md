# Инструкция по развёртыванию приложения

## 1. Системные требования
- Установленная среда выполнения **Java OpenJDK 17**.
- Установленная СУБД **PostgreSQL** (версии 14 и выше) с созданной пустой базой данных `bank_rules`.
- Наличие файла транзакций `transaction.mv.db` в корневой директории запуска приложения.

## 2. Переменные окружения (Environment Variables)
Для связи приложения с базой данных PostgreSQL без изменения файлов конфигурации необходимо задать следующие переменные среды:

| Свойство в application.properties | Переменная среды (Environment Variable) | Описание |
| :--- | :--- | :--- |
| `spring.secondary-datasource.url` | `SPRING_SECONDARY_DATASOURCE_URL` | URL подключения к PostgreSQL (например: `jdbc:postgresql://localhost:5432/bank_rules`) |
| `spring.secondary-datasource.username` | `SPRING_SECONDARY_DATASOURCE_USERNAME` | Имя пользователя базы данных PostgreSQL |
| `spring.secondary-datasource.password` | `SPRING_SECONDARY_DATASOURCE_PASSWORD` | Пароль пользователя базы данных PostgreSQL |

## 3. Команды сборки и запуска

### Сборка проекта в JAR-архив:
Выполните команду в корневой папке проекта (где находится файл `pom.xml`):
```bash
./mvnw clean package -DskipTests
```
После успешного выполнения в папке `target/` появится собранный архив `bank-0.0.1-SNAPSHOT.jar`.

### Запуск приложения с передачей конфигурации:
```bash
java -jar target/bank-0.0.1-SNAPSHOT.jar \
  --SPRING_SECONDARY_DATASOURCE_URL=jdbc:postgresql://localhost:5432/bank_rules \
  --SPRING_SECONDARY_DATASOURCE_USERNAME=postgres \
  --SPRING_SECONDARY_DATASOURCE_PASSWORD=your_password
```