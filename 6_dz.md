1. Напишите запрос, который выводит названия всех достопримечательностей и их координаты (широту и долготу). Используйте функцию ST_X() для извлечения долготы и ST_Y() для широты из поля location.

SELECT
    name,
    ST_X(location) AS longitude,
    ST_Y(location) AS latitude
FROM landmarks;

2. Напишите запрос, который выводит все маршруты, начинающиеся в радиусе 5 км от точки с координатами 48.8566, 2.3522 (центр Парижа). Используйте функцию ST_DWithin() для фильтрации маршрутов по расстоянию.

SELECT *
FROM routes
WHERE ST_DWithin(
    start_location::geography,
    ST_SetSRID(ST_MakePoint(2.3522, 48.8566), 4326)::geography,
    5000
);

3. Напишите запрос, который выводит названия достопримечательностей, полностью находящихся внутри границ территории Лувра. Координаты полигона Лувра уже записаны в таблице landmarks в поле boundary.

SELECT l1.name
FROM landmarks l1, landmarks l2
WHERE l2.name = 'Лувр'
  AND ST_Within(l1.location, l2.boundary);

4. Напишите запрос, который добавляет новую достопримечательность ""Музей Луи Виттона"" с координатами (48.864716, 2.349014) в таблицу landmarks. Укажите её местоположение как геометрию типа POINT.

INSERT INTO landmarks (name, location)
VALUES (
    'Музей Луи Виттона',
    ST_SetSRID(ST_MakePoint(2.349014, 48.864716), 4326)
);

5. Напишите запрос, который выводит длину маршрута, соединяющего Эйфелеву башню и Лувр. Для этого используйте функцию ST_Length() для поля route в таблице routes.

SELECT ST_Length(route) AS route_length
FROM routes r
JOIN landmarks l1 ON r.start_location = l1.location
JOIN landmarks l2 ON r.end_location = l2.location
WHERE l1.name = 'Эйфелева башня'
  AND l2.name = 'Лувр';

6. Напишите запрос, который выводит все маршруты, пересекающие радиус 2 км от точки с координатами (48.8588443, 2.2943506) (Эйфелева башня). Используйте функцию ST_Intersects() для определения пересечений.

SELECT *
FROM routes
WHERE ST_Intersects(
    route,
    ST_Buffer(
        ST_SetSRID(ST_MakePoint(2.2943506, 48.8588443), 4326),
        2000
    )
);

7. Напишите запрос, который добавляет границы для новой достопримечательности ""Парк Монсо"" (координаты по углам полигона: (48.8792, 2.3086), (48.8794, 2.3086), (48.8794, 2.3090), (48.8792, 2.3090)). Убедитесь, что границы правильно заносятся в поле boundary таблицы landmarks.

INSERT INTO landmarks (name, boundary)
VALUES (
    'Парк Монсо',
    ST_SetSRID(
        ST_MakePolygon(
            ST_MakeLine(ARRAY[
                ST_MakePoint(2.3086, 48.8792),
                ST_MakePoint(2.3086, 48.8794),
                ST_MakePoint(2.3090, 48.8794),
                ST_MakePoint(2.3090, 48.8792),
                ST_MakePoint(2.3086, 48.8792)  
            ])
        ),
        4326
    )
);

8. Напишите запрос, который выводит все маршруты между достопримечательностями, находящимися в пределах города Париж (границы города заданы как полигон). Координаты полигона предоставлены.

WITH paris_boundary AS (
    SELECT ST_SetSRID(ST_MakePolygon(ST_MakeLine(ARRAY[
        -- замените на реальные координаты углов полигона Парижа
        ST_MakePoint(долгота1, широта1),
        ST_MakePoint(долгота2, широта2),
        ST_MakePoint(долгота3, широта3),
        ST_MakePoint(долгота4, широта4),
        ST_MakePoint(долгота1, широта1)
    ])), 4326) AS geom
)
SELECT r.*
FROM routes r, paris_boundary pb
WHERE ST_Within(r.route, pb.geom);

9. Напишите запрос, который выводит топ-3 самых длинных маршрута между достопримечательностями. Используйте функцию ST_Length() и сортировку по убыванию длины маршрута.

SELECT r.id, ST_Length(r.route) AS length
FROM routes r
ORDER BY length DESC
LIMIT 3;

10. Напишите запрос, который выводит названия всех достопримечательностей, находящихся в пределах 10 км от центра Парижа (координаты 48.8566, 2.3522). Используйте функцию ST_Distance() для измерения расстояний.

SELECT name,
       ST_Distance(
           location::geography,
           ST_SetSRID(ST_MakePoint(2.3522, 48.8566), 4326)::geography
       ) AS distance
FROM landmarks
WHERE ST_Distance(
          location::geography,
          ST_SetSRID(ST_MakePoint(2.3522, 48.8566), 4326)::geography
      ) <= 10000;
