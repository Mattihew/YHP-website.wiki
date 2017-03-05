Users:

|user_id|user_name|user_pass|forename|surname|address_id|
|-------|---------|---------|--------|-------|----------|
| String| String  | String  | String | String| String   |

## Products SQL

`CREATE TABLE products (`
    `product_id character(36) NOT NULL,`
    `name character varying(36),`
    `description character varying(200),`
    `type character varying(36),`
    `price character varying(8),`
    `quantity integer,`
    `image_url character varying(36)`
`);`


`ALTER TABLE products OWNER TO "YHPuser";`