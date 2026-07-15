Задания:

1. Создайте хранимую процедуру AddNewMovie, которая добавляет новый фильм в таблицу Movie, но только если фильма с таким названием и годом выпуска еще нет в базе данных. Если фильм существует, процедура должна вывести сообщение о наличии дубля.

CREATE OR REPLACE PROCEDURE AddNewMovie(
    p_title VARCHAR(255),
    p_release_year INT,
    p_genre VARCHAR(100),
    p_rating DECIMAL(2,1),
    p_duration INT,
    p_description TEXT,
    p_additional_info JSONB
)
LANGUAGE plpgsql
AS $$
BEGIN
    IF EXISTS (
        SELECT 1 FROM movies
        WHERE title = p_title AND release_year = p_release_year
    ) THEN
        RAISE NOTICE 'Фильм "%" (%") уже существует в базе данных', p_title, p_release_year;
    ELSE
        INSERT INTO movies (title, release_year, genre, rating, duration, description, additional_info)
        VALUES (p_title, p_release_year, p_genre, p_rating, p_duration, p_description, p_additional_info);
        RAISE NOTICE 'Фильм "%" успешно добавлен', p_title;
    END IF;
END;
$$;

2. Создайте хранимую процедуру GetCustomerRentalCount, которая принимает customer_id и возвращает количество фильмов, которые этот клиент арендовал, а также сумму всех аренд (общее количество записей).

CREATE OR REPLACE PROCEDURE GetCustomerRentalCount(
    p_customer_id INT,
    OUT p_rental_count INT,
    OUT p_total_amount DECIMAL(10,2)
)
LANGUAGE plpgsql
AS $$
BEGIN
    SELECT COUNT(*), COUNT(*) * 5.0
    INTO p_rental_count, p_total_amount
    FROM rentals
    WHERE customer_id = p_customer_id;
    IF p_rental_count IS NULL THEN
        p_rental_count := 0;
        p_total_amount := 0.0;
    END IF;
END;
$$;

3. Создайте хранимую процедуру UpdateMovieRating, которая обновляет рейтинг фильма. Процедура должна принимать movie_id и новый рейтинг, но только если новый рейтинг находится в пределах от 0.0 до 10.0. Если рейтинг выходит за эти рамки, выведите сообщение об ошибке.

CREATE OR REPLACE PROCEDURE UpdateMovieRating(
    p_movie_id INT,
    p_new_rating DECIMAL(2,1)
)
LANGUAGE plpgsql
AS $$
BEGIN
    IF p_new_rating < 0.0 OR p_new_rating > 10.0 THEN
        RAISE EXCEPTION 'Ошибка: рейтинг должен быть в диапазоне от 0.0 до 10.0, получено %', p_new_rating;
    END IF;
    UPDATE movies
    SET rating = p_new_rating
    WHERE movie_id = p_movie_id;

    RAISE NOTICE 'Рейтинг фильма ID % обновлён до %', p_movie_id, p_new_rating;
END;
$$;

4. Создайте хранимую процедуру DeleteCustomerWithLog, которая удаляет клиента из таблицы Customer, а информацию об удалении (ID клиента, email, дата удаления) записывает в лог-таблицу Customer_Deletion_Log.

CREATE TABLE IF NOT EXISTS Customer_Deletion_Log (
    log_id SERIAL PRIMARY KEY,
    customer_id INT NOT NULL,
    email VARCHAR(255),
    deletion_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE OR REPLACE PROCEDURE DeleteCustomerWithLog(p_customer_id INT)
LANGUAGE plpgsql
AS $$
DECLARE
    v_email VARCHAR(255);
BEGIN
    SELECT email INTO v_email
    FROM customers
    WHERE customer_id = p_customer_id;
    INSERT INTO Customer_Deletion_Log (customer_id, email)
    VALUES (p_customer_id, v_email);
    DELETE FROM customers
    WHERE customer_id = p_customer_id;
    RAISE NOTICE 'Клиент ID % удалён и записан в лог', p_customer_id;
END;
$$;

5.Создайте хранимую процедуру CalculateRentalRevenue, которая рассчитывает общую выручку от аренды фильмов для указанного клиента. Процедура должна принимать customer_id в качестве параметра, подсчитывать общую сумму аренд на основе фиксированной стоимости аренды каждого фильма (например, 5 долларов за фильм) и выводить результат.

CREATE OR REPLACE PROCEDURE CalculateRentalRevenue(
    p_customer_id INT,
    OUT p_total_revenue DECIMAL(10,2)
)
LANGUAGE plpgsql
AS $$
BEGIN
    SELECT COUNT(*) * 5.0 INTO p_total_revenue
    FROM rentals
    WHERE customer_id = p_customer_id;
    IF p_total_revenue IS NULL THEN
        p_total_revenue := 0.0;
    END IF;
    RAISE NOTICE 'Общая выручка от клиента ID %: $%', p_customer_id, p_total_revenue;
END;
$$;