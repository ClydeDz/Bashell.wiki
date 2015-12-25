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
