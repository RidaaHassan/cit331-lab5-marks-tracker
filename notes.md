## Predictions (Task 1)

| Line | My prediction | Actual |
|------|---------------|--------|
| C1 | 101 | 101 |
| C2 | 102 | 102 |
| C3 | 1 | 1 |
| C4 | true | true |
| C5 | false | false |
| Order of D1 to D5 | YOUR GUESS HERE | D1, D2, D3, D5, D4 |

D4 appears after D5 because the timer waits one second, but the code keeps running and shows D5 first.

## Hoisting

Error message: Uncaught ReferenceError: Cannot access 'isPass' before initialization

A function declaration like `percent` is hoisted, so it can be called before it is written, but an arrow function stored in a `const` like `isPass` cannot be used before its line runs.

## this

F2 is undefined because an arrow function has no `this` of its own, so `this.label` does not point to the `broken` object; writing `read()` as a short method gives it its own `this`, which is the object.