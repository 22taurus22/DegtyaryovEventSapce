# EventSpace – автоматизация бронирования event‑пространства

## Описание
Клиент-серверное приложение для бронирования залов, учёта клиентов, платежей и документов.

## Технологии
- СУБД: MS SQL Server
- Приложение: WPF (.NET 6 / .NET Framework)
- Язык разметки: XAML

## Инструкция по развёртыванию
1. Открыть SQL Server Management Studio.
2. Выполнить скрипты из папки `Database` в порядке:
   - CreateDatabase.sql
   - CreateTables.sql
   - Constraints.sql
   - Indexes.sql
   - Views.sql
   - StoredProcedures.sql
3. Открыть решение в Visual Studio и запустить проект.

## Документация
- Руководство администратора – `Docs/AdminGuide.pdf`
- Руководство пользователя – `Docs/UserGuide.pdf`

## Автор
Дегтярёв Данил, группа ДИ-31
