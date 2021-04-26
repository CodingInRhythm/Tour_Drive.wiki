## Users table
| column name 	| data type 	| details          	|
|-------------	|-----------	|------------------	|
| id          	| int       	| pk, increment    	|
| username    	| varchar   	| not null, unique 	|
| avatar_url  	| text      	|                  	|
| location    	| varchar   	|                  	|
| created_at  	| timestamp 	|                  	|
| updated_at  	| timestamp 	|                  	|

## Artist table
| column name 	| data type 	| details          	|
|-------------	|-----------	|------------------	|
| id          	| int       	| pk, increment    	|
| name        	| varchar   	| unique, not null 	|
| bio         	| varchar   	| not null         	|
| location    	| varchar   	| not null         	|
| avatar_url  	| text      	|                  	|

## Album table
| column name 	| data type 	| details       	|
|-------------	|-----------	|---------------	|
| id          	| int       	| pk, increment 	|
| name        	| varchar   	| not null      	|
| description 	| varchar   	| not null      	|
| album_art   	| text      	| not null      	|
| artist_id   	| int       	| not null      	|
* `artist_id` references `artists table`

## Song table
| column name 	| data type 	| details       	|
|-------------	|-----------	|---------------	|
| id          	| int       	| pk, increment 	|
| name        	| varchar   	| not null      	|
| song_link   	| text      	| not null      	|
| artist_id   	| int       	| not null      	|
| album_id    	| int       	| not null      	|

* `artist_id` references `artist table`
* `album_id` references `album table`

## User collection table
| column name 	| data type 	| details       	|
|-------------	|-----------	|---------------	|
| id          	| int       	| pk, increment 	|
| user_id     	| int       	|               	|
| album_id    	| int       	|               	|
| comment     	| text      	|               	|

* `user_id` references `users table`
* `album_id` references `albums table`

## User follows table
| column name   	| data type 	| details       	|
|---------------	|-----------	|---------------	|
| id            	| int       	| pk, increment 	|
| artist_id int 	| int       	|               	|
| user_id int   	| int       	|               	|

* `artist_id` references `artists table`
* `user_id` references `users table`