# Tables
## Table: Photos
* photo_id - unsigned int, NOT NULL, PRIMARY KEY, AUTOINCREMENT
* photo_title - string
* photo_filename - string
* competition_id - unsigned int, NOT NULL, FOREIGN KEY

## Table: Scores
* score_id - unsigned int, NOT NULL, PRIMARY KEY, AUTOINCREMENT
* photo_id - unsigned int, NOT NULL, FOREIGN KEY
* user_id - unsigned int, NOT NULL, FOREIGN KEY
* category1_score - unsigned int
* category2_score - unsigned int
* category3_score - unsigned int

## Table: Competition
* competition_id - unsigned int, NOT NULL, PRIMARY KEY, AUTOINCREMENT
* session_code - 4 digit number, can be reused

## Table: Users
* user_id - unsigned int, NOT NULL, PRIMARY KEY, AUTOINCREMENT
* user_name - string
* is_admin_user - boolean

## Table: Results
* photo_id
* final_category1_score - unsigned float (out of 10)
* final_category2_score - unsigned float (out of 10)
* final_category3_score - unsigned float (out of 10)
* final_cumulative_score - unsigned float (out of 30, sum of above cat1/2/3)


