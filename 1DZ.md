### 1. Определите, в какой нормальной форме находится данная таблица. Поясните почему вы сделали такой вывод.
Таблица не находится в нормальной форме, т.к. не соблюдается атомарность строк. Данные не разделены по отдельным связанным таблицам.
По колонкам Код_Товара, Название_Товара, Цена_Товара, Количество - через запятую указаны не связанные значения. По колонкам Код_Товара, Название_Товара, Цена_Товара, Количество таблица, вероятно, была денормализована.

### Приведите таблицу к первой нормальной форме (1НФ). Опишите шаги, которые вы предприняли для устранения нарушений 1НФ.

<html lang="en" xml:lang="en" xmlns="http://www.w3.org/1999/xhtml">
<head>

<meta charset="UTF-8" />
<title></title>

<style type="text/css">
.a______ {
mso-style-name:"Обычный";
margin:1.0pt;
margin-top:1.0pt;
margin-bottom:1.0pt;
margin-left:0.0pt;
margin-right:0.0pt;
text-indent:0.0pt;
font-family:"Times New Roman";
font-size:10.0pt;
color:Black;
font-weight:normal;
border:none;
}
h1 {
margin:1.0pt;
margin-top:12.0pt;
margin-bottom:3.0pt;
margin-left:0.0pt;
margin-right:0.0pt;
text-indent:0.0pt;
font-family:"Arial";
font-size:18.0pt;
color:Black;
font-weight:bold;
border:none;
}
h2 {
margin:1.0pt;
margin-top:12.0pt;
margin-bottom:3.0pt;
margin-left:0.0pt;
margin-right:0.0pt;
text-indent:0.0pt;
font-family:"Arial";
font-size:16.0pt;
color:Black;
font-weight:bold;
border:none;
}
h3 {
margin:1.0pt;
margin-top:12.0pt;
margin-bottom:3.0pt;
margin-left:0.0pt;
margin-right:0.0pt;
text-indent:0.0pt;
font-family:"Arial";
font-size:14.0pt;
color:Black;
font-weight:bold;
border:none;
}

.tm5 {
width:643px;
}
.tm6 {
width:643px;
border-spacing:0px;
}
.tm7 {
margin:1.0pt;
margin-top:1.0pt;
margin-bottom:1.0pt;
margin-left:0.0pt;
margin-right:0.0pt;
text-indent:0.0pt;
font-family:"Times New Roman";
font-size:10.0pt;
color:Black;
font-weight:normal;
border:none;
width:643px;
width:643px;
border-spacing:0px;
}
.tm8 {
height:139px;
}
.tm9 {
vertical-align:top;
}
.tm10 {
border:none;
}
.tm11 {
width:7.3%;
}
.tm12 {
vertical-align:top;
border:none;
width:7.3%;
}
.tm13 {
border:solid #D10000 1.0pt;
border-left:none;
border-right:none;
border-bottom:none;
padding-top:1.0pt;
}
.tm14 {
margin-bottom:16.0pt;
}
.tm15 {
margin:1.0pt;
margin-top:1.0pt;
margin-bottom:1.0pt;
margin-left:0.0pt;
margin-right:0.0pt;
text-indent:0.0pt;
font-family:"Times New Roman";
font-size:10.0pt;
color:Black;
font-weight:normal;
border:none;
border:solid #D10000 1.0pt;
border-left:none;
border-right:none;
border-bottom:none;
padding-top:1.0pt;
margin-bottom:16.0pt;
}
.tm16 {
background:White;
color:#1F2328;
font-size:12.0pt;
font-family:"Segoe UI";
}
.tm17 {
width:12.6%;
}
.tm18 {
vertical-align:top;
border:none;
width:12.6%;
}
.tm19 {
width:10%;
}
.tm20 {
vertical-align:top;
border:none;
width:10%;
}
.tm21 {
height:96px;
}
.tm22 {
background:#F6F8FA;
color:#1F2328;
font-size:12.0pt;
font-family:"Segoe UI";
}
.tm23 {
height:118px;
}
.tm24 {
height:75px;
}

