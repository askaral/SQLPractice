-- Китептердин атын, чыккан жылын, жанрын чыгарыныз.
select name,published_year, genre from book;
-- Авторлордун мамлекеттери уникалдуу чыксын.
select distinct country from author;
-- 2020-2023 жылдардын арасындагы китептер чыксын.
select * from book  b where extract(year from b.published_year) between 1930 and 1940;
-- Детектив китептер жана алардын аттары чыксын.
select name, genre from book where genre = 'DETECTIV';
-- Автордун аты-жону author деген бир колонкага чыксын.
select concat(first_name, ' ', last_name) as author from author;
-- Германия жана Франциядан болгон авторлорду толук аты-жону менен сорттоп чыгарыныз.
select concat(author.first_name, ' ', author.last_name) as full_name, country from author
where country in ('USA','France') order by full_name desc;
-- Романдан башка жана баасы 500 дон кичине болгон китептердин аты, олкосу, чыккан жылы, баасы жанры чыксын..
select name, country, published_year, price, genre from book where genre not in ('ROMANTIC')
and price < 500;
-- Бардык кыз авторлордун биринчи 3 ну чыгарыныз.
select * from author where gender = 'Female' limit 3;
-- Почтасы .com мн буткон, аты 4 тамгадан турган, кыз авторлорду чыгарыныз.
select * from author where gender = 'Female' and email like ('%.com') and length(first_name) = 4;
-- Бардык олколорду жана ар бир олкодо канчадан автор бар экенин
-- чыгаргыла.
select country, count(author) as author from author group by country;
-- Уч автор бар болгон олколорду аты мн сорттоп чыгарыныз.
select country, count(author) from author group by country having count(author) = 3 order by country desc;
-- 11. Ар бир жанрдагы китептердин жалпы суммасын чыгарыныз
select genre, sum(price) as sum from book group by genre order by sum desc;
-- 12. Роман жана Детектив китептеринин эн арзан бааларын чыгарыныз
select genre, min(price) as mim_price from book where genre in ('ROMANTIC','DETECTIV') group by genre;
-- 13.История жана Биографиялык китептердин сандарын чыгарыныз
select genre, count(genre) as total_genre from book group by genre;
-- 14.Китептердин , издательстволордун аттары жана тили чыксын
select b.name, p.name, l.language from book b
    join publisher p on b.publisher_id = p.id
    join language l on b.language_id = l.id;
-- 15.Авторлордун бардык маалыматтары жана издательстволору чыксын,
-- издательство болбосо null чыксын
select a.*, p.name from author a  left join book b on a.id = b.author_id
    left join publisher p on b.publisher_id = p.id;
-- 16.Авторлордун толук аты-жону жана китептери чыксын, китеби жок
-- болсо null чыксын.
select concat(first_name, ' ', last_name) as full_name, b.name from author a
left join book b on a.id = b.author_id;
-- 17.Кайсы тилде канча китеп бар экендиги ылдыйдан ойлдого сорттолуп чыксын.
select l.language, count(b.*) from book b join language l on b.language_id = l.id
group by language order by language desc;
-- 18.Издательствонун аттары жана алардын тапкан акчасынын оточо
-- суммасы тегеректелип чыгарылсын.
select p.name, round(avg(b.price), 2) as sum from publisher p
    join book b on p.id = b.publisher_id group by p.name order by sum desc;
-- 19.2010-2015 жылдардын арасындагы китептер жана автордун аты- фамилиясы чыксын.
select a.first_name, a.last_name, b.name, b.published_year from author a
join book b on a.id = b.author_id
where extract(year from b.published_year) between 1900 and 1935;
-- 20.2010-2015 жылдардын арасындагы китептердин авторлорунун толук
-- аты-жону жана алардын тапкан акчаларынын жалпы суммасы чыксын.
select a.first_name, a.last_name, sum(b.price) as total_sum from author a join book b on a.id = b.author_id
where extract(year from b.published_year) between 1900 and 1990 group by a.first_name, a.last_name;
