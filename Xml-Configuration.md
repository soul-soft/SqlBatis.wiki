``` C#
<?xml version="1.0" encoding="utf-8" ?>
  <!--
   The framework only defines tags such as if, variable, where, etc
   Insert and select are optional and have no practical significance
  -->
<commands namespace="sutdent">
  <!--
  Define variable
  -->
  <variable id="columns">
    Id,Age,Name
  </variable>
  
  <variable id="offset">
    ORDER BY (SELECT 1) OFFSET @Index ROWS FETCH NEXT @Count ROWS ONLY
  </variable>

  <!--
  access variable
  -->
  <select id="list-dynamic">
    select ${columns} from student
    <where>
      <if test="Id!=null" value="Id>@Id"/>
    </where>
    ${offset}
  </select>

  <insert id="add">
    insert into student(name,age)values(@Name,@age)
  </insert>

</commands>
```