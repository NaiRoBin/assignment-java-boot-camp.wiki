## Design Shopping Flow and Action

![crshop drawio](https://user-images.githubusercontent.com/64676550/154890249-f436ad58-8fca-4e69-a216-5374712297d0.png)

## Design Restful API List

| Method | Url               |Description       |Sample Valid Request Body|Sample Valid Response Body|
|:------ |:------------------  |:---------------------------------- |:----------------|:-----------------------|
|Get     |/api/hello/{name}    |Find User By Name                   |JSON             |JSON                    |
|Get     |/api/user/{name}     |Find User By Name Json              |JSON             |JSON                    |
|Get     |/api/product/{name}  |Find Product By Name                |JSON             |JSON                    |
|Get     |/api/product         |Find All Product                    |JSON             |JSON                    |
|Post    |/api/basket/{userid} |Find basket from userid             |JSON             |JSON                    |
|Post    |/api/basket/add      |Add Product to basket               |JSON             |JSON                    |
|Post    |/api/basket/delete/{productid}   |Delete Product from basket          |JSON             |JSON                    |
|Post    |/api/basket/checkout/{id}|Checkout basket                     |JSON             |JSON                    |
|Get     |/api/order/{orderid}  |Get Summary Order                     |JSON             |JSON                    |
    
