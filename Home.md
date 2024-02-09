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


## GetProductData
    Dependencies: api https://dummyjson.com/products
    Fetch data from api
    When data received, convert to usable format
    Send data to receiveProductData


## receiveProductData
    Dependencies: data
    Is data usable and as expected
    send to BuildProducts
    else
    send to ErrorSystem


## ClearLoadingScreen
    Dependencies: data from receiveCategoryData and receiveProductData is ok
    Remove dom elemnets created by loading screen


## BuildNavBar
    Dependencies: dom element to built in
    Create dom element for text


## BuildProducts
    Dependencies: dom element to built in
    Create dom element for text


## ErrorSystem
    Dependencies: data from receiveCategoryData and receiveProductData is not ok
    Console log error


## displayError
    Dependencies: dom element id to built in
    Create dom element for text

