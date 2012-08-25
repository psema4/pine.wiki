There are several things that a game needs to have in order to be compatible with Pine.  This document outlines the Pine/game interface.

  * Input

## Input

Games will receive no direct input from the user - everything is proxied from Pine.  This is done to ensure a consistent user experience and so that game developers do not need to implement "quit" functionality (when the user wants to leave a game and go back to the Pine interface).  To this end, Pine assumes `input` to be globally present in a game's `window` Object.  To do this, you need to have `/api/pine.input.js` loaded.  Then, declare it in JavaScript like so:

````javascript
window.input = new window.pine.Input();
````

If you want to develop and test your game outside of the Pine sandbox, you will need to bind keyboard event handlers to the `window` like you would in a typical environment.  A simple shim for to allow you to easily develop in both environments:

````javascript
if (!pine.env.isSandboxed) {
  docEl.addEventListener('keydown', function (evt) {
    input.keydown(evt.which);
  });
  docEl.addEventListener('keyup', function (evt) {
    input.keyup(evt.which);
  });
}
````

The API for `pine.Input` is meant to be as simple as possible.  This allows for the greatest amount of flexibility and minimal overhead.  Bind to `window.input` like so:

````javascript
input.onKeydown(function (keycode) {
  console.log('keydown: ' + keycode);
});

input.onKeyup(function (keycode) {
  console.log('keyup: ' + keycode);
});
````

`keycode` is a number.  If you need to trigger an input, you can:

````javascript
var keyToTrigger = 5;
input.keydown(keyToTrigger);
input.keyup(keyToTrigger);
````