```mysql
create table table AS (  
    select content from table group by content having count(content) > 1  
)  
```