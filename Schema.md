#### Users

user_id | username | display_name
------- | -------- | ------------
500 | john | John
501 | myultimatevision | Nagendra Sai


#### Stories

story_id | user_id | title | content
-------- | ------- | ----- | -------
1 | 500 | ABC | Some Content
2 | 500 | DEF | Another Content
3 | 600 | XYZ | Some other content


#### Published_stories

story_id | published_time | views
-------- | -------------- | -----
1 | 2020-07-17 | 100
3 | 2020-07-17 | 2


#### Tags

story_id | tag
-------- | ---
1 | explore
1 | technology
1 | weblog


#### Claps

story_id | user_id
-------- | -------
1 | 501
2 | 500



#### Responses

response_id | story_id | user_id | time | response
----------- | -------- | ------- | ---- | --------
1 | 1 | 500 | 2020-07-17 | Some response
2 | 1 | 501 | 2020-07-17 | Some response



#### Followers

user_id | follower_id
------- | -----------
500 | 501
500 | 502
500 | 600
