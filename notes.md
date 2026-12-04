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

## Objects and JSON (Task 2)

1. G2 and G3 look similar. Why did only G3 change the original object?

G2 used spread (`{ ...record }`), which makes a real copy, so changing the copy did not touch the original. G3 used `same = record`, which is not a copy. It is just a second name for the same object, so changing `same` also changed `record`.

2. Why is F2 undefined, and how would you fix it?

F2 is undefined because `read` is an arrow function, and an arrow function has no `this` of its own, so `this.label` does not point to the `broken` object. I would fix it by writing `read` as a short method, like `read() { return this.label; }`.

3. When is ?? better than || ?

`??` is better when values like 0, an empty string or false are real, valid values. `||` replaces all of them with the default, but `??` only replaces null or undefined. For example, a mark of 0 should stay 0.

4. Which error name did JSON.parse produce for single-quoted text?

It produced a SyntaxError, because JSON only allows double quotes.

5. localStorage can only keep text. How do JSON.stringify and JSON.parse solve this?

`JSON.stringify` turns an object or array into text, so it can be saved in localStorage. When the page loads again, `JSON.parse` turns that text back into a real object or array.

## Sorting

Without the copy, sort rearranged the real records array, so records[0].id was no longer 1; this shows that a change in the view must not change the data, which is why visibleRecords sorts a copy.

## Validation

Without the ^ and $ anchors the pattern only has to match somewhere inside the text, so a bad value like 123CIT331 passes; the anchors make the whole value match the pattern from start to end.