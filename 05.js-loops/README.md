# javascript Loops

**A loop is a programming structure that executes a block of code multiple times.**

## Types of JavaScript Loops

## Traditional loops

- for
- while
- do...while

## Collection iteration

- for...of
- for...in
- forEach()

## Advanced iteration

- map()
- filter()
- reduce()

## Special iteration

- break
- continue
- Nested loops



## forEach Example

```html
<p id="demo"></p>

<script>
let text = "";
const fruits = ["apple", "orange", "cherry"];
fruits.forEach(myFunction);

document.getElementById("demo").innerHTML = text;
 
function myFunction(item, index) {
  text += index + ": " + item + "<br>"; 
}
</script>
```
