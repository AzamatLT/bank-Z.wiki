-- Для clients
CREATE TABLE clients (
    id BIGSERIAL PRIMARY KEY,
    inn VARCHAR(255) NOT NULL UNIQUE,
    last_name VARCHAR(255) NOT NULL,
    first_name VARCHAR(255) NOT NULL,
    middle_name VARCHAR(255)
);

-- Для client_history
CREATE TABLE client_history (
    id BIGSERIAL PRIMARY KEY,
    last_name VARCHAR(255) NOT NULL,
    first_name VARCHAR(255) NOT NULL,
    middle_name VARCHAR(255),
    branch_code VARCHAR(255) NOT NULL,
    inn VARCHAR(255) NOT NULL UNIQUE,
    operation_date TIMESTAMP NOT NULL
);

-- Для settings
CREATE TABLE settings (
    id BIGSERIAL PRIMARY KEY,
    settings VARCHAR(255) NOT NULL,
    value VARCHAR(255) NOT NULL
);

-- Для Списка филиалов
CREATE TABLE branchs (
    id BIGSERIAL PRIMARY KEY,
    branchs VARCHAR(255) NOT null,
    addres_branchs VARCHAR(255) NOT null
);

-- Для Списка валюты
CREATE TABLE currency (
    id BIGSERIAL PRIMARY KEY,
    currency VARCHAR(255) NOT null,
    currency_russia VARCHAR(255) NOT null
);

-- Для Списка фин операций
CREATE TABLE operations (
    id BIGSERIAL PRIMARY KEY,
    operations VARCHAR(255) NOT null,
    operations_russia VARCHAR(255) NOT null
);
