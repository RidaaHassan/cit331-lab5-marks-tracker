## Predictions (Task 1)

| Line | My prediction | Actual |
|------|---------------|--------|
| C1 | 101 | 101 |
| C2 | 102 | 102 |
| C3 | 1 | 1 |
| C4 | true | true |
| C5 | false | false |
| Order of D1 to D5 | D1, D2, D3, D5, D4 | D1, D2, D3, D5, D4 |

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

## Storage and security

1. Why did the hostile record not appear?

When the page loads, loadRecords checks every stored record with isValidRecord, which uses the same validators as the form. The course value with the img tag does not match the course pattern, so that record was thrown away and only the valid CIT331 record was shown.

2. Which two defences protected you?

First, validating the data when it is loaded from localStorage, so bad records are filtered out. Second, using textContent when drawing the table, so even text that looks like HTML is shown as plain text and never runs as code.

3. Why is validating on the client alone never enough?

Anyone can change data in localStorage, edit the JavaScript in DevTools, or send requests without using the page at all, so client checks can be bypassed. A server must check the data again; client validation is only there to help the user.

## Bug log (Task 7)

| # | Symptom (what I saw) | Cause | Fix |
|---|----------------------|-------|-----|
| 1 | double(4) returned undefined instead of 8 | The arrow function had curly braces but no return | Removed the braces so it returns n * 2 |
| 2 | sortNumbers gave [1,10,100,9] | sort() with no compare function sorts as text | Added (a, b) => a - b |
| 3 | isPass(50) returned false | Used > instead of >= | Changed to >= |
| 4 | total([1, 2, 3]) returned null | The loop used <= and read past the end of the array, giving NaN | Changed <= to < |
| 5 | average([]) crashed with "Reduce of empty array with no initial value" | reduce without a starting value fails on an empty array | Return 0 for an empty array and gave reduce a starting value of 0 |
| 6 | removeId removed nothing and returned both records | Used = (assignment) instead of a comparison, so the test was always true | Changed to item.id !== id |
| 7 | cheapNames returned undefined | forEach returns undefined, not a new array | Changed forEach to map |
| 8 | withMarks changed the original record too | const copy = record only gives the same object a second name | Made a real copy with { ...record, obtained: marks } |
| 9 | parseOrEmpty("not json") crashed with "Unexpected token" | JSON.parse throws on invalid text and nothing caught the error | Wrapped it in try/catch and returned [] |
| 10 | isCourseCode("CIT3315") returned true | The regex had no ^ and $ anchors, so it matched inside a longer text | Added ^ and $ to the pattern |