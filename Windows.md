# Windows

Fraus allows you to create one or multiple windows with the `frCreateWindow` function. The window is stored in a utilitarian struct `FrWindow` which is not supposed to be directly used. You should rather use the library's functions, except if you have very specific needs.

## Handlers

Once the window is created, you can customize its behaviour with the events handlers. To set a handler for one type of event, use the `frSet{EventType}Handler` functions. For the moment, only the following handlers are implemented:
- `frSetMouseMoveHandler`: handles mouse movement
- `frSetClickHandler`: handles left and right clicks with the mouse
- `frSetKeyHandler`: handles keyboard key presses
- `frSetResizeHandler`: handles window resize