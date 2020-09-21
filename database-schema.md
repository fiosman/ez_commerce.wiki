## ```users```

| column name      | data type | constraints   |
| :---        |    :----:   |          ---: |
| ```id```   | integer      | not null, primary key |
| ```username```   | string        | not null, indexed, unique      |
| ```password_digest```   | string        | not null      |
| ```session_token```   | string        | not null, indexed, unique      |
| ```role_id```   | integer        | not null, indexed, unique, *default: 1     |
| ```created_at``` | datetime        | not null     |
| ```updated_at``` | datetime        | not null      |

* Refers to a user with no administrative permissions. 

## ```roles```

| column name      | data type | constraints   |
| :---        |    :----:   |          ---: |
| ```id```   | integer      | not null, primary key |
| ```role```   | string        | not null, indexed, unique      |
| ```created_at``` | datetime        | not null     |
| ```updated_at``` | datetime        | not null      |

## `products` 

| column name      | data type | constraints   |
| :---        |    :----:   |          ---: |
| ```id```   | integer      | not null, primary key |
| ```category_id```   | integer      | not null, foreign key |
| ```body```   | text      | not null      |
| ```price```   | decimal     | not null      |
| ```created_at``` | datetime        | not null     |
| ```updated_at``` | datetime        | not null      |

## `order` 

| column name      | data type | constraints   |
| :---        |    :----:   |          ---: |
| ```id```   | integer      | not null, primary key |
| ```user_id```   | integer       | not null, foreign key      |
| ```product_id```   | integer      | not null, foreign key      |
| ```created_at``` | datetime        | not null     |
| ```updated_at``` | datetime        | not null      |

## `reviews` 

| column name      | data type | constraints   |
| :---        |    :----:   |          ---: |
| ```id```   | integer      | not null, primary key |
| ```body```   | text       | not null, foreign key      |
| ```user_id```   | integer      | not null, foreign key      |
| ```product_id```   | integer      | not null, foreign key      |
| ```rating```   | integer       | not null, default: 1     |
| ```created_at``` | datetime        | not null     |
| ```updated_at``` | datetime        | not null      |

## `categories` 

| column name      | data type | constraints   |
| :---        |    :----:   |          ---: |
| ```id```   | integer      | not null, primary key |
| ```tagging```   | string     | not null      |
| ```created_at``` | datetime        | not null     |
| ```updated_at``` | datetime        | not null      |

## `categories_products`

| column name      | data type | constraints   |
| :---        |    :----:   |          ---: |
| ```id```   | integer      | not null, primary key |
| ```category_id```   | integer       | not null, foreign key      |
| ```product_id```   | integer      | not null, foreign key      |
| ```created_at``` | datetime        | not null     |
| ```updated_at``` | datetime        | not null      |

## `cart` 

| column name      | data type | constraints   |
| :---        |    :----:   |          ---: |
| ```id```   | integer      | not null, primary key |
| ```created_at``` | datetime        | not null     |
| ```updated_at``` | datetime        | not null      |

## `cart_items` 

| column name      | data type | constraints   |
| :---        |    :----:   |          ---: |
| ```id```   | integer      | not null, primary key |
| ```quantity```   | integer       | not null    |
| ```cart_id```   | integer      | not null, foreign key      |
| ```product_id```   | integer      | not null, foreign key      |
| ```created_at``` | datetime        | not null     |
| ```updated_at``` | datetime        | not null      |