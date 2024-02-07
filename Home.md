## CreateLoadingScreen
Dependencies: dom element id to built in, loading graphics url
Create dom element for graphics
Create dom element for text


## GetCategoryData
Dependencies: api https://dummyjson.com/products/categories
Fetch data from api
When data received, convert to usable format
Send data to receiveCategoryData

## receiveCategoryData
Dependencies: data
Is data usable and as expected
send to BuildNavBar
else
send to ErrorSystem