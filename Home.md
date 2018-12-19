### Angular Google Map Integration
* [https://blog.ng-book.com/angular-and-google-maps-a-tutorial/](https://blog.ng-book.com/angular-and-google-maps-a-tutorial/)



# Syllabus
### Topics
* watch, watchGroup, watchCollection
* broadcast emit on
* $scope.$apply(),

* AngularJS - Introduction, Architecture, Advantages
* AngularJS - Hello World - First Application
* AngularJS Controller 
* ngModel
* AngularJS View
* AngularJS Expression
* Filter
* Directives - inbuilt
* AngularJS Module
* AngularJS Event
* AngularJS Route
* AngularJS HTTP
* Angular Table
* Angular Validation
* ng-include
* Dependency Injection
* Internationalisation
* Unit Testing Using Karma
* End to end testing using Protactor


## ControllerAs Syntax
```
<div ng-contoller="myController as myList">
   <input type="text" ng-model="search" />
   <ul>
      <li ng-repeat="item in myList.list">{{item.name}}</li>
   </ul>
 
   <form ng-submit="myList.addList()">
      <input type="text" ng-model="myList.name" />
      <input type="number" ng-model="myList.age" />
      <input type="submit" value="myList.submit" />
   </form>
</div>

================================================

var app = angular.module('myApp',[])
.controller('myController', function(){
   var myList = this;

    myList.list = {
       {name: 'Scott', age: 23},
       {name: 'Tony', age: 22},
       {name: 'Moorey', age: 24},
       {name: 'James', age: 26}
    }

    function addList(){
       myList.list.push({name: myList.name, age: myList.age});
       myList.name = "";
       myList.age = 0;   
    }
   
   
})
```

## Components

```

```