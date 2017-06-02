## Backend Process  

### [HttpRequestManager](https://github.com/dongyukang/purduecourse/blob/master/src/Traits/HttpRequestManager.php)

In order to retrieve the Purdue University's course data, http request is being made directly to a base uri ```http://api.purdue.io/odata/```. <br>
In this process, a ```HttpRequestManager``` is a trait that requests to the uri with query and decodes json type into set of array.   

## Classes and Methods

### Term (Class)

In this package, this class is the root class. 

Every request is made based on 'TermId' to reduce amount of data to pull or return.    

#### Properties

There are five public term properties that user can access. 

 - **$termId** ex) => ``` Purdue::summer(2015)->termId ```
 - **$termName** ex) =>``` Purdue::summer(2015)->termName ```
 - **$termBegin** ex) => ``` Purdue::summer(2015)->termBegin ```
 - **$termEnd** ex) => ``` Purdue::summer(2015)->termEnd ```
 - **$termCode** ex) => ``` Purdue::summer(2015)->termCode ```

#### Methods

There are four public methods that user can access.

 - **spring($year)**
 - **summer($year)**
 - **fall($year)**
 - **currentTerm()**

### Course (Class inherited from Term class)

This class is inherited from 'Term' class. Every **course data** is pulled based on termId given.
However, users do not have to define term. In this case, current term based on user's calendar will be used.

For instance, if user wants to pull data of 'CS 180' of current term, then user may write a line.

```
Purdue::course('cs 180')->all();  
```

If current term is Fall 2017, then termId corresponding to the given term will be used.

#### Properties

There are six public **course** properties that user can access.

 - **$subject**: Subject entity.
 - **$course_number**: Course number in a five digit string.
 - **$creditHours**: Numeric value of credits for the course.
 - **$title**: Title of the course, ex) 'Multivariate Calculus'
 - **$courseId**: A unique identifier for a specific course.
 - **$description**: Course description and/or notes ex) 'Evening Exams Required.'

#### Example Usage
  - Accessing credit hours for 'cs 180'. <br>
    ``` 
    Purdue::course('cs 180')->creditHours; // 4.0
    ```

#### Methods
 - **course($course)** <br>
   This method pulls all information about $course. **$course must be separated by one space ex) 'CS 180'**.<br>
   - Method Chaining <br>
     According to [Purdue API Entities Hierarchy](https://github.com/Purdue-io/PurdueApi/wiki/OData-Entities), 
     endpoint 'Courses' has 'Classes', and 'Classes' has 'Sections', and 'Sections' has 'Meetings', and 'Meetings' 
     has 'Instructors'.     
      - all() <br>
        When using all() method, such as ``` Purdue::fall(2016)->course('cs 180')->all(); ```, then every entities 
        will be returned during fall 2016 semester. (From 'Classes' ~ 'Instructors')
 - **countCourses()** <br>
   It returns a number of courses. For example, 'PHYS 172' has two courses, regular and honors. 
   ```
   Purdue::course('phys 172')->countCourses(); // 2
   ```
 - **subjects()** <br>
   Returns all of subjects such as 'CS' in abbreviated form.<br>
   ```
   Purdue::fall(2015)->subjects();
   ```

 - **subject($subject_abbv)**<br>
   - Method Chaining <br> 
      - getSubjectDetails() <br>
        Return all of subject details. For more detail, refer to [Structure](https://github.com/dongyukang/purduecourse/wiki/Structure)<br>
        1. CourseId
        2. CourseClusterId
        3. Number
        4. SubjectId
        5. Title
        6. CreditHours
        7. Description
   - Usage <br>
     ```
     Purdue::fall(2016)->subject('cs')->getSubjectDetails();
     ```



    


