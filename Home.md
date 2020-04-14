While working on tests and analyzing test results, I had questions. I would like to share them with you. I decided to collect them all in one place. Part of the above has already been mentioned in the comments and error messages. I think they will be useful to you for further work on the project.

### Questions format response and data storage.

1. Why are the values ​​of the "longitude" and "latitude" fields in the server response of the type string? Why not make a float right away? Make these fields similar to the "id" field in which int is returned immediately. I suspect that in the database they also have a data type - string, sorting of such fields will take place in lexicographic order, which leads to errors in the output.
2. Why do many values ​​of the "postal_code" field have a short record with a minus sign at the end? For example: "13440-" for a record with 'id': 4676. What is the use of such a record? (there is even a letter index 'TBD' for 'id': 4631)
3. Why are the values ​​of the "website_url" field not lowercase? For example: "http://Www.truesymmetry.beer",
4. Why are null values ​​for some fields set to null, and for some it is an empty string? Why not make uniform requirements for field values ​​in which data is not set? Example:

```
{"id":275, "name":"32 North Brewing Co", "brewery_type":"micro", "street":"8655 Production Ave Ste A", "city":"San Diego", "state":"California", "postal_code":"92121-2258", "country":"United States", "longitude":null, "latitude":null, "phone":"", "website_url":"", "updated_at":"2018-08-11T21:35:52.946Z", "tag_list":[]}
```

5. Why is it the District of Columbia among state names, although the list of states is known and unchanged?
6. Why are the values ​​not capitalized for the "city" field? For example: "middleburg hts", "salt lake city", "del Mar" (there is also "index", "S Portland" - ???).
7. Why can the values ​​of the "name" field contain the characters "#" and "/"? For example: "Granite City Food & Brewery (# 10)." This adds problems with search and sorting (on the client side, there may be no conversion of the url encoding string for the "#" character, and a direct search will not produce results). Why not replace the symbol "#" with the word "branch" (or another suitable meaning) in cases where the names have a digital or territorial suffix?
Such a standard will make it possible to have one more plus, by searching for the word "branch" it will be possible to get the names of breweries that have several branches.
8. Why do some values ​​of the "phone" field have a number of digits not equal to the standard 9-10?

Вопросы бизнес-логики апи.
1. Почему сортировка работает не верно при передаче ключа "+"? Например:
2. Почему значения полей "id", "latitude" и "longitude" сортируются не как числа, а как строки. Например:
3  Почему данные изменяются при добавлении ключа сортировки? Например:

2. поиск
3. фильтрация - 
4. Почему при не валидных запросах по id сервер возвращает страницу "заглушку"? Такое поведение наблюдается и при передаче %20 (пробел). Клиент не будет уверен в результатах такого запроса, ведь не понятно, как определить получен результат запроса или "заглушка". Идеальным было бы сообщение о не валидности запроса, или  хотя бы пустой список.
5. Почему не сделать фильтрацию по количеству элементов на странице параметром запроса, таким же как в случае с сортировкой. В текущей реализации выдаются только одни и те же данные (опять "заглушка") только с ограничением количества элементов. Не могу понять для чего сделан этот функционал тогда.


Вопросы содержания тестовых данных и поддержки тестов.
1. как часто проводить обновления результатов тестовых данных (по расписанию или уведомлению на почту)?
2. Чтение сообщений об ошибках в отчетах не вызывает проблем? Может нужно добавить подробностей?
3. как обрабатывать случай ...

Вопросы документации к апи.
1.нет про ограничения количества элементов 
2.нет про принцип сортировки
3.


