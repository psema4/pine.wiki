There are several things that a game needs to have in order to be compatible with Pine.  This document outlines the Pine/game interface.

  * Input

## Input

Games will receive no direct input from the user - everything is proxied from Pine.  This is done to ensure a consistent user experience, and so that game developers do not need to worry about implementing "quit" functionality (when the user wants to leave a game and go back to the Pine interface).  To achieve this, Pine assumes `input` to be globally present in a game's `window` Object.  To do this, you need to have `/api/pine.input.js` loaded.  Then, declare it like so:

````javascript
window.input = new window.pine.Input();
````

Documentation on this Object is forthcoming.