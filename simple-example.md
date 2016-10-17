See [Here](http://www.w3schools.com/angular/tryit.asp?filename=try_ng_intro)
```html
<!DOCTYPE html>
<html>
<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.4.8/angular.min.js"></script>
<body>
<div ng-app="">
<p>Name:<input type="text" ng-model="name"/></p>
<!--<p>{{name}}</p>-->
<p ng-bind="name"></p>
</div>
</body>
</html>
```