</style>
</head>
<body>

Номер_Заказа | Дата_Заказа | Имя_Клиента | Телефон_Клиента | Адрес_Доставки | Код_Товара | Название_Товара | Цена_Товара | Количество | Стоимость_Заказа
-- | -- | -- | -- | -- | -- | -- | -- | -- | --
1 | 01-10-2023 | Иван Иванов | 123-4567 | Ул. Ленина, д. 10 | 101 | Молоко | 50 | 2 | 130
1 | 01-10-2023 | Иван Иванов | 123-4567 | Ул. Ленина, д. 10 | 102 | Хлеб | 30 | 1 | 130
2 | 01-10-2023 | Петр Петров | 987-6543 | Ул. Мира, д. 5 | 103 | Сахар | 40 | 1 | 40
3 | 02-10-2023 | Ольга Орлова | 555-1234 | Ул. Крылова, д. 7 | 104 | Яблоки | 70 | 1 | 320
3 | 02-10-2023 | Ольга Орлова | 555-1234 | Ул. Крылова, д. 7 | 105 | Бананы | 80 | 2 | 320
3 | 02-10-2023 | Ольга Орлова | 555-1234 | Ул. Крылова, д. 7 | 106 | Апельсины | 90 | 1 | 320
4 | 02-10-2023 | Иван Иванов | 123-4567 | Ул. Ленина, д. 10 | 107 | Кофе | 150 | 1 | 150
5 | 03-10-2023 | Анна Антонова | 222-3333 | Ул. Солнечная, д. 3 | 108 | Чай | 60 | 2 | 260
5 | 03-10-2023 | Анна Антонова | 222-3333 | Ул. Солнечная, д. 3 | 109 | Сок | 40 | 3 | 260
6 | 03-10-2023 | Сергей Сергеев | 444-5555 | Ул. Озерная, д. 8 | 101 | Молоко | 50 | 1 | 50
7 | 04-10-2023 | Петр Петров | 987-6543 | Ул. Мира, д. 5 | 110, | Хлеб | 30 | 1 | 150
7 | 04-10-2023 | Петр Петров | 987-6543 | Ул. Мира, д. 5 | 111 | Масло | 120 | 1 | 150
8 | 04-10-2023 | Ольга Орлова | 555-1234 | Ул. Крылова, д. 7 | 112 | Сыр | 200 | 1 | 200
9 | 05-10-2023 | Анна Антонова | 222-3333 | Ул. Солнечная, д. 3 | 113 | Шоколад | 80 | 2 | 360
9 | 05-10-2023 | Анна Антонова | 222-3333 | Ул. Солнечная, д. 3 | 114 | Печенье | 60 | 3 | 360
10 | 05-10-2023 | Сергей Сергеев | 444-5555 | Ул. Озерная, д. 8 | 115 | Йогурт | 70 | 2 | 140


<p class="a______">&#160;</p>
</body>
</html>


### Приведите таблицу ко второй нормальной форме (2НФ). Опишите шаги, которые вы предприняли для устранения нарушений 2НФ.

### Приведите таблицу к третьей нормальной форме (3НФ). Опишите шаги, которые вы предприняли для устранения нарушений 3НФ.

### Нарисуйте ER-диаграмму для полученной нормализованной базы данных, обозначив связи между таблицами.

### Если в вашей нормализованной базе данных присутствуют связи многие-ко-многим, предложите способы их реализации в реляционной базе данных. Опишите, какие дополнительные таблицы или поля для этого нужны.

### Задание 2: Денормализация
### Объясните, в каких случаях может потребоваться денормализация базы данных.

### Предложите один вариант денормализации для вашей нормализованной базы данных, который мог бы повысить производительность запросов или упростить структуру данных. Объясните свой выбор.

