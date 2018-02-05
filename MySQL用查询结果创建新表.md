```mysql
create table table as (  
    select content from table group by content having count(content) > 1  
)  
```