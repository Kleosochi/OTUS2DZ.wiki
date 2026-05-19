Сущности и их атрибуты
1. Сущность: users (клиенты)

Атрибуты:

id (BIGSERIAL) — первичный ключ, уникальный идентификатор клиента;
named (VARCHAR(25)) — имя клиента, обязательное поле;
email (VARCHAR(55)) — электронная почта клиента, обязательное поле;
phone (VARCHAR(15)) — номер телефона клиента, обязательное поле;
address (VARCHAR(255)) — адрес клиента (может быть пустым);
created_at (TIMESTAMP) — дата и время создания записи о клиенте.

2. Сущность: films (Фильмы)

Атрибуты:
id (BIGSERIAL) — первичный ключ, уникальный идентификатор фильма;
title (VARCHAR(255)) — название фильма, обязательное поле;
year (INTEGER) — год выпуска фильма, обязательное поле;
genre (VARCHAR(50)) — жанр фильма, обязательное поле;
rating (DECIMAL(10,2)) — рейтинг фильма, обязательное поле (точность до двух знаков после запятой);
duration_minutes (INT) — продолжительность фильма в минутах (может быть пустым);
description (TEXT) — описание фильма (может быть пустым);
created_at (TIMESTAMP) — дата и время добавления фильма в базу данных;
owner_user_id (BIGINT) — внешний ключ, ссылающийся на id в таблице users, указывает на клиента.

3. Сущность: producers (Продюсеры)

Атрибуты:
id (BIGSERIAL) — первичный ключ, уникальный идентификатор продюсера;
film_id (BIGINT) — внешний ключ, ссылающийся на id в таблице films, указывает на фильм, к которому относится продюсер;
named (VARCHAR(25)) — имя продюсера, обязательное поле;
lastname (VARCHAR(25)) — фамилия продюсера, обязательное поле;
birthday (DATE) — дата рождения продюсера, обязательное поле;
nationality (VARCHAR(25)) — национальность продюсера, обязательное поле.

4. Сущность: actors (Актёры)

Атрибуты:
id (BIGSERIAL) — первичный ключ, уникальный идентификатор актёра;
film_id (BIGINT) — внешний ключ, ссылающийся на id в таблице films, указывает на фильм, в котором снимался актёр;
named (VARCHAR(25)) — имя актёра, обязательное поле;
lastname (VARCHAR(25)) — фамилия актёра, обязательное поле;
birthday (DATE) — дата рождения актёра, обязательное поле;
nationality (VARCHAR(25)) — национальность актёра, обязательное поле.

5. Сущность: orders (Заказы/Аренды)

Атрибуты:

id (BIGSERIAL) — первичный ключ, уникальный идентификатор заказа;
user_id (BIGINT) — внешний ключ, ссылающийся на id в таблице users, указывает на пользователя, оформившего заказ;
film_id (BIGINT) — внешний ключ, ссылающийся на id в таблице films, указывает на арендуемый фильм;
rental_date (TIMESTAMP) — дата и время оформления аренды фильма;
return_date (TIMESTAMP) — дата и время возврата фильма (может быть пустым, если фильм ещё не возвращён).

Диаграмма с помощью ERD Tools
<img width="1494" height="860" alt="image" src="https://github.com/user-attachments/assets/d862b8d4-0778-4afd-bdfb-b9618737c037" />

SQL-код создания базы данных. Выполнен в PGAdmin , таблицы созданы.

CREATE TABLE users (
  id BIGSERIAL PRIMARY KEY,
  named VARCHAR(25) NOT NULL,
  email VARCHAR(55) NOT NULL,
  phone VARCHAR(15) NOT NULL,
  address VARCHAR(255),
  created_at TIMESTAMP
);

CREATE TABLE films (
  id BIGSERIAL PRIMARY KEY,
  title VARCHAR(255) NOT NULL,
  year INTEGER NOT NULL,
  genre VARCHAR(50) NOT NULL,
  rating DECIMAL(10,2) NOT NULL,
  duration_minutes INT,
  description TEXT,
  created_at TIMESTAMP,
  owner_user_id BIGINT REFERENCES users(id) -- связь: фильм принадлежит клиенту
);

CREATE TABLE producers (
  id BIGSERIAL PRIMARY KEY,
  film_id BIGINT REFERENCES films(id),
  named VARCHAR(25) NOT NULL,
  lastname VARCHAR(25) NOT NULL,
  birthday DATE NOT NULL,
  nationality VARCHAR(25) NOT NULL
);

CREATE TABLE actors (
  id BIGSERIAL PRIMARY KEY,
  film_id BIGINT REFERENCES films(id),
  named VARCHAR(25) NOT NULL,
  lastname VARCHAR(25) NOT NULL,
  birthday DATE NOT NULL,
  nationality VARCHAR(25) NOT NULL
);

CREATE TABLE orders (
  id BIGSERIAL PRIMARY KEY,
  user_id BIGINT REFERENCES users(id),
  film_id BIGINT REFERENCES films(id),
  rental_date TIMESTAMP,
  return_date TIMESTAMP
);


Запросы выполнены в Beaver
1. Фильмы жанра «Драма», выпущенные после 2010 года:

SELECT * FROM films WHERE genre = 'Драма' AND year > 2010;

2. Список актёров, отсортированных по фамилии в алфавитном порядке:

SELECT * FROM actors ORDER BY lastname ASC;

3. Топ‑5 фильмов с самым высоким рейтингом:

SELECT * FROM films
ORDER BY rating DESC
LIMIT 5;

4. Следующая страница (фильмы с 6‑го по 10‑й) из отсортированного по рейтингу списка:

SELECT * FROM films
ORDER BY rating DESC
LIMIT 5 OFFSET 5;

//запросы проверила в beaver, работают.

Результат создания таблиц и наполнения несколькими данными
актеры actors

<img width="1283" height="913" alt="image" src="https://github.com/user-attachments/assets/18786848-1438-46d0-a3e0-dbd6f62e4f2b" />

фильмы films

<img width="1215" height="306" alt="image" src="https://github.com/user-attachments/assets/7efe4d62-a499-4b17-92b4-a918dedc4ea9" />

заказы orders

<img width="651" height="306" alt="image" src="https://github.com/user-attachments/assets/9b6b25ac-cd73-4f95-b142-9933874ccb6d" />

продюсеры producers

<img width="757" height="274" alt="image" src="https://github.com/user-attachments/assets/3bcd5a4d-1acc-49b9-a88e-f2e89bbd4a27" />

клиенты users

<img width="860" height="241" alt="image" src="https://github.com/user-attachments/assets/f1b0caef-daf4-43d6-bbdf-e5fefd7fc085" />




