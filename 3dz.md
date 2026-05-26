1. Запрос, который выводит список фильмов, где рейтинг является NULL, и заменяет NULL на значение 0.
Использовала скрипт sql для создания БД и заполнения её данными из материалов к лекции, заменила свою созданную на 2 уроке БД, чтобы заполнить ее материалами (для ускорения по времени и простоты наполнения). 

//Использовала функцию COALESCE, которая заменяет NULL в поле rating на 0. Условие WHERE rating IS NULL отбирает только записи с отсутствующим рейтингом.

<img width="1038" height="427" alt="image" src="https://github.com/user-attachments/assets/a20e89a4-ffd0-4a7a-b40e-d10393df76f4" />

SELECT
    movie_id,
    title,
    release_year,
    genre,
    COALESCE(rating, 0) AS rating,
    duration,
    description,
    additional_info
FROM movies
WHERE rating IS NULL;

2. Напишите запрос, который выводит название фильма и округленное вверх значение рейтинга до ближайшего целого числа.

//Использовала функцию CEILING, которая округляет число вверх до ближайшего целого.

SELECT
    title,
    CEILING(rating) AS rounded_rating
FROM movies;

<img width="418" height="822" alt="image" src="https://github.com/user-attachments/assets/38b32c2b-372d-422a-b8cc-29a7ffaa44d5" />

3. Выведите список клиентов, которые зарегистрировались в последний месяц.

SELECT *
FROM customers
WHERE registration_date >= CURRENT_DATE - INTERVAL '1 month';

//Формула registration_date >= CURRENT_DATE - INTERVAL '1 month' выбирает всех клиентов, чья дата регистрации попадает в интервал от текущей даты минус 1 месяц до сегодняшнего дня. CURRENT_DATE возвращает текущую дату, INTERVAL '1 month' задаёт период в один месяц.

<img width="891" height="290" alt="image" src="https://github.com/user-attachments/assets/b632668f-5725-46f5-b82f-7dbf227bb833" />

4. Выведите количество дней, в течение которых каждый клиент держал у себя фильм.

//Формула (r.return_date - r.rental_date) вычисляет разницу в днях между датой возврата и датой аренды.
//JOIN соединяет три таблицы: rentals (аренда), customers (клиенты) и movies (фильмы), чтобы получить полные данные.

SELECT
    r.rental_id,
    c.first_name,
    c.last_name,
    m.title,
    r.rental_date,
    r.return_date,
    (r.return_date - r.rental_date) AS days_held
FROM rentals r
JOIN customers c ON r.customer_id = c.customer_id
JOIN movies m ON r.movie_id = m.movie_id;

<img width="928" height="917" alt="image" src="https://github.com/user-attachments/assets/5f0fd369-3181-4fdc-b66e-623a2408a2b7" />

5. Напишите запрос, который выводит название фильма в верхнем регистре.
//Функция UPPER преобразует строку в верхний регистр

SELECT UPPER(title) AS title_upper
FROM movies;

6. Выведите первые 50 символов описания фильма.
//Использовала функцию SUBSTRING, которая извлекает первые 50 символов из поля description. Если описание короче 50 символов, вернётся вся строка

SELECT
    title,
    SUBSTRING(description FROM 1 FOR 50) AS short_description
FROM movies;

<img width="559" height="816" alt="image" src="https://github.com/user-attachments/assets/273134b4-cfa5-45f3-9be0-069460461090" />

7. Напишите запрос, который выводит жанр и общее количество фильмов в каждом жанре.

SELECT
    genre,
    COUNT(*) AS movie_count
FROM movies
GROUP BY genre
ORDER BY movie_count DESC;

//COUNT(*) подсчитывает количество фильмов в каждой группе;
//GROUP BY genre группирует записи по жанрам;
//ORDER BY movie_count DESC сортирует результаты по убыванию количества фильмов.

<img width="374" height="529" alt="image" src="https://github.com/user-attachments/assets/794d15a7-2120-469f-96cb-8b138d6625e7" />

8. Напишите запрос, который выводит название фильма, его рейтинг и место в рейтинге по убыванию рейтинга.

SELECT
    title,
    rating,
    RANK() OVER (ORDER BY rating DESC) AS rating_rank
FROM movies
WHERE rating IS NOT NULL;

//RANK() — оконная функция, присваивающая ранг каждой строке;
//OVER (ORDER BY rating DESC) задаёт порядок сортировки по убыванию рейтинга;
//условие WHERE rating IS NOT NULL исключает фильмы без рейтинга.

<img width="504" height="873" alt="image" src="https://github.com/user-attachments/assets/1890d8e8-bbef-4757-be4c-9b6f32772609" />

9. Напишите запрос, который выводит название фильма, его рейтинг и рейтинг предыдущего фильма в списке по убыванию рейтинга.

SELECT
    title,
    rating,
    LAG(rating) OVER (ORDER BY rating DESC) AS previous_rating
FROM movies
ORDER BY rating DESC;

//LAG(rating) возвращает значение рейтинга из предыдущей строки в окне;
//OVER (ORDER BY rating DESC) сортировка;
//ORDER BY rating DESC вывод результатов.

<img width="563" height="850" alt="image" src="https://github.com/user-attachments/assets/45e9b325-1ca3-4013-b81e-cc6ab886f0e8" />

//для фильма с самым высоким рейтингом previous_rating будет NULL (нет предыдущего);

10. Напишите запрос, который для каждого жанра выводит средний рейтинг фильмов в этом жанре, округленный до двух знаков после запятой.

SELECT
    genre,
    ROUND(AVG(rating), 2) AS avg_rating
FROM movies
WHERE rating IS NOT NULL
GROUP BY genre
ORDER BY avg_rating DESC;

//AVG(rating) среднее арифметическое рейтинга для каждого жанра;
//ROUND округляет результат до двух знаков после запятой;
//WHERE rating IS NOT NULL исключает фильмы без рейтинга;
//GROUP BY genre группирует данные по жанрам;
//ORDER BY avg_rating DESC сортировка убыванию среднего рейтинга.

<img width="443" height="809" alt="image" src="https://github.com/user-attachments/assets/6b19393d-8791-45a7-9a86-7c86b622bfeb" />
