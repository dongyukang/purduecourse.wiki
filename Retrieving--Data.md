## Backend Process  

### HttpRequestManager

In order to retrieve the Purdue University's course data, http request is being made directly to a base uri ```http://api.purdue.io/odata/```. <br>
In this process, a ```HttpRequestManager``` is a trait that requests to the uri with query and decodes json type into set of array.   

### SimpleQueryBuilder

```SimpleQueryBuilder``` is a class that builds a complicated query for developers. Think of it as a translator. For instance, if you want to pull data from 'CS 180', and entities of 'Classes', 'Sections' and 'Meetings', a query will look like <br><br>
```/odata/Courses?$expand=Classes($expand=Sections($expand=Meetings))&$filter=Subject/Abbreviation eq 'CS' and Number eq '18000'```<br><br>
However, <br><br> ```$builder->endpoint('Courses')->expand('$expand=Classes($expand=Sections($expand=Meetings)))->filter(['course'] => 'cs 180')```<br><br>
<br>