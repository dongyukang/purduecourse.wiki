### Classes (A Class inherited from Course)

In Purdue course structure, a course can have more than one classes being lectured by different instructors.

- **Methods**
   - **classes()**
     - It loads all classes given course. 
   - **classesByCourseId($courseId)**
     - Load classes by course id. It is especially useful when there are more than one same courses.
     ```
     // '93ef5e13-de68-4817-a83d-3342129a7d89' => Modern Mechanics-Honors
     //  Get all classes of 'Modern Mechanics-Honors'

     Purdue::course('phys 172')
             ->classesByCourseId('93ef5e13-de68-4817-a83d-3342129a7d89')
             ->getClasses();
     ```
   - **getClasses()**

     ```
     Purdue::course('cs 180')->classes()->getClasses();
     ```

     - **getClasses()** will return each class's information along with sections in array form.  
     - If there are more than one same course in single term, such as 'PHYS 172000' has two courses, regular and 
       honors, additional array will be wrapped. 

       ![Additional Wrapped Array](http://i.imgur.com/86kS5C1.png) 
### Sections (A Class inherited from Classes)

Each class has several sections. 

   - **Methods**
      - **sections()**
         - Loads all sections corresponding to each class. 
      - **getSections()**
         - Return an array of sections corresponding to each class.

           ```
           Purdue::course('cs 180')->classes()->sections()->getSections();
           ```
   - **Filtering Methods**
      - **type($type)**
        - Returns sections that 'Type' is matched with $type. 'CS 180' has 'Lecture' and 'Laboratory'.
        
        ```
        Purdue::course('cs 180')
               ->classes()
               ->sections()
               ->type('Lecture')
               ->getSections();
        ```
      - **excludeType($type)**
        - Returns all section types except $type.

        ```
        Purdue::course('cs 180')
              ->classes()
              ->sections()
              ->excludeType('Lecture')
              ->getSections();
        ```
      - **spaceGreaterThan($space)**
        - Returns sections that have 'Remaining Space' greater than $space. 
      
        ```
        Purdue::course('cs 180')
                ->classes()
                ->sections()
                ->spaceGreaterThan(30)
                ->getSections();
        ```

      - **spaceLessThan($space)**
        - Returns sections that have 'Remaining Space' less than $space.
        
        ```
        Purdue::course('cs 180')
                ->classes()
                ->sections()
                ->spaceLessThan(30)
                ->getSections();
        ```
        And these methods can be combined.
   
        ```
        Purdue::course('cs 180')
                ->classes()
                ->sections()
                ->type('Laboratory')
                ->spaceGreaterThan(20)
                ->spaceLessThan(60)
                ->getSections();
        ```


 

  