## Purdue Course

![Intro](https://github.com/dongyukang/PurdueCourse/blob/master/src/Screen%20Shot%202017-05-20%20at%207.21.50%20PM.png)

***

### Synopsis

This Laravel package completely depends on [Purdue API](https://github.com/Purdue-io/PurdueApi).
I developed this package, because I wanted to ease off the process of using Purdue Course API, at the same time, I wanted to provide a tool that helps to focus on what we want to build without spending too much time on writing long queries. I believe that my primary goal of making the Purdue API as easily usable and approachable as possible in PHP is getting successful and hope it will be further developed and upgraded in the future.

### Introduction    

As this package is based on the Purdue API, requesting to the web to obtain the data is necessary.
Thus, it requires to have a [GuzzleHttp](https://github.com/guzzle/guzzle) package installed in your composer.json file.

### Purpose

I developed this package primarily to reduce amount of time and code that I should spend and write to retrieve Purdue course data. 

For instance, if you want to look up ALL the data, such as Sections, Instructors or Capacity of 'CS 180' during Fall semester of 2016. You will only write a single line of code,
 
```php
Purdue::fall(2016)->course('cs 180')->all();
``` 

instead of lines of sending requests with queries, parsing data and all other time consuming tasks. 
This package will take care of every repeating process. 

