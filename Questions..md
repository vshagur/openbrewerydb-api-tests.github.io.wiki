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

### Questions on api business logic.

1. Why sorting does not work correctly when passing the "+" key? For instance:

```
https://api.openbrewerydb.org/breweries?by_type=planning&sort=+name
```

returns the names of the breweries in this order -

```
['Whistleing Springs Brewing Company / Dark Hills Brewery',
 'Brewery in Planning - Los Angeles',
 'Brewery in Planning - San Diego',
 "Devil's Potion Brewing Company LLC",
 'Border X',
 'Dodgeton Creek Brewing Co.',
 'The Porch Brewing',
 'Brewery In Planning- Mission Viejo',
 'Double Peak Brewing Company',
 'Falls Canyon Brewing Co.',
 'Altered Code Brewing',
 'Hello Brew Co.',
 'Brewery In Planning - CO',
 'Iron Mule Brewery',
 'Avant Garde Beer',
 'Brewery in Planning - Commerce City',
 'LUKI Brewery',
 'The Barn Brewery',
 'Blackrock Beer Co',
 'Tox Brewing Company']
```

2. Why does the default sort (unsigned before the key value) return correctly sorted data, but this case is not described in the documentation? You can completely abandon the key "+". Leave only two options “-” and unsigned and make changes to the documentation. Fewer options - less confusion.

3. Why are empty values taken into account when sorting? For example, the request:

```
https://api.openbrewerydb.org/breweries?by_type=large&sort=-latitude
```

returns data in which all values in the "latitude" field are empty (if you change the sign, the data appears).

4. Why does sorting not work in a natural way for the client? [Details.] (Https://github.com/chrisjm/openbrewerydb-rails-api/issues/43) I can assume that the api operation logic is such, first we sort all the data in the database by the field given in the request, then select 20. If so, then the sorting operation is not efficient. 20 items sorted faster than 8,000 sorted each time.

5. Why does the server return a stub page for invalid requests by id? This behavior is also observed with the transmission of %20 (space). The client will not be sure of the results of such a request, because it is not clear how to determine the result of the request or "stub". An ideal message would be that the request was not valid, or at least an empty list.

6. Why not filter by the number of elements on the page with the query parameter, the same as in the case of sorting? In the current implementation, only the same data is issued only with a limit on the number of elements (again, a “stub” with only the maximum allowable size of 50 elements). I can’t understand why this functionality was made then.

7. Why is elasticsearch used for search? Request:

```
https://api.openbrewerydb.org/breweries/search?query=diving
```

will return 20 elements and only one of them has matches.

This is especially true for filtering queries. After all, we, as a rule, know exactly the value of the filter by which we filter. After all, another api functionality is used for search - search and completion. Another nuance:

```
https://api.openbrewerydb.org/breweries?by_city=york
```

will return me a lot of data about the breweries in New York, and I was looking for exactly York. Therefore, I want exact matches to be displayed first (what to do, I'm a meticulous client :))


### Questions about test data content and test support.

1. How often do I need to update the results of test data (according to a schedule or notification by mail) so that you always have the latest data? Or will you test api yourself?

2. Does reading error messages in reports not cause problems? May need to add details?

3. Why does the server respond correctly when changing the request format?

4. There is a table on the test results page. Take a look. Can add more columns? If so, which ones?

5. What test cases would you like to see more?


### Questions on the documentation for api.


1. Why are there no comments about limiting the number of elements in the answer?

2. Why are there no comments about the features of sorting?

3. Why there are no comments, is it possible to use sorting in search queries?



P.S. Other questions have not yet been formulated and they mainly relate to test data and API requirements.
