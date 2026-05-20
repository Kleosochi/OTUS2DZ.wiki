Сущности и их атрибуты
Сущности и их атрибуты
1. Users (Пользователи)
Назначение: хранит данные о пользователях системы (клиентах, возможно — администраторах).

Атрибуты:

id (BIGSERIAL, PRIMARY KEY) — уникальный идентификатор пользователя;
named (VARCHAR(25), NOT NULL) — имя пользователя;
email (VARCHAR(55), NOT NULL) — адрес электронной почты (уникальный идентификатор для входа);
phone (VARCHAR(15), NOT NULL) — номер телефона;
address (VARCHAR(255)) — адрес проживания (может быть пустым);
created_at (TIMESTAMP) — дата и время регистрации пользователя в системе.

2. Films (Фильмы)
Назначение: содержит основную информацию о фильмах в каталоге.

Атрибуты:

id (BIGSERIAL, PRIMARY KEY) — уникальный идентификатор фильма;
title (VARCHAR(255), NOT NULL) — название фильма;
year (INTEGER, NOT NULL) — год выпуска фильма;
genre (VARCHAR(50), NOT NULL) — жанр фильма (например, «драма», «комедия», «фантастика»);
rating (DECIMAL(10,2), NOT NULL) — рейтинг фильма (например, по 10‑балльной шкале);
duration_minutes (INT) — продолжительность фильма в минутах;
description (TEXT) — краткое описание или аннотация к фильму;
created_at (TIMESTAMP) — дата добавления фильма в каталог;
owner_user_id (BIGINT, FOREIGN KEY REFERENCES users(id)) — идентификатор пользователя, который добавил фильм в систему (владелец записи).

3. Producers (Продюсеры)
Назначение: хранит информацию о продюсерах фильмов.

Атрибуты:

id (BIGSERIAL, PRIMARY KEY) — уникальный идентификатор продюсера;
named (VARCHAR(25), NOT NULL) — имя продюсера;
lastname (VARCHAR(25), NOT NULL) — фамилия продюсера;
birthday (DATE, NOT NULL) — дата рождения продюсера;
nationality (VARCHAR(25), NOT NULL) — национальность продюсера.

4. Actors (Актёры)
Назначение: хранит информацию об актёрах.

Атрибуты:

id (BIGSERIAL, PRIMARY KEY) — уникальный идентификатор актёра;
named (VARCHAR(25), NOT NULL) — имя актёра;
lastname (VARCHAR(25), NOT NULL) — фамилия актёра;
birthday (DATE, NOT NULL) — дата рождения актёра;
nationality (VARCHAR(25), NOT NULL) — национальность актёра.

5. Film_producers (Связь «Фильм — Продюсер»)
Назначение: реализует связь «многие‑ко‑многим» между фильмами и продюсерами.

Атрибуты:

id (BIGSERIAL, PRIMARY KEY) — уникальный идентификатор записи связи;
film_id (BIGINT, NOT NULL, FOREIGN KEY REFERENCES films(id) ON DELETE CASCADE) — идентификатор фильма;
producer_id (BIGINT, NOT NULL, FOREIGN KEY REFERENCES producers(id) ON DELETE CASCADE) — идентификатор продюсера;
Ограничение: UNIQUE(film_id, producer_id) — гарантирует, что один продюсер не может быть дважды привязан к одному фильму.

6. Film_actors (Связь «Фильм — Актёр»)
Назначение: реализует связь «многие‑ко‑многим» между фильмами и актёрами.

Атрибуты:

id (BIGSERIAL, PRIMARY KEY) — уникальный идентификатор записи связи;
film_id (BIGINT, NOT NULL, FOREIGN KEY REFERENCES films(id) ON DELETE CASCADE) — идентификатор фильма;
actor_id (BIGINT, NOT NULL, FOREIGN KEY REFERENCES actors(id) ON DELETE CASCADE) — идентификатор актёра;
role_name (VARCHAR(100)) — название роли, которую актёр сыграл в фильме (например, «Джон Смит», «Доктор»);
is_main_actor (BOOLEAN, DEFAULT FALSE) — флаг, указывающий, является ли актёр главным в фильме (TRUE — главный, FALSE — второстепенный);
Ограничение: UNIQUE(film_id, actor_id) — гарантирует, что один актёр не может быть дважды привязан к одному фильму.

7. Orders (Заказы/Аренды)
Назначение: отслеживает операции аренды фильмов пользователями.

Атрибуты:

id (BIGSERIAL, PRIMARY KEY) — уникальный идентификатор заказа;
user_id (BIGINT, FOREIGN KEY REFERENCES users(id)) — идентификатор пользователя, оформившего заказ;
film_id (BIGINT, FOREIGN KEY REFERENCES films(id)) — идентификатор арендованного фильма;
rental_date (TIMESTAMP) — дата и время оформления аренды;
return_date (TIMESTAMP) — планируемая или фактическая дата возврата фильма.



Диаграмма с помощью ERD Tools
<img width="1215" height="765" alt="image" src="https://github.com/user-attachments/assets/9f0b8192-6b69-4f35-87d3-a2b0eba7833e" />

SQL-код создания базы данных. Выполнен в PGAdmin , таблицы созданы.

-- 1. Сначала создаём таблицу users (она не зависит от других)
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    named VARCHAR(25) NOT NULL,
    email VARCHAR(55) NOT NULL,
    phone VARCHAR(15) NOT NULL,
    address VARCHAR(255),
    created_at TIMESTAMP
);

-- 2. Затем создаём films (теперь users уже существует)
CREATE TABLE films (
    id BIGSERIAL PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    year INTEGER NOT NULL,
    genre VARCHAR(50) NOT NULL,
    rating DECIMAL(10,2) NOT NULL,
    duration_minutes INT,
    description TEXT,
    created_at TIMESTAMP,
    owner_user_id BIGINT REFERENCES users(id) -- теперь эта ссылка работает
);

-- 3. Создаём таблицы без внешних ключей — producers и actors
CREATE TABLE producers (
    id BIGSERIAL PRIMARY KEY,
    named VARCHAR(25) NOT NULL,
    lastname VARCHAR(25) NOT NULL,
    birthday DATE NOT NULL,
    nationality VARCHAR(25) NOT NULL
);

CREATE TABLE actors (
    id BIGSERIAL PRIMARY KEY,
    named VARCHAR(25) NOT NULL,
    lastname VARCHAR(25) NOT NULL,
    birthday DATE NOT NULL,
    nationality VARCHAR(25) NOT NULL
);

-- 4. Создаём таблицы-связки (они ссылаются на уже созданные таблицы)
CREATE TABLE film_producers (
    id BIGSERIAL PRIMARY KEY,
    film_id BIGINT NOT NULL REFERENCES films(id) ON DELETE CASCADE,
    producer_id BIGINT NOT NULL REFERENCES producers(id) ON DELETE CASCADE,
    UNIQUE(film_id, producer_id)
);

CREATE TABLE film_actors (
    id BIGSERIAL PRIMARY KEY,
    film_id BIGINT NOT NULL REFERENCES films(id) ON DELETE CASCADE,
    actor_id BIGINT NOT NULL REFERENCES actors(id) ON DELETE CASCADE,
    role_name VARCHAR(100),
    is_main_actor BOOLEAN DEFAULT FALSE,
    UNIQUE(film_id, actor_id)
);

-- 5. В конце создаём orders (ссылается на users и films, которые уже созданы)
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






