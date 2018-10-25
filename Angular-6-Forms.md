#### Two Approaches

* Template Driven
* Reactive Approach


* Import FormsModule

```
<form #f (ngSubmit)="onSubmit(f)"

onSubmit(form: ElementRef) {
   console.log(form); //html ref
} 
```
```
<form #f="ngForm" (ngSubmit)="onSubmit(f)"

onSubmit(form: NgForm) {
  console.log(form); //we get angular properties
} 
```

