https://piekarski-alek-travelbetter.herokuapp.com/search

The search bar uses an API from https://restcountries.eu/ to get its data. A country name is entered into the search bar, and upon clicking search a list of all the countries that match the name show up. It can either be a perfect match where the search term entered is a full name or it can be a partial match where the search term matches a portion of a country's name. The list is simply shown in a table.

Clicking on the name of a country will take you to a details page where the country's name, capital city, region, and population are displayed.

A GET request is used for the API calls.

In order to test the API, type in "Be" in the search bar. This should give you a list of countries such as Belarus, Belgium and Belize as well as Kiribati (Ribaberiki Kiribati).

To check the details page, type in "USA". Clicking on "United States of America" will bring you to a new page. Here you will see that the name is United States of America, the capital city is Washington, DC, the region is the Americas, and the population is 323947000.