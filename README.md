# REST API для заметок на Go

Цели:

1.	Освоить принципы проектирования REST API.
2.	Научиться разрабатывать структуру проекта backend-приложения на Go.
3.	Спроектировать и реализовать CRUD-интерфейс (Create, Read, Update, Delete) для сущности «Заметка».
4.	Освоить применение слоистой архитектуры (handler → service → repository).
5.	Подготовить основу для интеграции с базой данных и JWT-аутентификацией в следующих занятиях.

> 📝 В ходе практического задания был создан мини-сервис для работы с заметками с использованием Go и in-memory репозитория. Решение поддерживает CRUD-операции и HTTP-интерфейс.

---

## 🗂 Структура проекта

### 📁 Организация файлов

Проект разделён на несколько логических блоков: модели, репозиторий, обработчики HTTP и точка входа.

<img width="174" height="337" alt="project-structure" src="https://github.com/user-attachments/assets/fd1fd290-60ee-4d61-a66e-eb7bb61010d4" />

---

### 🧩 Инструменты разработки

Для комфортной работы с проектом были установлены необходимые расширения среды разработки.

<img width="979" height="147" alt="extensions" src="https://github.com/user-attachments/assets/9ea8d6af-1a6e-497f-ae17-d90972f5fa5e" />

---

## ⚙️ Модель данных

Файл `note.go` описывает структуру заметки, включая идентификатор, заголовок и содержание.

<img width="244" height="212" alt="note-model" src="https://github.com/user-attachments/assets/f4f1107a-35f1-4915-a4e6-c9d7ae02f64c" />

---

## 🗄 In-memory репозиторий

Файл `note_mem.go` реализует CRUD для заметок, позволяя создавать, читать, обновлять и удалять записи без использования внешней базы данных.

<img width="450" height="1008" alt="note-mem" src="https://github.com/user-attachments/assets/df4b0477-84dc-43c6-a7e3-2e9c8df198f1" />

---

## 🌐 HTTP-обработчики

Файл `notes.go` содержит обработку HTTP-запросов:  
- создание заметки  
- получение списка и отдельных заметок  
- обновление  
- удаление

<img width="435" height="994" alt="notes-handler" src="https://github.com/user-attachments/assets/2aa91438-cc07-45ef-bb61-e42ebd9e27a5" />

---

## 🧭 Маршрутизация

В файле `router.go` реализована маршрутизация всех эндпоинтов сервиса, связывающая обработчики с HTTP-путями.

<img width="368" height="279" alt="router" src="https://github.com/user-attachments/assets/74ed1a48-1aa1-4a30-87f4-2acb5c3b84a8" />

---

## 🚀 Точка входа

Файл `main.go` отвечает за запуск сервера и инициализацию всех компонентов проекта.

<img width="364" height="289" alt="main-go" src="https://github.com/user-attachments/assets/01f5cbba-3639-412d-9cb7-cccfc9600401" />

---

## ✅ Проверка работы сервиса

После запуска сервера была проведена ручная проверка через Postman.

---

### ✏️ Создание заметки

<img width="691" height="412" alt="create-note" src="https://github.com/user-attachments/assets/43696791-2d50-4a7d-be25-89a40aa3b95e" />

---

### 📋 Получение всех заметок

<img width="697" height="634" alt="get-all-notes" src="https://github.com/user-attachments/assets/874f2056-fc1f-4e49-8349-ca7042eadbeb" />

---

### 🔍 Получение конкретной заметки

<img width="525" height="414" alt="get-note" src="https://github.com/user-attachments/assets/fef10779-b872-4cfb-97be-3083eece7ad5" />

---

### ✏️ Обновление заметки

<img width="721" height="422" alt="update-note" src="https://github.com/user-attachments/assets/48257205-b95b-4f17-8613-02d49551addf" />

---

### 🗑 Удаление заметки

<img width="711" height="348" alt="delete-note" src="https://github.com/user-attachments/assets/31957b1f-cd5e-488d-964a-bc2bc57c2bc4" />

---

### 📦 Состояние после удаления

<img width="700" height="547" alt="after-delete" src="https://github.com/user-attachments/assets/c7163699-671b-44ae-8ecc-148ba3884997" />

---

## 🏁 Итог

Реализован мини-сервис для управления заметками с in-memory хранилищем.  
Основные возможности:
- CRUD для заметок
- HTTP API
- Простая маршрутизация
- Проверка работы через Postman

Сервис демонстрирует базовые принципы построения backend-приложений на Go.
