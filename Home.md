## Laravel Purdue University Course API Package

![Intro](https://github.com/dongyukang/PurdueCourse/blob/master/src/Screen%20Shot%202017-05-20%20at%207.21.50%20PM.png)

### Synopsis

This Laravel package completely depends on [Purdue API](https://github.com/Purdue-io/PurdueApi).
I developed this package, because I wanted to ease off the process of using Purdue Course API, at the same time, I wanted provide a tool that helps to focus mostly on what we want to build rather than spend too much time on writing long queries. I believe that my primary goal of making the Purdue API as easily usable and approachable as possible in PHP is getting successful and hope it will be further developed and upgraded in the future.

### Introduction    

As this package is based on the Purdue API, requesting to the web to obtain the data is necessary.
Thus, it requires to have a [GuzzleHttp](https://github.com/guzzle/guzzle) package installed in your composer.json file. 