# This page is for designers who want to create a new BasePage
First, read the [BasePage section of the developer page](https://github.com/saltyJeff/kangrat/wiki/Developers#basepagehtml)

You will need to include all the special comments for Kangrat to work

## Extra info

* The page must also include a way to create an Ajax request (I used the nanoajax library),
as well as parsing the query string to get the `KangratData` parameter.
* Each inserted component will be surrounded by a `<div class="kangratelement">[actual element]</div>`
for group styling of the components
* **No index.html page is created, so for a production site it is recommended you make your own**