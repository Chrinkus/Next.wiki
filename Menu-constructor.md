Just finished abstracting my menu code into a constructor. Spent a good deal of time debugging and decided to log the two main issues that tripped me up.

<h3>Bad use of reduce</h3>
```javascript
this.maxWidth = fields.reduce(function(pre, cur) {
    return pre.length > cur.length ? pre : cur;
});
```
The above reduction was returning a string "Options" which was the longest string in the array ```fields```. I had carried on assuming I was getting a numeric quantity. I added a ```.length``` to the end and it worked better, now returning 7, the number of characters in the word.

<h3>this => that</h3>
In the draw method I print my text to the page using a forEach on the fields array as shown:
```javascript
this.fields.forEach(function(option, i) {
   ctx.fillText(option, this.xC, this.yC + (this.h * i));
});
```
This same implementation had worked earlier before I had abstracted my piecemeal code into a constructor. I forgot that when using callback functions the ```this``` referred to the global object. I realize that ES6 arrow functions would avoid this problem but I'm staying clear of ES6 syntax till I get gulp working for automating builds.