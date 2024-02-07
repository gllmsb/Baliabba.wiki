## CreateLoadingScreen
   Dependencies: domelement id to build in, add loading graphics (possibly a gif)
   Create domelement for graphics
   Create domelement for text

## GetCategoryData
   Dependencies: API url
   send request to API url
   when data is received, convert data to a readable format
   Send data to receivedCategoryData

## receivedCategoryData
   Dependencies: data
   is data correct
   send data to BuildNavBar

## GetProductData
   Dependencies: API url
   send request to API url
   when data is received, convert data to a readable format
   Send data to ReceivedProductData

## ReceivedProductData
   Dependencies: data
   is data correct?
   Send data to BuildProduct

## RemoveLoadingScreen
   Dependencies: none
   Removes loading screen from the dom element

## CreateError
   Dependencies: none
   Create and display an Error message

## CreateHamburgerMenu
   Dependencies: domelement id to build in
   Create Categories: An array of category objects, each containing "name" and "subcategories"

## CreateProduct
   Dependencies: 
   Creates and displays product information
