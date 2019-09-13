## Angular History
* Solutions for SPA 
* alternatives are React and Vue
* Started 2009
* A JavaScript MVW Framework
* Temaplating - ng-if, ng-for, ng-controller, 
* Dependency Injection, two way data binding, 
* Jhon Papa style guide
* digest loop - Performance issues as the size is getting bigger
* Version - 1.7 - LTS 3Yrs started from 2018


## Angular
* AOT - convert HTML and typescript code in to javascript during build time 
* Tree shaking - gets rid off unused import
* fancy cli - generate new project, generate skeleton, build and create development server
* 3 pillers of angular - Typescript, Rxjs, Zone.js
* Using sematic versioning - releasing a major version twice a year
 

### Angular 2
* faster, and highly scalable framework
* Equally useful framework for web, mobile, and desktop apps
* web component based structure
* Support Hierarchical Dependency injection


### Why not Angular 3
Angular 2 has been a single repository. Each package downloadable with the @angular/package-name convention. For example @angular/HTTP, @angular/router
All package names were assigned version 2, but router package by mistaken was given version 3. Therefore, the development team skipped Angular Version 3 and directly named it version 4 to maintain compatibility with Angular Router's version.

### Angular 4
* Unline angular 2
* Complete rewrite of version 1
* minor changes and new fearture added
* Reduced the size of the bundle upto 60%
* Animation moved out to a saparate package - @angular/animations
* Support for if/else statement
* Support for email validator

### Angular 5
* Adding a lot of new features
* Make AOT Default
* Easier to build progressinve web app
* Typechecking in templates
* Suuport for internationalized number, date and currency
* An update to HttpClient
* Zone Speed improvement
* New Router lifecycle event

### Angular 6
* Angular Elements
* Service Worker Support
* <template> removed, <ng-template> added
* i18n
* ivy rendering engine
* ngModelChange
* ElementRef<T>
* Bazel Compiler
* Used Rxjs6 internally

### Angular 7
* CLI Prompts - 7.0.2
* Performance
* Virtual Scrolling
* DRAG & DROP using CDK Handle
* Bundle budget - 2mb warning & 5mb error
* angular element updates
* Do-Bootstrap
* Better Error Handing
* 

### Angular 8 
* preview version of ivy
* web worker
* improved lazy loading
* improved ngUpgrade
* 

### Angular 9
* 28 May 2019
* 

### Angular 10



## Tips
* follow the styleguide to have a project structure which easy to maintain and extend the project
* Use Cli to generate  all the files
* Write common components and pipes that can be shared across feature modules
* Create services with a well defined purpose and use them easily using DI
* Lazy load modules which is not critical for bootstrapping
* Guard route to provide unauthoried access
* Enhance bootstrapping experience with app shell


To cover:
Subproject - Workspace
Library Project
Interceptors
Component Interactions
Routing
Lazy Loading
Understanding the bundle
Core Modules - CommonModule, FormsModule, RouterModule etc. These Modules contains custom attributes (directives), data transformation utilitues (pipes), services etc 
Forms - Reactive / Declarative
Migration from Angular 1 to 2
Styleguide
Unit Testing 
e2e testing
Code Coverage
Bundle size iprovement
Angular Material - Using Material desgin
Form Validation



References:
https://blog.risingstack.com/angularjs-to-angular-history-and-tips-to-get-started/
https://blog.thoughtram.io/angular/2016/02/22/angular-2-change-detection-explained.html#who-notifies-angular
https://angular.io/guide/styleguide
https://www.guru99.com/angularjs-1-vs-2-vs-4-vs-5-difference.html
