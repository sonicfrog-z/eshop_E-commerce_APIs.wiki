Welcome to the eshop wiki!

**Show API Root**
----

  Returns json data about a list of api.

* **URL**

  http://127.0.0.1:8000/eshop/

* **Method:**

  `GET`

* **URL Params**

  * **Optional:**

    `format=[json/api]`

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 

    ```json
    {
        "product_list": "http://127.0.0.1:8000/eshop/product_list/?format=api",
        "product_list_by_category": "http://127.0.0.1:8000/eshop/product_list_by_category/?format=api",
        "product_list_by_category_manufacturer": "http://127.0.0.1:8000/eshop/product_list_by_category_manufacturer/?format=api",
        "user_info": "http://127.0.0.1:8000/eshop/user_info/?format=api",
        "category_list": "http://127.0.0.1:8000/eshop/category_list/?format=api",
        "manufacturer_list": "http://127.0.0.1:8000/eshop/manufacturer_list/?format=api"
    }
    ```

* **Sample Call:**

  http://127.0.0.1:8000/eshop/?format=json

Oauth Log In
----

* **URL**

  http://127.0.0.1:8000/login/twitter/

  http://127.0.0.1:8000/login/github/



Log In
----

* **URL**

  http://127.0.0.1:8000/api-auth/login/



Show User Info
----

  Returns json data about a Users to an authorized user.

* **URL**

  http://127.0.0.1:8000/eshop/user_info/

* **Method:**

  `GET`

* **URL Params**

  * **Optional:**

    `format=[json/api]`

    `page=[int]`

  

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 

    ```json
    {
        "count": 15,
        "next": "http://127.0.0.1:8000/eshop/product_list/?format=api&limit=5&offset=5",
        "previous": null,
        "results": [
            {
                "id": 1,
                "model": "HP Pavilion Gaming Desktop 690-0073w",
                "price": "669.00",
                "sold": 0,
                "category": [
                    4,
                    9
                ],
                "manufacturer": 2
            },
            {
                "id": 2,
                "model": "ASUS TUF Gaming FX505DT-WB72",
                "price": "749.99",
                "sold": 0,
                "category": [
                    1,
                    8,
                    9
                ],
                "manufacturer": 6
            },
    }
    ```

* **Sample Call:**

  http://127.0.0.1:8000/eshop/user_info/?page=1





Show Product List
----

  Returns json data about a list of products.

* **URL**

  http://127.0.0.1:8000/eshop/product_list/

* **Method:**

  `GET`

* **URL Params**

  * **Optional:**

    `format=[json/api]`

    `limit=[int]`

    `offset=[int]`

  

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 

    ```json
    {
        "count": 15,
        "next": "http://127.0.0.1:8000/eshop/product_list/?format=api&limit=5&offset=5",
        "previous": null,
        "results": [
            {
                "id": 1,
                "model": "HP Pavilion Gaming Desktop 690-0073w",
                "price": "669.00",
                "sold": 0,
                "category": [
                    4,
                    9
                ],
                "manufacturer": 2
            },
            {
                "id": 2,
                "model": "ASUS TUF Gaming FX505DT-WB72",
                "price": "749.99",
                "sold": 0,
                "category": [
                    1,
                    8,
                    9
                ],
                "manufacturer": 6
            },
    }
    ```

* **Sample Call:**

  http://127.0.0.1:8000/eshop/product_list/?format=json&limit=5&offset=2



Show Product List By Category
----

  Returns json data about a list of products by category.

* **URL**

  http://127.0.0.1:8000/eshop/product_list_by_category/

* **Method:**

  `GET`

* **URL Params**

  * **Required**:

    `category=[int]`

  * **Optional:**

    `format=[json/api]`

    `page=[int]`

  

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 

    ```json
    {
        "count": 4,
        "next": null,
        "previous": null,
        "results": [
            {
                "id": 2,
                "model": "ASUS TUF Gaming FX505DT-WB72",
                "price": "749.99",
                "sold": 0,
                "category": [
                    1,
                    8,
                    9
                ],
                "manufacturer": 6
            },
            {
                "id": 6,
                "model": "Apple - MacBook Pro - 13\" MUHN2LL/A",
                "price": "1299.99",
                "sold": 0,
                "category": [
                    1
                ],
                "manufacturer": 3
            },
    }
    ```

