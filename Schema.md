Schema
================

```users```
----------------

| column name           |data type | details                   |
|-----------------------|----------|---------------------------|
| ```id```              | integer  | not null, primary key     |
| ```username```        | string   | not null, indexed, unique |
| ```email```           | string   | not null, indexed, unique |
| ```password_digest``` | string   | not null                  |
| ```session_token```   | string   | not null, indexed, unique |
| ```created_at```      | datetime | not null                  |
| ```updated_at```      | datetime | not null                  |

* index on ```username, unique: true```
* index on ```email, unique: true```
* index on ```session_token, unique: true```
* ```has_many :products```
* ```has_many :products_reviewed```
* ```has_one :cart```

```products```
----------------

| column name     | data type    | details                   |
|-----------------|--------------|---------------------------|
| ```id```        | integer      | not null, primary key     |
| ```name```      | string       | not null, indexed         |
| ```price```     | decimal      | not null, indexed         |
| ```quantity```  | integer      | not null                  |
| ```image_url``` | varchar(max) | not null                  |
| ```seller_id``` | id           | not null, indexed, unique |
| ```cart_id```   | integer      | not null, indexed, unique |
| ```created_at```| datetime     | not null                  |
| ```updated_at```| datetime     | not null                  |

* ```seller_id``` references ```users```
* ```cart_id``` references ```cart```
* index on ```[name, price]```
* index on ```price, unique: true```
* ```belongs_to :seller```
* ```belongs_to :cart```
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
| ```buyer_id```   | integer   | not null, indexed, unique |
| ```created_at``` | datetime  | not null                  |
| ```updated_at``` | datetime  | not null                  |


* ```product_id``` references ```products```
* ```buyer_id``` references ```users```
* index on ```[product_id, user_id], unique: true```
* index on ```[title, rating]```
* ```belongs_to :product```
* ```belongs_to :buyer```

```cart```
------------

| column name       | data type | details               |
|-------------------|-----------|-----------------------|
| ```id```          | integer   | not null, primary key |
| ```customer_id``` | string    | indexed, unique       |
| ```created_at```  | datetime  | not null              |
| ```updated_at```  | datetime  | not null              |

* ```customer_id``` references ```users```
* index on ```customer_id, unique: true```
* ```has_many :products```
* ```belongs_to :customer```


