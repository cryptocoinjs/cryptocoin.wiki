This guide is a brief reference to how code should be written for CryptocoinJS. This applies to members and contributors.

Principles
----------
1. People matter more than code. Optimize for people.
2. Write code for humans to read. It's easier to write code than to read code. Avoid verbosity,  but don't be overly terse.
3. Code is the enemy. Lines of code should be reduced as much as possible. [The best code is no code at all](http://www.codinghorror.com/blog/2007/05/the-best-code-is-no-code-at-all.html) and [Size is the enemy](http://www.codinghorror.com/blog/2007/12/size-is-the-enemy.html). This is probably the most important principle.
4. Organize according to the UNIX philosophy: small and simple modules that do one thing well. Take into consideration the [Single Responsibility Principle](http://en.wikipedia.org/wiki/Single_responsibility_principle)
5. All code in this project should look like one person wrote it. We have a lot of work in this area.
6. Code should be documented (not auto-generated).
7. Tests should be implemented. 


Effective JavaScript
--------------------

### Indentation

#### Two Spaces

Two spaces. No negotiation on this one.

```js
console.log('indent demo');
if (true) {
  console.log('indent 1');
  if (true) {
    console.log('indent two');
  }	
}
```

#### Minimize Indentation Levels / Early Returns Encouraged

Early returns can increase readability. Remember principle #3? 

Don't do this:

```js
fs.readFile('/no/way/jose.txt', function(err, file) {
  if (err) {
    console.error(err);	
  } else {
    //do something else	
  }
});
```

Do this instead (if possible):

```js
fs.readFile('/no/way/jose.txt', function(err, file) {
  if (err) return console.error(err);
  //do something else	
});
```


### Semicolons

Gotta have them. I hate them and think that they're superfluous. If it's good enough for the maintainer of Node.js (Isaac S), Thomas Fuchs, and Jacob Thorton (Fat) creator of Bootstrap to skip them, then so should you. HOWEVER, it's the predominant opinion of the JavaScript community that you should use them and to write code in a team, you should probably use them. So, we'll use them here too unless we can get agreement of everyone not to use them - I don't see that happening.

Further reading:
- http://wordsbyf.at/2011/10/31/i-dont-write-javascript/
- http://dailyjs.com/2012/04/19/semicolons/
- http://blog.izs.me/post/2353458699/an-open-letter-to-javascript-leaders-regarding
- http://inimino.org/~inimino/blog/javascript_semicolons


Licensing
----------

By contributing, you implicitly agree that all code that you contribute will be licensed under MIT. The only exception to this rule is that if you leverage a 3rd party library that is licensed in some other manner. Examples: code from CryptoJS, Stanford JavaScript Library, etc.

