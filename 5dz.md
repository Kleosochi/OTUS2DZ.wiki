1. Напишите запрос, который выводит название фильма и список языков, на которых доступен фильм. Используйте функции работы с JSON для извлечения массива языков из поля additional_info.

SELECT
    title,
    jsonb_array_elements_text(additional_info->'languages') AS language
FROM movies;

<img width="663" height="623" alt="image" src="https://github.com/user-attachments/assets/028dd8c9-5e5f-4dc5-add5-d72c0170fd05" />

2. Напишите запрос, который выводит список фильмов, бюджет которых превышает 100 миллионов долларов. Бюджет хранится в поле additional_info внутри ключа budget.

SELECT title
FROM movies
WHERE (additional_info->>'budget')::numeric > 100000000;

<img width="580" height="529" alt="image" src="https://github.com/user-attachments/assets/e35dfda2-931f-4782-b08f-9f0aa6e5674f" />

3. Напишите запрос, который для каждого клиента создаёт JSON-объект с полями full_name (содержащим полное имя клиента) и contact (содержащим email и номер телефона). Выведите customer_id и созданный JSON-объект.

SELECT
    customer_id,
    jsonb_build_object(
        'full_name', first_name || ' ' || last_name,
        'contact', jsonb_build_object(
            'email', email,
            'phone_number', phone_number
        )
    ) AS customer_info
FROM customers;

<img width="867" height="799" alt="image" src="https://github.com/user-attachments/assets/6b94c585-82fd-4dc8-bf77-c0065b5777ac" />


4. Напишите запрос, который добавляет новый предпочитаемый жанр "Drama" в список preferred_genres для всех клиентов, которые подписаны на рассылку новостей (ключ newsletter имеет значение true).

UPDATE customers
SET preferences = jsonb_set(
    preferences,
    '{preferred_genres}',
    CASE
        WHEN preferences->'preferred_genres' IS NULL THEN '["Drama"]'::jsonb
        ELSE preferences->'preferred_genres' || '["Drama"]'::jsonb
    END
)
WHERE preferences->>'newsletter' = 'true';

<img width="728" height="464" alt="image" src="https://github.com/user-attachments/assets/63fabbfc-524a-4622-aeba-2c2122de8ec9" />

5. Напишите запрос, который вычисляет средний бюджет фильмов по жанрам. Учтите, что жанр хранится в поле genre таблицы Movie, а бюджет внутри JSON-поля additional_info.

SELECT
    genre,
    AVG((additional_info->>'budget')::numeric) AS avg_budget
FROM movies
WHERE additional_info->>'budget' IS NOT NULL
GROUP BY genre;

<img width="585" height="580" alt="image" src="https://github.com/user-attachments/assets/1bcb3ff7-a653-4302-b0fe-a57e3199234c" />


Задание со звездочкой

1. Напишите запрос, который выводит список клиентов, у которых в preferences указан предпочитаемый актёр "Leonardo DiCaprio".

SELECT *
FROM customers
WHERE preferences->'preferred_actors' @> '"Leonardo DiCaprio"'::jsonb;

<img width="1142" height="355" alt="image" src="https://github.com/user-attachments/assets/440e02ab-5dce-4941-9613-b4a1131521d5" />

2. Напишите запрос, который выводит список фильмов, отсортированных по значению кассовых сборов box_office из поля additional_info в порядке убывания.

SELECT title, genre
FROM movies
WHERE additional_info->>'box_office' IS NOT NULL
ORDER BY (additional_info->>'box_office')::numeric DESC;

<img width="560" height="676" alt="image" src="https://github.com/user-attachments/assets/cc9e0e73-04e7-4a89-a2de-3da62234c52a" />

3. Напишите запрос, который выводит название фильма, его жанр и количество наград (awards) из additional_info.

SELECT
    title,
    genre,
    jsonb_array_length(additional_info->'awards') AS award_count
FROM movies
WHERE additional_info->'awards' IS NOT NULL;

<img width="651" height="786" alt="image" src="https://github.com/user-attachments/assets/58bfb3c2-a498-4e2c-ae5f-9ef3447ed27e" />

4. Напишите запрос, который подсчитывает количество фильмов, имеющих более чем одну награду в поле awards внутри additional_info.

SELECT COUNT(*) AS multi_award_movies
FROM movies
WHERE jsonb_array_length(additional_info->'awards') > 1;

<img width="575" height="353" alt="image" src="https://github.com/user-attachments/assets/267bf6ff-2c0f-4266-8c3c-451e88019e04" />

5. Напишите запрос, который удаляет ключ preferred_actors из поля preferences для всех клиентов.

UPDATE customers
SET preferences = preferences #- '{preferred_actors}'::text[];

<img width="634" height="295" alt="image" src="https://github.com/user-attachments/assets/dc764001-6a9f-48b7-8756-960b3ce13707" />

