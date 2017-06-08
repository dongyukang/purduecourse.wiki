### Classes (A Class inherited from Course)

In Purdue course structure, a course can have more than one classes being lectured by different instructors.

- **Methods**
   - **classes()**
     - It loads all classes given course. 
   - **getClassInfo()**

     ```
     Purdue::course('cs 180')->classes()->getClassInfo();
     ```

     - **getClassInfo()** will return each class's information along with sections in array form.  
     - If there are more than one same course in single term, such as 'PHYS 172000' has two courses, regular and 
       honors, additional array will be wrapped. 

       ![Additional Wrapped Array](http://i.imgur.com/86kS5C1.png) 
### Sections (A Class inherited from Classes)

Each class has several sections. 

   - **Methods**
      - **sections()**
         - Loads all sections corresponding to each class. 
      - **getSectionInfo()**
         - Return an array of sections corresponding to each class.

           ```
           Purdue::course('cs 180')->classes()->sections()->getSectionInfo()
           ```
   - **Filtering Methods**
      - **spaceGreaterThan($space)**
        - Returns arrays of sections that have 'Remaining Space' greater than $space. 
      
        ```
        Purdue::course('cs 180')
                ->classes()
                ->sections()
                ->spaceGreaterThan(30)
                ->getSectionInfo();
        ```

      - **spaceLessThan($space)**
        - Returns arrays of sections that have 'Remaining Space' less than $space.
        
        ```
        Purdue::course('cs 180')
                ->classes()
                ->sections()
                ->spaceLessThan(30)
                ->getSectionInfo();
        ```
        And these two ```spaceGreaterThan($space)``` and ```spaceLessThan($space)``` can be combined together.
   
        ```
        Purdue::course('cs 180')
                ->classes()
                ->sections()
                ->spaceGreaterThan(20)
                ->spaceLessThan(60)
                ->getSectionInfo();
        ```


 

  