You can try these in the console of your browser while in debug mode, or eval them in DDE.

`(0.1+0.5==0.6)` will return `true` but `(0.1+0.2==0.3)` will return `false`. This actually makes perfect sense once you understand that computers do math in binary and humans read numbers in decimal. Converting from one to the other introduces small errors. And some values cause more errors than others. 0.2 is a really difficult value. `0.1+0.2` ends up becoming `0.30000000000000004` which is why it doesn't equal 0.3. This video does more to explain why: 
<BR>https://www.youtube.com/watch?v=PZRI1IfStY0

`Math.max()` returns `-Infinity` and `Math.min()` returns `Infinity`. Seems a bit backwards huh? So first, you have to realize this is not how these were supposed to be used; something like `Math.max(1,2,3)` is more reasonable and does, in fact, return 3. But how do you write a program to find the maximum of a set of numbers? At some point, you need to have a line like `if (current_max < next_value) current_max = next_value;` right? And you call that for each value you get and the biggest one shakes out. But what value do you _start_ `current_max` off with? If you set it to 10, then called your function with 1, 2, 3 what would happen? So how about starting at zero? Well, `Math.max(-1,-2,-3)` will give you zero instead of -3 then. So you need to start with a REALLY small number... like... negative infinity. And if you don't pass it any numbers, it just returns that starting value. 



