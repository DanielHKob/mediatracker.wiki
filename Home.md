## Introduction:
Welcome to the mediatracker wiki!


This Wiki contains the initial ideas and scripts in order for the solution to run.

The purpose of creating this solution is to potentially be able to help recommend and come up with movie suggestions. But for now it can only showcase the media which has the user inputs!


## SQL database script: 

-- Database: app-mediatracker

-- DROP DATABASE IF EXISTS "app-mediatracker";

CREATE DATABASE "app-mediatracker"
    WITH
    OWNER = postgres
    ENCODING = 'UTF8'
    LC_COLLATE = 'en_US.UTF-8'
    LC_CTYPE = 'en_US.UTF-8'
    LOCALE_PROVIDER = 'libc'
    TABLESPACE = pg_default
    CONNECTION LIMIT = -1
    IS_TEMPLATE = False;

## SQL table script: 
-- Table: public.media_items

-- DROP TABLE IF EXISTS public.media_items;

CREATE TABLE IF NOT EXISTS public.media_items
(
    id integer NOT NULL DEFAULT nextval('media_id_seq'::regclass),
    title character varying(100) COLLATE pg_catalog."default",
    type character varying(100) COLLATE pg_catalog."default",
    releaseyear integer NOT NULL,
    rating double precision,
    comments character varying(100) COLLATE pg_catalog."default",
    streamingservice character varying(100) COLLATE pg_catalog."default",
    created_date date DEFAULT CURRENT_DATE,
    userid integer NOT NULL,
    CONSTRAINT media_items_pkey PRIMARY KEY (id)
)

TABLESPACE pg_default;

ALTER TABLE IF EXISTS public.media_items
    OWNER to postgres;

-- Table: public.users

-- Drop the table if it exists
DROP TABLE IF EXISTS public.users;

-- Drop the sequence if it exists
DROP SEQUENCE IF EXISTS public.user_id_seq;

-- Create the sequence
CREATE SEQUENCE public.user_id_seq
    START WITH 1
    INCREMENT BY 1
    NO MINVALUE
    NO MAXVALUE
    CACHE 1;

-- Create the table
CREATE TABLE IF NOT EXISTS public.users
(
    id integer NOT NULL DEFAULT nextval('public.user_id_seq'::regclass),
    firstname character varying(100) COLLATE pg_catalog."default",
    lastname character varying(100) COLLATE pg_catalog."default",
    email character varying(100) COLLATE pg_catalog."default",
	created_date timestamp with time zone NOT NULL DEFAULT CURRENT_TIMESTAMP,
    password character varying(100) COLLATE pg_catalog."default",
    dateofbirth date,
    CONSTRAINT users_pkey PRIMARY KEY (id)
);

