# 🏨 Hotel Booking — Запуск проекта

## 1. Необходимые программы
- Node.js
- PostgreSQL
- npm

## 2. Установка зависимостей

Открой PowerShell в папке проекта и выполни:

```powershell
npm.cmd install
```

## 3. Настройка базы данных PostgreSQL

Создай базу данных с названием:

```sql
CREATE DATABASE hotel_booking;
```

Настрой файл `.env`:

```env
DATABASE_URL="postgresql://postgres:YOUR_PASSWORD@localhost:5432/hotel_booking?schema=public"
JWT_SECRET="your-secret-key"
JWT_EXPIRES_IN="1d"
PORT=3000
```

Вместо `YOUR_PASSWORD` укажи пароль своего PostgreSQL.

## 4. Подготовка базы данных

Сгенерируй Prisma Client:

```powershell
npm.cmd run prisma:generate
```

Примени миграции:

```powershell
npm.cmd run prisma:deploy
```

Добавь тестовые данные:

```powershell
npm.cmd run prisma:seed
```

## 5. Запуск сайта

Запусти сервер:

```powershell
npm.cmd run dev
```

Открой сайт в браузере:

http://localhost:3000

## 6. Запуск тестов

```powershell
npm.cmd test
```

---

**Технологии проекта:**
- Node.js
- JavaScript
- Express.js
- PostgreSQL
- Prisma ORM
- JWT
- HTML, CSS, JavaScript

**Проект:** Hotel Booking — система бронирования гостиницы.
