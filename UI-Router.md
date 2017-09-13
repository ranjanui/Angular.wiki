# UI Router

### Working with parameters
* can pass using routing url(#/url) and ui-sref 
* Using query param
* params can be marked optional
* params can be made as default value
* RegEx support
* $stateParams - comes with ui.router

```
$stateProvider
 .state('firstMessage', {
    url: '/first-message/:a/:b',
    templateUrl: '/some/template.html',
    controller: 'firstController'
 })
// value of a and b can be get in to first controller using $stateParams
app.controller('firstController', '$scope', '$stateParams', function($scope, $stateParams) {
  $scope.a = $stateParams.a;
  $scope.b = $stateParams.b;
})

//another syntax
$stateProvider
 .state('firstMessage', {
    url: '/first-message/{a}/{b}',
    templateUrl: '/some/template.html',
    controller: 'firstController'
 })

//link in html 
//using url route
<a href="#/firstMessage/20/30">Link</a>

//using ui-sref route
<a ui-sref="firstMessage({a: 10, b: 20})">Link</a> //calling state name as a function with a single object with different property as params
```

##### Using Regex using params
```
.state('firstMessage', {
    url: '/first-message/{a: [0-9]+}/{b}',
    templateUrl: '/some/template.html',
    controller: 'firstController'
 })
```

* Optional Value for a route param
```
<a href="#/firstMessage/">Link</a>
<a ui-sref="firstMessage(null)">Link</a>

//url: 'first-message/:a  //a param is optional by default
//url: 'first-message/:a/:b  //b param is optional by default

.state('firstMessage', {
    url: '/first-message/:a', //goes here when a is optional
    templateUrl: '/some/template.html',
    controller: 'firstController'
 })

.state('firstMessage', {
    url: '/first-message/:a/:b', //goes here untill and unless a is avialable
    templateUrl: '/some/template.html',
    controller: 'firstController'
 })
```

* if we using ui-sref with optional parameter and don't try to pass null value to state you need to add ui-sref-opts="{inherit: false}"
```
<a ui-sref="firstMessage(null)">link</a>
or 
<a ui-sref-opts="{inherit: false}" ui-sref="firstMessage()">link</a>
```

* Using param attribute of state with default value
```
.state('firstMessage', {
    url: '/first-message', //goes here untill and unless a is avialable, url not appended with params
    templateUrl: '/some/template.html',
    controller: 'firstController',
    params: {
      a: {value: 1}, //default value
      b: {value: 2}  //default value
    }
 })

only works with ui-sref not with url route
<a ui-sref="firstMessage({a: 20, b: 30})">Link</a>

```
```
.state('firstMessage', {
    url: '/first-message/:a/:b', //goes here untill and unless a is avialable, url not appended with params
    templateUrl: '/some/template.html',
    controller: 'firstController',
    params: {
      a: {value: 1}, //default value
      b: {value: 2}  //default value
    }
 })
```

## State Service
#### Properties
* current
1. params
2. data
3. etc

* params

#### Methods
* reload
* is
* get
* go - with params and reload states

#### Events
* $stateChangeStart
* $stateChangeSuccess
* $stateChangeError
* $stateNotFound

## Working with multiple views
* Every state has views property, even if there is not empty views property are there, this views section belongs from particular ui-view
```
.state('stateName', {
  url: '',
  templateUrl: '',
  controller: ''
})

.state('stateName', {
  url: '',
  views: {
    '': {
      templateUrl: '',
      controller: ''
    }
  }
})
```

* Every view in views section has its own template and controller and associated with single ui-view
* A state can have multiple views
```
.state('stateName', {
  url: '/someurl',
  views: {
    'emp-header': {
      template: '',
      controller: ''
    },
    'emp-list': {
      template: '',
      controller: ''
    }
  }
})
```

* Multiple state can reuse  ui-view 
```
.state('stateName1', {
  url: '/someurl',
  views: {
    'emp-header': {
      template: '',
      controller: ''
    },
    'emp-list': {
      template: '',
      controller: ''
    }
  }
})

.state('stateName2', {
  url: '/someurl',
  views: {
    'emp-header': {
      template: '',
      controller: ''
    },
    'emp-details': {
      template: '',
      controller: ''
    }
  }
})
```

## Nested Views
* State name should be unique
```
.state('employee', {
})
.state('employee.list', {
})
--or--
.state('employee', {
})
.state('list', {
  parent: 'employees',
  ...
})
```

* Absolute View naming: viewname@statename
```
.state('employee', {
  views: {
    '': { //no view name in relative naming
      templateUrl: ''
    }
  }
})

.staate('employee', {
  views: {
    '@': { //no view name in absolute naming
      templateUrl: ''
    }
  }
})
```