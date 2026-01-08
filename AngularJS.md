Welcome to the XSS-CSRF-SECURITY-STUDY wiki!
# AngularJS 1.x Concepts Guide

## 1. Module (`module`)
- It is the entry point of the application.

- Groups components, controllers, services, directives, etc.

- Example:

``javascript
angular.module("crudApp", ["ngRoute", "ngSanitize"])

```
- Allows you to organize the code and manage dependencies.

## 2. Routes (`routes`)
- Control navigation between pages/views.

- Defined via `ngRoute` or other routing modules.

- Associate URLs with templates and controllers.

- Example:

``javascript
$routeProvider
.when("/home", { templateUrl: "home.html", controller: "HomeController" })
.when("/login", { templateUrl: "login.html", controller: "LoginController" });

``

## 3. Services
- These are singletons used for business logic, data manipulation, communication with APIs, etc.

- Created via `.service()` or `.factory()`.

- Share data and functions between controllers and components.

- Example:

``javascript
angular.module("crudApp").factory("UserService", function($http) { ... });

```

## 4. Controllers
- Control the behavior of a view/template.

- Link service/model data to the template.

- Example:

``javascript
angular.module("crudApp").controller("HomeController", function($scope, UserService) { ... });

```

## 5. Components and Directives
- Components encapsulate logic, templates, and bindings.

- Directives allow you to create new elements or custom attributes.

- Example of a component:

``javascript
angular.module("crudApp").component("userModal", { ... });

```

## 6. Templates/HTML
- Use AngularJS directives (`ng-model`, `ng-click`, `ng-if`, etc.) to bind data and events to the controller.

- Example:

``html

<input ng-model="vm.name" type="text" />

<button ng-click="vm.save()">Save</button>

```

## 7. Data Binding
- **Two-way binding:** Changes to the model update the DOM and vice versa (`ng-model`).

- **One-way binding:** Only updates from the model to the DOM (`{{ vm.name }}`).

## 8. Component Lifecycle
- `$onInit`: called during component initialization.

- `$onChanges`: called when bindings change.

- `$doCheck`: manual change detection.

- `$onDestroy`: called during component destruction.

- `$postLink`: DOM manipulation after rendering.

## 9. $scope and $rootScope
- `$scope`: controller context object, connects data to the template.

- `$rootScope`: global scope, accessible throughout the application.

## 10. Events
- Communication between parts of the app via `$scope.$emit`, `$scope.$broadcast`, `$rootScope.$on`.

## 11. Utility Services
- Example: `ToastService` to show notifications, `ModalService` to open modals.

## 12. Promises
- Used for asynchronous operations (`$http`, `$q`).

- Allow handling API responses and updating the application state.

## 13. State Management
- Local states: maintained in controllers/components.

- Global states: maintained in `$rootScope` or services.

## 14. Security
- Pay attention to XSS (Cross-Site Scripting) when using `ng-bind-html`.

- CSRF (Cross-Site Request Forgery) can be mitigated with tokens and backend validation.

---

**Summary:** AngularJS 1.x is based on modules, controllers, services, and data binding. The component lifecycle, state management, and communication between app parts are done via scopes, services, and events. HTML templates use directives to bind data and logic, and the framework handles automatic DOM updates.