* **Sample Call:**

  http://127.0.0.1:8000/eshop/product_list_by_category/?category=1



Show Product List By Category & Manufacturer
----

  Returns json data about a list of products by category and manufacturer.

* **URL**

  http://127.0.0.1:8000/eshop/product_list_by_category_manufacturer/

* **Method:**

  `GET`

* **URL Params**

  * **Required**:

    `category=[int]`

    `manufacturer=[int]`

  * **Optional:**

    `format=[json/api]`

    `page=[int]`

  

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 

    ```json
    {
        "count": 4,
        "next": null,
        "previous": null,
        "results": [
            {
                "id": 2,
                "model": "ASUS TUF Gaming FX505DT-WB72",
                "price": "749.99",
                "sold": 0,
                "category": [
                    1,
                    8,
                    9
                ],
                "manufacturer": 6
            },
            {
                "id": 6,
                "model": "Apple - MacBook Pro - 13\" MUHN2LL/A",
                "price": "1299.99",
                "sold": 0,
                "category": [
                    1
                ],
                "manufacturer": 3
            },
    }
    ```

* **Sample Call:**

  http://127.0.0.1:8000/eshop/product_list_by_category/?category=1

Show Product Detail
----

  Returns json data about a list of products.

* **URL**

  http://127.0.0.1:8000/eshop/product_retrieve/1/

* **Method:**

  `GET`

* **URL Params**

  * **Optional:**

    `format=[json/api]`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 

    ```json
    {
        "id": 4,
        "model": "Apple - 21.5\" iMac® MRT32LL/A",
        "image": null,
        "price": "1099.99",
        "sold": 0,
        "category": {
            "name": null
        },
        "manufacturer": {
            "id": 3,
            "name": "Apple"
        },
        "description": "Apple - 21.5\" iMac® with Retina 4K display (Latest Model) - Intel Core i3 (3.6GHz) - 8GB Memory - 1TB Hard Drive - Silver",
        "created": "2020-03-28T02:46:12.255413Z",
        "updated": "2020-03-29T01:32:57.831700Z"
    }
    ```

* **Sample Call:**

  http://127.0.0.1:8000/eshop/product_retrieve/1/?format=json



Show Category List
----

  Returns json data about a list of categories.

* **URL**

  http://127.0.0.1:8000/eshop/category_list/

* **Method:**

  `GET`

* **URL Params**

  * **Optional:**

    `format=[json/api]`

    `page=[int]`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 

    ```json
    {
        "count": 9,
        "next": "http://127.0.0.1:8000/eshop/category_list/?page=2",
        "previous": null,
        "results": [
            {
                "id": 1,
                "name": "laptop"
            },
            {
                "id": 2,
                "name": "tablet"
            },
            {
                "id": 3,
                "name": "all-in-one"
            },
            {
                "id": 4,
                "name": "desktop"
            },
            {
                "id": 5,
                "name": "server"
            }
        ]
    }
    ```

* **Sample Call:**

  http://127.0.0.1:8000/eshop/category_list/?page=2



Show Manufacturer List
----

  Returns json data about a list of manufacturers.

* **URL**

  http://127.0.0.1:8000/eshop/manufacturer_list/

* **Method:**

  `GET`

* **URL Params**

  * **Optional:**

    `format=[json/api]`

    `page=[int]`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 

    ```json
    {
        "count": 6,
        "next": "http://127.0.0.1:8000/eshop/manufacturer_list/?page=2",
        "previous": null,
        "results": [
            {
                "id": 1,
                "name": "Dell",
                "description": "Dell"
            },
            {
                "id": 2,
                "name": "HP",
                "description": "HP"
            },
            {
                "id": 3,
                "name": "Apple",
                "description": "Apple"
            },
            {
                "id": 4,
                "name": "Lenovo",
                "description": "Lenovo"
            },
            {
                "id": 5,
                "name": "Acer",
                "description": "Acer"
            }
        ]
    }
    ```

* **Sample Call:**

  http://127.0.0.1:8000/eshop/manufacturer_list/?page=1