<p>Since it seems to be a common error that jumps up with several causes I will try to document all cases of it here.</p>

<h3>Un-sourced file</h3>
<p>I'll start with one of the more bone-headed examples so far.</p>
<p>I had removed the script call in my index.html file to my input.js file when I was trying an alternate implementation. When that implementation was deemed inappropriate I scrapped it and reverted to the original system with an additional function call to initialize the object and listeners. When I next ran my program, my new function threw a type error.</p>
<p>Because it was a new function I assumed the problem was in the logic, specifically the way I was calling the listeners. After much research into event listeners I remembered that I had removed the script line in index.html. Problem solved.</p>

<h3>Object vs Array iteration</h3>
<p>Was a time long ago I was using ```for``` loops for array iteration. Then I discovered the wonderful world of javascript's built-in ```Array.prototype``` methods. Life was good.
<p>Fast-forward to the menu.js file when I tried to reset all menu objects with a ```for...in``` and forgot the syntax. My implementation:
```javascript
for (var menu in GAME.menus) {
    menu.reset();
}
```
<p>threw a type error.
<p>Upon further examination of the results of a few ```console.log```'s I was able to relearn how to correctly implement the desired construct.
```javascript
for (var menu in GAME.menus) {
    GAME.menus[menu].reset();
}
```