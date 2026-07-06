1. Создайте функцию GetMovieDurationInHours, которая принимает movie_id в качестве параметра и возвращает продолжительность фильма в часах (округленную до двух знаков после запятой).

CREATE OR REPLACE FUNCTION GetMovieDurationInHours(movie_id_param INT)
RETURNS DECIMAL(5,2) AS $$
BEGIN
    RETURN ROUND(
        (SELECT duration / 60.0 FROM movies WHERE movie_id = movie_id_param),
        2
    );
END;
$$ LANGUAGE plpgsql;

2. Создайте функцию GetMoviesByDirector, которая принимает имя режиссера в качестве параметра и возвращает таблицу с названием фильма, годом выпуска и жанром для всех фильмов этого режиссера.

CREATE OR REPLACE FUNCTION GetMoviesByDirector(director_name_param VARCHAR)
RETURNS TABLE(title VARCHAR, release_year INT, genre VARCHAR) AS $$
BEGIN
    RETURN QUERY
    SELECT m.title, m.release_year, m.genre
    FROM movies m
    WHERE m.additional_info->>'director' = director_name_param;
END;
$$ LANGUAGE plpgsql;

Задание со звездочкой - выполняется по желанию

3. Создайте функцию CalculateCustomerRentalCost, которая принимает customer_id и возвращает общую стоимость всех аренд этого клиента, основываясь на фиксированной цене аренды одного фильма (например, 5 долларов).

CREATE OR REPLACE FUNCTION CalculateCustomerRentalCost(customer_id_param INT)
RETURNS DECIMAL(10,2) AS $$
DECLARE
    total_cost DECIMAL(10,2) := 0;
    rental_count INT;
BEGIN
    -- Считаем количество аренд для клиента
    SELECT COUNT(*) INTO rental_count
    FROM rentals
    WHERE customer_id = customer_id_param;

    -- Умножаем на фиксированную цену (5 долларов)
    total_cost := rental_count * 5.0;

    RETURN total_cost;
END;
$$ LANGUAGE plpgsql;

4. Создайте функцию GetCustomerStatus, которая принимает customer_id и возвращает статус клиента в зависимости от количества аренд.

Если клиент арендовал более 10 фильмов, вернуть статус 'VIP'.
Если клиент арендовал от 5 до 10 фильмов, вернуть статус 'Regular'.
Если клиент арендовал менее 5 фильмов, вернуть статус 'Newbie'.

CREATE OR REPLACE FUNCTION GetCustomerStatus(customer_id_param INT)
RETURNS VARCHAR AS $$
DECLARE
    rental_count INT;
    customer_status VARCHAR;
BEGIN
    -- Получаем количество аренд для клиента
    SELECT COUNT(*) INTO rental_count
    FROM rentals
    WHERE customer_id = customer_id_param;

    -- Определяем статус на основе количества аренд
    IF rental_count > 10 THEN
        customer_status := 'VIP';
    ELSIF rental_count BETWEEN 5 AND 10 THEN
        customer_status := 'Regular';
    ELSE
        customer_status := 'Newbie';
    END IF;

    RETURN customer_status;
END;
$$ LANGUAGE plpgsql;

5. Создайте функцию GetMostPopularGenre, которая возвращает жанр, по которому арендовали больше всего фильмов. Функция не принимает параметров и возвращает строку с названием самого популярного жанра.

CREATE OR REPLACE FUNCTION GetMostPopularGenre()
RETURNS VARCHAR AS $$
DECLARE
    popular_genre VARCHAR;
BEGIN
    -- Выбираем жанр с максимальным количеством аренд
    SELECT m.genre INTO popular_genre
    FROM rentals r
    JOIN movies m ON r.movie_id = m.movie_id
    GROUP BY m.genre
    ORDER BY COUNT(*) DESC
    LIMIT 1;

    RETURN popular_genre;
END;
$$ LANGUAGE plpgsql;