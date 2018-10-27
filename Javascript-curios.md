You can try these in the console of your browser while in debug mode, or eval them in DDE.

`(0.1+0.5==0.6)` will return `true` but `(0.1+0.2==0.3)` will return `false`. This actually makes perfect sense once you understand that computers do math in binary and humans read numbers in decimal. Converting from one to the other introduces small errors. And some values cause more errors than others. 0.2 is a really difficult value. `0.1+0.2` ends up becoming `0.30000000000000004` which is why it doesn't equal 0.3. This video does more to explain why: 
<BR>https://www.youtube.com/watch?v=PZRI1IfStY0



