## Introduction:
Welcome to the mediatracker wiki!


This Wiki contains the initial ideas and scripts in order for the solution to run.

The purpose of creating this solution is to potentially be able to help recommend and come up with movie suggestions. But for now it can only showcase the media which has the user inputs!


## SQL database script: 

-- Drop the users table if it exists
DROP TABLE IF EXISTS public.users;
DROP SEQUENCE IF EXISTS public.user_id_seq;

-- Create the sequence for user IDs
CREATE SEQUENCE public.user_id_seq
    START WITH 1
    INCREMENT BY 1
    NO MINVALUE
    NO MAXVALUE
    CACHE 1;

-- Create the users table
CREATE TABLE IF NOT EXISTS public.users (
    id INTEGER NOT NULL DEFAULT nextval('public.user_id_seq'::regclass),
    firstname VARCHAR(100) NOT NULL,
    lastname VARCHAR(100) NOT NULL,
    email VARCHAR(100) NOT NULL,
    created_date TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    password VARCHAR(100) NOT NULL,
    dateofbirth DATE,
    CONSTRAINT users_pkey PRIMARY KEY (id)
);

-- Drop the media_category table if it exists
DROP TABLE IF EXISTS public.media_category;

-- Create the media_category table
CREATE TABLE IF NOT EXISTS public.media_category (
    category_id SERIAL PRIMARY KEY,                  -- Unique identifier for each category
    category_name VARCHAR(100) NOT NULL,            -- Name of the category (e.g., Crime, Comedy)
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP -- When the category was created
);

-- Drop the media_type table if it exists
DROP TABLE IF EXISTS public.media_type;

-- Create the media_type table
CREATE TABLE IF NOT EXISTS public.media_type (
    mediatype_id SERIAL PRIMARY KEY,                  -- Unique identifier for each media type
    mediatype_name VARCHAR(100) NOT NULL,            -- Name of the media type (e.g., Movie, Series)
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP -- When the media type was created
);

-- Drop the media_items table if it exists
DROP TABLE IF EXISTS public.media_items;

-- Create the media_items table
CREATE TABLE IF NOT EXISTS public.media_items (
    id SERIAL PRIMARY KEY,                             -- Unique identifier for each media item
    title VARCHAR(100) NOT NULL,                      -- Title of the media item
    releaseyear INTEGER NOT NULL,                     -- Release year of the media item
    rating DOUBLE PRECISION,                          -- Rating of the media item
    comments VARCHAR(100),                            -- Comments about the media item
    streamingservice VARCHAR(100),                    -- Streaming service where the media is available
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP, -- When the media item was created
    userid INTEGER NOT NULL,                          -- Foreign key to users table
    category_id INTEGER,                              -- Foreign key to media_category table
    mediatype_id INTEGER,                             -- Foreign key to media_type table
    CONSTRAINT fk_user FOREIGN KEY (userid)
        REFERENCES public.users (id) ON DELETE CASCADE, -- Ensure user deletion cascades
    CONSTRAINT fk_category FOREIGN KEY (category_id)
        REFERENCES public.media_category (category_id) ON DELETE SET NULL, -- Nullify category if deleted
    CONSTRAINT fk_mediatype FOREIGN KEY (mediatype_id)
        REFERENCES public.media_type (mediatype_id) ON DELETE SET NULL     -- Nullify mediatype if deleted
);

-- Insert predefined categories into media_category
INSERT INTO public.media_category (category_name)
VALUES ('Crime'), ('Comedy'), ('Drama'), ('Action'), ('Romance');

-- Insert predefined media types into media_type
INSERT INTO public.media_type (mediatype_name)
VALUES ('Movie'), ('Series'), ('Documentary'), ('Short Film');


