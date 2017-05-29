## Backend Process  

### [HttpRequestManager](https://github.com/dongyukang/purduecourse/blob/master/src/Traits/HttpRequestManager.php)

In order to retrieve the Purdue University's course data, http request is being made directly to a base uri ```http://api.purdue.io/odata/```. <br>
In this process, a ```HttpRequestManager``` is a trait that requests to the uri with query and decodes json type into set of array.   

## Classes, Traits and Methods

### Term (Class)

In this package, this class is the root class. 

Every request is made based on 'TermId' to reduce amount of data to pull or return.    

#### Properties

There are four public properties that user can access. 

 - $termId ex) => ``` Purdue::summer(2015)->termId ```
 - $termName ex) =>``` Purdue::summer(2015)->termName ```
 - $termBegin ex) => ``` Purdue::summer(2015)->termBegin ```
 - $termEnd ex) => ``` Purdue::summer(2015)->termEnd ```

#### Methods

There are three public methods that user can access.

 - spring($year)
 - summer($year)
 - fall($year)

### Course (Class inherited from Term class)



