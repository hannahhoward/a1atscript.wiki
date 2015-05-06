A1AtScripts supports any transpiler that supports the experimental ES7 Decorator spec. Decorators operate differently than Traceur's annotations (and presumably traceur will eventually convert to decorators). A1AtScript largely obscures this difference, with two major exceptions:

1. Traceur supports annotations on functions, but decorators only work on classes. So the following code will work using Traceur but not a transpiler that supports decorators:

```javascript
@Controller('ExampleController', ['$scope', 'SomeService'])
function ExampleController($scope, SomeService) {
}
```

The solution for controllers is to covert them to classes. For config, run, directiveFactories, etc, you may instead want to do something like this:

```javascript
var moduleConfig = {
  @Config('$awesomeProvider')
  setupAwesome($awesomeProvider) {
    ...
  },

  @Run('$awesome')
  initializeAwesome($awesome) {
    ...
  }
}

var AwesomeModule = new Module('Awesome', [moduleConfig, otherStuff])
```
2. Because Decorators work differently, Module cannot simulteneously be a class you can "new" and also an annotation. So where before you could do either:

```javascript
@Module('ServiceModule')
@Service('ExampleService')
class ExampleService {
  constructor() {
    this.value = 'Test Value';
  }
}
```

or:

```javascript
export var MyModule = new Module('MyModule', [
	AnotherModule,
	ExampleController,
	ExampleService,
	'aRegularAngularModule'
]);
```

Now the the abbrievated syntax is changed to:2. 

```javascript
@AsModule('ServiceModule')
@Service('ExampleService')
class ExampleService {
  constructor() {
    this.value = 'Test Value';
  }
}
```
