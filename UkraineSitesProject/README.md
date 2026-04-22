# 🏛️ Проект "Визначні місця України" (JavaFX + MySQL)

## ✅ Виправлена версія - готова до запуску!

### 📦 Що змінено:
- ✅ Правильна Maven структура
- ✅ FXML файл в resources
- ✅ Виправлено шлях до FXML
- ✅ Всі залежності в pom.xml

---

## 🚀 Швидкий старт (3 кроки)

### Крок 1: Створити базу даних MySQL

**Відкрий командний рядок (CMD) або Git Bash:**

```bash
mysql -u root -p
```

**Введи пароль, потім виконай:**

```sql
CREATE DATABASE ukraine_sites;
USE ukraine_sites;

CREATE TABLE sites (
    id INT NOT NULL AUTO_INCREMENT,
    name VARCHAR(255),
    latitude DECIMAL(10, 6),
    longitude DECIMAL(10, 6),
    region VARCHAR(255),
    image VARCHAR(255),
    PRIMARY KEY (id)
);

INSERT INTO sites (name, latitude, longitude, region, image) VALUES
('Софійський собор', 50.452693, 30.514477, 'Київ', 'sophia.jpg'),
('Києво-Печерська лавра', 50.434472, 30.558077, 'Київ', 'lavra.jpg'),
('Хотинська фортеця', 48.515278, 26.493611, 'Чернівецька область', 'khotyn.jpg');

SELECT * FROM sites;
exit;
```

**Або швидше - виконай SQL скрипт:**
```bash
mysql -u root -p < ukraine_sites.sql
```

---

### Крок 2: Налаштувати пароль

Відкрий файл: `src/main/java/database/DatabaseConnection.java`

Знайди рядок 11 і змінити:
```java
private static final String PASSWORD = "";  
```

На свій пароль MySQL:
```java
private static final String PASSWORD = "твій_пароль";
```

Збережи файл (Ctrl+S)

---

### Крок 3: Запустити в IntelliJ IDEA

1. **Відкрити проект:**
   - File → Open → обрати папку `UkraineSitesProject`
   - Trust Project

2. **Дочекатись Maven:**
   - Внизу справа з'явиться повідомлення про Maven
   - Натисни **Import** або **Enable Auto-Import**
   - Почекай 2-3 хвилини (завантажуються бібліотеки)

3. **Запустити:**
   - Праворуч відкрий вкладку **Maven**
   - Розгорни **Plugins → javafx**
   - Двічі клікни на **javafx:run**

**АБО:**
   - Відкрий `src/main/java/UkraineSitesApp.java`
   - Права кнопка → Run 'UkraineSitesApp.main()'

✅ **Готово!** Програма запуститься!

---

## 📁 Структура проекту (Maven стандарт)

```
UkraineSitesProject/
├── pom.xml                              # Maven конфігурація
├── ukraine_sites.sql                    # SQL скрипт
├── .gitignore
├── README.md
└── src/
    └── main/
        ├── java/                        # Java код
        │   ├── UkraineSitesApp.java    # Головний клас
        │   ├── controller/
        │   │   └── SiteController.java
        │   ├── database/
        │   │   ├── DatabaseConnection.java
        │   │   └── SiteDAO.java
        │   └── model/
        │       └── Site.java
        └── resources/                   # Ресурси (FXML, images)
            └── view/
                └── SiteView.fxml
```

---

## 🛠️ Технології

- **Java:** 11+
- **JavaFX:** 17.0.2 (автоматично через Maven)
- **MySQL:** 8.0
- **Maven:** Build tool
- **JDBC:** mysql-connector-j 8.0.33

---

## 💡 Функціонал програми

### Основні операції:
- ✅ **Insert** - додати нове визначне місце
- ✅ **Update** - оновити інформацію
- ✅ **Delete** - видалити запис
- ✅ **Clear** - очистити форму
- ✅ **Print** - вивести в консоль

### Поля для введення:
- ID (автоматично)
- Назва місця
- Широта (градуси)
- Довгота (градуси)
- Регіон (ComboBox)
- Фото (назва файлу)

---

## ⚠️ Можливі проблеми та рішення

### Помилка: "Location is not set"
**Причина:** FXML файл не знайдено  
**Рішення:** ✅ Виправлено в цій версії! FXML тепер в `src/main/resources/view/`

### Помилка: "Connection failed"
**Причина:** Не можна підключитись до MySQL  
**Рішення:**
1. Перевір чи запущений MySQL Server
2. Перевір пароль в `DatabaseConnection.java`
3. Перевір чи створена база `ukraine_sites`

### Помилка: "Table 'ukraine_sites.sites' doesn't exist"
**Причина:** Не створена таблиця  
**Рішення:** Виконай SQL скрипт `ukraine_sites.sql`

### Maven не завантажує залежності
**Рішення:**
1. Клікни правою на `pom.xml` → Maven → Reload Project
2. Або: Maven панель (праворуч) → кнопка 🔄 Reload

### WARNING про deprecated методи
**Це нормально!** Це попередження від Java, програма працює.

---

## 📝 Як користуватись програмою

### Додати нове місце:
1. Заповни всі поля (ID залиш порожнім)
2. Обери регіон з випадаючого списку
3. Натисни **Insert**
4. Запис з'явиться в таблиці

### Редагувати існуюче місце:
1. Клікни на рядок в таблиці
2. Дані з'являться в полях зліва
3. Зміни потрібні поля
4. Натисни **Update**

### Видалити місце:
1. Клікни на рядок в таблиці
2. Натисни **Delete**
3. Підтверди видалення

---

## 🎓 Інформація про проект

**Автор:** Студент групи ТК  
**Університет:** КПІ ім. Ігоря Сікорського  
**Кафедра:** Телекомунікацій  
**Курс:** 4ejqz2v  
**Завдання:** Лекція #5 - JavaFX проект "Визначні місця України"

---

## 📚 Додаткова інформація

### Використані паттерни:
- **MVC** (Model-View-Controller)
- **DAO** (Data Access Object)
- **Singleton** (DatabaseConnection)

### JavaFX компоненти:
- TableView + TableColumn
- TextField
- ComboBox
- Button
- Label
- FXML

### База даних:
- MySQL 8.0
- JDBC Connection
- PreparedStatement (захист від SQL injection)
- ResultSet

---

## 🔗 Корисні посилання

- JavaFX Documentation: https://openjfx.io/
- MySQL Documentation: https://dev.mysql.com/doc/
- Maven Guide: https://maven.apache.org/guides/

---

## ✅ Готово до здачі!

Проект повністю робочий і готовий до:
- ✅ Запуску та демонстрації
- ✅ Завантаження на GitHub
- ✅ Здачі викладачу

**Успіхів! 🎉**
