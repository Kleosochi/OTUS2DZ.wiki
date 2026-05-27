Задание 1
Список фильмов с именами и фамилиями актёров, отсортированный по названию фильма и фамилии актёра:
SELECT
    m.title,
    a.first_name AS actor_first_name,
    a.last_name AS actor_last_name
FROM movies m
JOIN movie_actors ma ON m.movie_id = ma.movie_id
JOIN actors a ON ma.actor_id = a.actor_id
ORDER BY m.title, a.last_name;

<img width="614" height="940" alt="image" src="https://github.com/user-attachments/assets/ef0b6576-0cb9-49a7-a352-31f3e10b4b60" />

Задание 2
Список клиентов с датой последней аренды (или NULL, если аренды не было):

SELECT
    c.customer_id,
    c.first_name,
    c.last_name,
    MAX(r.rental_date) AS last_rental_date
FROM customers c
LEFT JOIN rentals r ON c.customer_id = r.customer_id
GROUP BY c.customer_id, c.first_name, c.last_name
ORDER BY c.customer_id;

<img width="586" height="851" alt="image" src="https://github.com/user-attachments/assets/d3e0fe0c-7a7d-4b68-a555-c731e6e07448" />

Задание 3
Фильмы с продолжительностью больше средней:
SELECT
    title,
    duration
FROM movies
WHERE duration > (SELECT AVG(duration) FROM movies)
ORDER BY duration DESC;

<img width="515" height="714" alt="image" src="https://github.com/user-attachments/assets/2e54763b-b8b1-4590-b56d-9fc40b4c53b0" />

Задание со звёздочкой (CTE)
Количество аренд для каждого жанра, отсортированное по убыванию:

WITH genre_rentals AS (
    SELECT
        m.genre,
        COUNT(r.rental_id) AS rental_count
    FROM movies m
    JOIN rentals r ON m.movie_id = r.movie_id
    GROUP BY m.genre
)
SELECT
    genre,
    rental_count
FROM genre_rentals
ORDER BY rental_count DESC;

<img width="587" height="749" alt="image" src="https://github.com/user-attachments/assets/6a329e7a-e82e-40d6-981d-f0df3dc8b841" />


Дополнительное задание
Список уникальных имён актёров и клиентов с указанием типа лица:

SELECT DISTINCT
    first_name,
    'Актёр' AS person_type
FROM actors

UNION ALL

SELECT DISTINCT
    first_name,
    'Клиент' AS person_type
FROM customers

ORDER BY first_name, person_type;

<img width="474" height="868" alt="image" src="https://github.com/user-attachments/assets/68713908-7eac-42b5-be4f-75b5d45b79f1" />

