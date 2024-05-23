Schema
================

```users```
----------------

| column name           |data type | details                   |
|-----------------------|----------|---------------------------|
| ```id```              | integer  | not null, primary key     |
| ```email```           | string   | not null, indexed, unique |
| ```password_digest``` | string   | not null                  |
| ```session_token```   | string   | not null, indexed, unique |
| ```created_at```      | datetime | not null                  |
| ```updated_at```      | datetime | not null                  |

* index on ```email, unique: true```
* index on ```session_token, unique: true```
* ```has_many :products```
* ```has_many :products_reviewed```
* ```has_many :cart_items```

```products```
----------------

| column name     | data type    | details                   |
|-----------------|--------------|---------------------------|
| ```id```        | integer      | not null, primary key     |
| ```name```      | string       | not null, indexed         |
| ```price```     | decimal      | not null, indexed         |
| ``description`` | text         | not null                  |
| ```seller_id``` | id           | not null, indexed, unique |
| ```created_at```| datetime     | not null                  |
| ```updated_at```| datetime     | not null                  |

* ```seller_id``` references ```users```
* index on ```[name, price]```
* index on ```price, unique: true```
* ```belongs_to :seller```
* ```has_many :reviews```

```reviews```
----------------

| column name      | data type | details                   |
|------------------|-----------|---------------------------|
| ```id```         | integer   | not null, primary key     |
| ```title```      | string    | not null, indexed         |
| ```body```       | text      | not null                  |
| ```rating```     | integer   | not null, indexed         |
| ```product_id``` | integer   | not null, indexed, unique |
| ```user_id```    | integer   | not null, indexed, unique |
| ```created_at``` | datetime  | not null                  |
| ```updated_at``` | datetime  | not null                  |


* ```product_id``` references ```products```
* ```buyer_id``` references ```users```
* index on ```[product_id, user_id], unique: true```
* index on ```[title, rating]```
* ```belongs_to :product```
* ```belongs_to :buyer```

```cart_items```
------------

| column name       | data type | details               |
|-------------------|-----------|-----------------------|
| ```id```          | integer   | not null, primary key |
| ```customer_id``` | string    | indexed, unique       |
| ```product_id```  | string    | indexed, unique       |
| ```quantity```    | integer   | not null              |
| ```created_at```  | datetime  | not null              |
| ```updated_at```  | datetime  | not null              |

* ```customer_id``` references ```users```
* ```product_id``` references ```products```
* index on ```customer_id, unique: true```
* index on ```customer_id, unique: true```
* ```has_many :products```
* ```belongs_to :customer```


