## Retrieving Data (Continue)

### Classes (A Class inherited from Course)

In Purdue course structure, a course can have more than one classes being lectured by different instructors.

- **Methods**
   - **classes()**
     - It loads all classes given course. 
   - **getClassInfo()**

     ```
     Purdue::course('cs 180')->classses()->getClassInfo();
     ```

     - **getClassInfo()** will return each class's information along with sections.  
     - If there are more than one same course in single term, such as 'PHYS 172000' has two courses, regular and 
       honors, additional array will be wrapped. 

       ![](http://i.imgur.com/86kS5C1.png) 
 

  