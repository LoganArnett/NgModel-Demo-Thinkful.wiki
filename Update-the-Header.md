#### index.html
``` html
<!DOCTYPE html>
<html lang="en" ng-app="ngModelApp">
<head>
  <meta charset="UTF-8">
  <title>NgModel Options</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body ng-controller="MainCtrl as app">

  <header>
    <h1>Welcome to {{app.header}}</h1>
    <!-- the ng-model is identical to the H1 model so it will allow us to update it on the screen -->
    <input type="text" ng-model="app.header">
  </header>

  <script src="bower_components/angular/angular.min.js"></script>
  <script src="app/app.js"></script>
</body>
</html>
```

#### app.js 
``` javascript
'use strict';

angular.module('ngModelApp', [])

.controller('MainCtrl', function(){
  this.header = "the NgModel Demo"
});
```
