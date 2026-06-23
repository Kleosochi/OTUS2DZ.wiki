Представления (Views)
1. Создайте представление CustomerMovieRentalView, которое объединяет информацию о клиентах и фильмах, которые они брали в аренду. Включите следующие столбцы: фио клиента, его номер телефона, название фильма, количество дней в аренде фильма у клиента

CREATE VIEW CustomerMovieRentalView AS
SELECT
    c.customer_id,
    c.first_name AS customer_first_name,
    c.last_name AS customer_last_name,
    c.email,
    m.movie_id,
    m.title,
    m.genre,
    m.rating,
    r.rental_date,
    r.return_date
FROM rentals r
JOIN customers c ON r.customer_id = c.customer_id
JOIN movies m ON r.movie_id = m.movie_id;

2. Напишите запрос, который покажет все фильмы, взятые в аренду клиентами в марте 2022 года, используя созданное представление.

SELECT *
FROM CustomerMovieRentalView
WHERE rental_date BETWEEN '2022-03-01' AND '2022-03-31';

Триггеры (Triggers)

3. Создайте триггер, который автоматически обновляет поле rental_date в таблице Rental на текущую дату, если пользователь пытается вставить запись с пустым значением rental_date. Используйте BEFORE INSERT триггер.

CREATE OR REPLACE FUNCTION set_rental_date()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.rental_date IS NULL THEN
        NEW.rental_date := CURRENT_DATE;
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Создание триггера
CREATE TRIGGER before_insert_rental
    BEFORE INSERT ON rentals
    FOR EACH ROW
    EXECUTE FUNCTION set_rental_date();

4. Создайте триггер, который предотвращает удаление записей о фильмах, если они связаны с таблицей Rental. Используйте BEFORE DELETE триггер.

CREATE OR REPLACE FUNCTION prevent_movie_deletion()
RETURNS TRIGGER AS $$
BEGIN
    IF EXISTS (
        SELECT 1 FROM rentals WHERE movie_id = OLD.movie_id
    ) THEN
        RAISE EXCEPTION 'Нельзя удалить фильм с ID %, так как он фигурирует в записях об аренде', OLD.movie_id;
    END IF;
    RETURN OLD;
END;
$$ LANGUAGE plpgsql;

-- Создание триггера
CREATE TRIGGER before_delete_movie
    BEFORE DELETE ON movies
    FOR EACH ROW
    EXECUTE FUNCTION prevent_movie_deletion();

Задание со звездочкой - выполняется по желанию

Последовательности (Sequences)

5. Создайте последовательность actor_sequence, которая будет генерировать уникальные значения для новых актеров. Начальное значение должно быть 1000, шаг увеличения — 1.

CREATE SEQUENCE actor_sequence
    START WITH 1000
    INCREMENT BY 1;

6. Добавьте нового актера в таблицу Actor, используя значение из созданной последовательности для поля actor_id.

INSERT INTO actors (actor_id, first_name, last_name, birth_date, nationality)
VALUES (
    nextval('actor_sequence'),
    'Том',
    'Хэнкс',
    '1956-07-09',
    'США'
);

7. Обновите последовательность, чтобы начальное значение было на 10 больше последнего созданного значения. Проверьте изменение.

-- Получаем текущее максимальное значение actor_id
WITH max_actor AS (
    SELECT MAX(actor_id) AS max_id FROM actors
)
-- Обновляем последовательность: стартовое значение = max_id + 10
SELECT setval('actor_sequence', (SELECT max_id + 10 FROM max_actor));

-- Проверяем результат
SELECT currval('actor_sequence') AS current_sequence_value;

Триггеры (Triggers)

8. Создайте триггер, который при обновлении поля return_date в таблице Rental устанавливает текущую дату, если поле NULL, и оставляет значение без изменений, если оно больше текущей даты.

CREATE OR REPLACE FUNCTION update_return_date()
RETURNS TRIGGER AS $$
BEGIN
    -- Если return_date NULL, устанавливаем текущую дату
    IF NEW.return_date IS NULL THEN
        NEW.return_date := CURRENT_DATE;
    -- Если дата в будущем, оставляем без изменений
    ELSIF NEW.return_date > CURRENT_DATE THEN
        -- ничего не делаем
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Создание триггера
CREATE TRIGGER before_update_rental
    BEFORE UPDATE ON rentals
    FOR EACH ROW
    EXECUTE FUNCTION update_return_date();

9. Создайте триггер, который будет записывать информацию о каждом удалении записи из таблицы Customer в отдельную таблицу Customer_Deletion_Log. Запись должна включать ID клиента, дату удаления и email клиента.

-- Создаём таблицу для логов
CREATE TABLE Customer_Deletion_Log (
    log_id SERIAL PRIMARY KEY,
    customer_id INT NOT NULL,
    deletion_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    email VARCHAR(255)
);

-- Функция для триггера
CREATE OR REPLACE FUNCTION log_customer_deletion()
RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO Customer_Deletion_Log (customer_id, email)
    VALUES (OLD.customer_id, OLD.email);
    RETURN OLD;
END;
$$ LANGUAGE plpgsql;

-- Создание триггера
CREATE TRIGGER after_delete_customer
    AFTER DELETE ON customers
    FOR EACH ROW
    EXECUTE FUNCTION log_customer_deletion();

10. Создайте триггер, который после добавления новой записи в таблицу Movie автоматически будет увеличивать количество фильмов данного жанра в таблице Genre_Statistics. Если запись о жанре уже существует, увеличьте счетчик на 1; если не существует, создайте новую запись для этого жанра.

-- Создаём таблицу для статистики
CREATE TABLE Genre_Statistics (
    genre VARCHAR(100) PRIMARY KEY,
    movie_count INT DEFAULT 0
);

-- Функция для триггера
CREATE OR REPLACE FUNCTION update_genre_statistics()
RETURNS TRIGGER AS $$
BEGIN
    -- Если жанр уже есть в таблице, увеличиваем счётчик
    IF EXISTS (SELECT 1 FROM Genre_Statistics WHERE genre = NEW.genre) THEN
        UPDATE Genre_Statistics
        SET movie_count = movie_count + 1
        WHERE genre = NEW.genre;
    ELSE
        -- Если жанра нет, создаём новую запись
        INSERT INTO Genre_Statistics (genre, movie_count)
        VALUES (NEW.genre, 1);
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Создание триггера
CREATE TRIGGER after_insert_movie
    AFTER INSERT ON movies
    FOR EACH ROW
    EXECUTE FUNCTION update_genre_statistics();