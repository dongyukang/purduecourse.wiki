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
 

  