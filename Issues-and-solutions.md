# Issues and solutions

**1. Window doesn't scroll till bottom of the screen**  
Status: Resolved  
After refactoring the code the scroll functionality had issues. The following line of code has now resolved it. The inner .terminal-window is scrolled to the bottom of its container #TerminalWindow by using its container's height.  
`$(".terminal-window").animate({ scrollTop: $('#TerminalWindow').height() }, "slow");`  

**2. Backspace key doesn't work**  
Status: Confirmation needed  
The event listener wasn't recognizing the backspace key when Bashell was used on some systems. The code to listen for keyboard inputs was changed from `onkeypress="listenAndWrite(event)"` to `onkeydown="listenAndWrite(event)"`  

**3. Bashell doesn't work on mobile devices**  
Status: Unresolved  
Bashell doesn't work on mobile devices because it needs inputs from the user but since it doesn't include any textboxes, it doesn't bring up the keyboard on mobile devices. To fix this, I am working towards integrating a virtual keyboard which pops-up only on mobile devices. Thus the issue and solution is known but is no resolved yet.  

**4. Space character**  
Status: Unresolved 
While typing the commands in Bashell, the space character doesn't get printed on screen till the next legit character is typed. In the background, the space character is recognized and is being stored and processed but doesn't get printed because internally the code produces a " " (space). The issue can be resolved by handling a space input with an `&nbsp;` but this breaks the logic written for backspacing. This needs to be fixed in the upcoming versions.  