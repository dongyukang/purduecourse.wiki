## Backend Process  

### [HttpRequestManager](https://github.com/dongyukang/purduecourse/blob/master/src/Traits/HttpRequestManager.php)

In order to retrieve the Purdue University's course data, http request is being made directly to a base uri ```http://api.purdue.io/odata/```. <br>
In this process, a ```HttpRequestManager``` is a trait that requests to the uri with query and decodes json type into set of array.   

### SimpleQueryBuilder

```SimpleQueryBuilder``` is a class that builds a complicated query for developers. Think of it as a translator.