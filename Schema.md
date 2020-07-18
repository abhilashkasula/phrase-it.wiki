#### Users

user_id | username | display_name
------- | -------- | ------------
500 | john | John
501 | myultimatevision | Nagendra Sai



#### Blogs

blog_id | user_id | title | last_edit_time | is_published | published_time | content | views
------- | ------- | ----- | -------------- | ------------ | -------------- | ------- | -----
1 | 500 | ABC | 2020-07-17 | 0 | NULL | Some content | 100
2 | 501 | XYZ | 2020-07-17 | 1 | 2020-07-17 | Some content | 2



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


