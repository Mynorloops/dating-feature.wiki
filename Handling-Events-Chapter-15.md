Events have different types of handle methods.
One of the most common to use is the `addEventListener` event. Often times this is used for when clicking on a button. A contrast to this event is the `removeEventListener` which in combination with the previous event can be used to have a button work **once** as opposed to multiple times (this could of course also be achieved in different ways).

Event handler functions are passed event objects as arguments.
Propagation: Children within the nodes will also receive the parent's event. Example being:
`<button>Click on <span>play</span> to start</button>`
When giving an event to the button, the span property will also obtain the event. You can `console.log` each of them and when clicking the button you will see both being listed. To not handle everything within the parent, you can use the `target` property to specify what exactly has to be handled.

Default actions are things that are standard to the system, like clicking or pressing a button. They can be prevented with the `preventDefault` method.
Key events occurs when a specific key is pressed, and when held down it keeps repeating constantly.

