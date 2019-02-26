`*ngIf="condition"` is an fundamental Angular directive for displaying something if and only if `condition` is verified.

```html
<div *ngIf="loggedIn">
    Welcome back, {{ name }}!
</div>
```

However, sometimes, you will want to implement an if/else directive. One way to achieve it is by adding a new `*ngIf` negating the condition:

```html
<div *ngIf="loggedIn">
    Welcome back, {{ name }}!
</div>

<div *ngIf="!loggedIn">
    Please log in.
</div>
```

However, this is not very readable (the single `!` is easily missed), and with a bigger condition, one might struggle to understand what you want to do. Instead, consider this syntax:

```html
<ng-container
    *ngIf="loggedIn;
           then welcomeDiv;
           else logInDiv;"
></ng-container>

<ng-template #welcomeDiv>
    Welcome back, {{ name }}!
</ng-template>

<ng-template #logInDiv>
    Please log in.
</ng-template>
```

Now, the condition is really clear, and the code is well subdivided, making it easier to understand. Note: there does not seem to be an if/else if/else directive in Angular.

[The docs for `*ngIf`.](https://angular.io/api/common/NgIf#description)

[Why you should use `ng-container` and `ng-template`.](https://angular.io/guide/structural-directives#group-sibling-elements-with-ng-container)