# Database Schema
## Users
| column_name     	| data_type 	| details                      	|
|-----------------	|-----------	|------------------------------	|
| id              	| integer   	| null: false primary key      	|
| username        	| string    	| null: false, index, unique   	|
| password_digest 	| string    	| null: false                  	|
| session_token   	| string    	| null: false, indexed, unique 	|
| created_at      	| datetime  	| null: false                  	|
| updated_at      	| datetime  	| null: false                  	|

## Restaurants
| column_name 	| data_type 	| details                 	|
|-------------	|-----------	|-------------------------	|
| id          	| integer   	| null: false primary_key 	|
| name        	| string    	| null: false             	|
| address     	| string    	| null: false             	|
| phone       	| string    	| null: false             	|
| owner_id    	| id        	| null: false foreign_key 	|
| location_id 	| integer   	| null: false foreign_key 	|
| description 	| text      	|                         	|
| website     	| string    	|                         	|
| price_range 	| string    	|                         	|
| capacity    	| integer   	|                         	|
| created_at  	| datetime  	| null: false             	|
| updated_at  	| datetime  	| null: false             	|

## Reviews

| column_name    	| data_type 	| details                                                                               	|
|----------------	|-----------	|---------------------------------------------------------------------------------------	|
| user_id        	| integer   	| foreign_key null: false index                                                         	|
| restaurant_id  	| integer   	| foreign key null: false index                                                         	|
| total_rating   	| decimal   	| null: false                                                                           	|
| food_rating    	| decimal   	| null: false                                                                           	|
| service_rating 	| decimal   	| null: false                                                                           	|
| value_rating   	| decimal   	| null: false                                                                           	|
| noise_level     	| string    	| null: false                                                                           	|
| recommended    	| boolean   	| null: false //might be better to make a joins table for this, undecided at the moment 	|
| body           	| text      	| null: false                                                                           	|
## Reservations
| column_name   	| data_type 	| details                       	|
|---------------	|-----------	|-------------------------------	|
| user_id       	| integer   	| foreign_key null: false index 	|
| restaurant_id 	| integer   	| foreign_key null: false index 	|
| start_date    	| datetime  	| null: false                   	|
| end_date      	| datetime  	| null: false                   	|
| party_size    	| integer   	| null: false                   	|
| created_at    	| datetime  	| null: false                   	|
| updated_at    	| datetime  	| null: false      

## Favorites
| column_name   	| data_type 	| details                       	|
|---------------	|-----------	|-------------------------------	|
| user_id       	| integer   	| foreign_key null: false index 	|
| restaurant_id 	| integer   	| foreign_key null: false index 	|
| created_at    	| datetime  	| null: false                   	|
| updated_at    	| datetime  	| null: false  