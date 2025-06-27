-- Для clients
CREATE TABLE clients (
    id BIGSERIAL PRIMARY KEY,
    inn VARCHAR(255) UNIQUE,
    last_name VARCHAR(255) ,
    first_name VARCHAR(255) ,
    middle_name VARCHAR(255)
);

-- Для client_history
CREATE TABLE client_history (
    id BIGSERIAL PRIMARY KEY,
    last_name VARCHAR(255) ,
    first_name VARCHAR(255) ,
    middle_name VARCHAR(255),
    branch_code VARCHAR(255) ,
    inn VARCHAR(255) , 
    operation_date TIMESTAMP ,
    id_operation INT
);
 

-- Для settings
CREATE TABLE settings (
    id BIGSERIAL PRIMARY KEY,
    settings VARCHAR(255),
    value VARCHAR(255)
);


-- Для Списка филиалов
CREATE TABLE branchs (
    id BIGSERIAL PRIMARY KEY,
    branchs VARCHAR(255),
    addres_branchs VARCHAR(255)
);

-- Для Списка валюты
CREATE TABLE currency (
    id BIGSERIAL PRIMARY KEY,
    currency VARCHAR(255),
    currency_russia VARCHAR(255)
);

-- Для Списка фин операций
CREATE TABLE dictionary_fin_operations (
    id BIGSERIAL PRIMARY KEY,
    operations VARCHAR(255) ,
    operations_russia VARCHAR(255)
);

-- Для Списка операций
CREATE TABLE dictionary_operations (
    id BIGSERIAL PRIMARY KEY,
    operations VARCHAR(255) ,
    operations_russia VARCHAR(255) 
);

 
-- Для карты
CREATE TABLE cards (
    id BIGSERIAL PRIMARY KEY,
    card_number VARCHAR(255) ,
    date_burn TIMESTAMP ,
    status boolean 
);

-- Для счетов
CREATE TABLE accounts (
    id BIGSERIAL PRIMARY KEY,
    accounts VARCHAR(255) ,
    accounts_date TIMESTAMP ,
    cards VARCHAR(255) ,
    inn VARCHAR(255) ,
    id_branchs int ,
    id_currency int ,
);

CREATE TABLE accounts (
    id BIGSERIAL PRIMARY KEY,
    account_number VARCHAR(255) ,
    accounts_date TIMESTAMP ,
    card_number VARCHAR(255) L,
    inn VARCHAR(255) ,
    id_branchs INTEGER ,
    id_currency INTEGER 
);



Добавляем первичные данные

-- Валюта
INSERT INTO public.currency (currency,currency_russia)
	VALUES ('RUB','Рубль');
INSERT INTO public.currency (currency,currency_russia)
	VALUES ('EUR','Евро');
INSERT INTO public.currency (currency,currency_russia)
	VALUES ('USA','Доллар');
INSERT INTO public.currency (currency,currency_russia)
	VALUES ('DRA','Драхма');
INSERT INTO public.currency (currency,currency_russia)
	VALUES ('GEL','Лари');


-- Филиалы
INSERT INTO public.branchs (branchs,addres_branchs)
	VALUES ('1','Москва');
INSERT INTO public.branchs (branchs,addres_branchs)
	VALUES ('2','Санкт Петербург');
INSERT INTO public.branchs (branchs,addres_branchs)
	VALUES ('3','Орёл');
INSERT INTO public.branchs (branchs,addres_branchs)
	VALUES ('4','Краснодар');

-- Количество дней до сгорания карт 
INSERT INTO public.settings (settings,valuee)
	VALUES ('card burn period in days','20');

-- Список операций с физ лицами и картами
INSERT INTO public.dictionary_operations (operations,operations_russia)
	VALUES ('create_card','создание карты');
INSERT INTO public.dictionary_operations (operations,operations_russia)
	VALUES ('create_clients','создание клиента');