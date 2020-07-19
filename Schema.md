#### Users

user_id | username | display_name
------- | -------- | ------------
500 | john | John
501 | myultimatevision | Nagendra Sai


#### Published_stories

blog_id | user_id | title | Content | published_time | Views | last_edited_time
------- | ------- | ----- | ------- | -------------- | ----- | ----------------
1 | 500 | ABC | Some Content | 2020-07-17 | 100 | 2020-07-17
2 | 501 | XYZ | Some Content | 2020-07-17 | 2 | 2020-07-17


#### Drafts

blog_id | user_id | title | Content | last_edited_time
------- | ------- | ----- | ------- | ----------------
1 | 600 | Title | Content | 2020-07-17
2 | 601 | Title | Content | 2020-07-17


#### Tags

blog_id | tag
------- | ---
1 | explore
1 | technology
1 | weblog


#### Claps

blog_id | user_id
------- | -------
1 | 501
2 | 500



#### Responses

response_id | blog_id | user_id | time | response
----------- | ------- | ------- | ---- | --------
1 | 1 | 500 | 2020-07-17 | Some response
2 | 1 | 501 | 2020-07-17 | Some response



#### Followers

user_id | follower_id
------- | -----------
500 | 501
500 | 502
500 | 600


