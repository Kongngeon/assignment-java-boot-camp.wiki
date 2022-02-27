| Method | Url | Description | Sample Valid Request Body | Sample Valid Response Body |
| ------ | ------ | ------ | ------ | ------ |
| GET | /products?title={product_title} | List Products by filter |  | [JSON](https://github.com/Kongngeon/assignment-java-boot-camp/blob/main/api-response/products.txt) |
| GET | /product/:id | get product information by product id |  | [JSON](https://github.com/Kongngeon/assignment-java-boot-camp/blob/main/api-response/product_info.txt) |
| POST | /cart | add product to card | [JSON](#) | [JSON](#) |
| GET | /cart/products/:user_id | List Products in cart |  | [JSON](#) |
| POST | /shipping | add shipping address and payment method | [JSON](#) | [JSON](#) |
| GET | /bill/:order_id | get pay slip by order id |  | [JSON](#) |