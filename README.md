# Dimas

Команды для создания таблиц:
```
create table customer (
    id serial primary key,
    name varchar(255),
    phone varchar(30),
    email varchar(255)
);

create table product (
    id serial primary key,
    name varchar(255),
    description text,
    price integer
);

create table product_photo (
    id serial primary key,
    url varchar(255),
    product_id integer references product(id)
);

create table cart (
    customer_id integer references customer(id),
    id serial primary key
);

create table cart_product (
    cart_id integer references cart(id),
    product_id integer references product(id)
);
```