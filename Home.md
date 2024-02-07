## CreateLoadingScreen
Dependencies: dom element id to built in, loading graphics url
Create dom element for graphics
Create dom element for text

function CreateLoadingScreen (id, url)
let myLoadingGraphics=document.createelement (img)

myLoadingGraphics.scr=url


## GetCategoryData
Dependencies: API, url
Send request to api, url
When received data, connect data to a readable format
Send data to receiveCategoryData

## receiveCategoryData
Dependencies: data
is dataas expected
send data to BuildNavBar
else
send data to errorSystem
