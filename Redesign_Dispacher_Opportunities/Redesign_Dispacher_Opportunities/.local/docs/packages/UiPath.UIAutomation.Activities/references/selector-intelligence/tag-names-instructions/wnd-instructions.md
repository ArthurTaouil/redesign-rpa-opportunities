## Wnd:

a) very reliable: app, cls
b) alright: title

Maintain at least part of `title` in <wnd> selectors, except when the selector must also match the title in another UI language: [uia-improve-target-guide.md § Stabilize a window selector](../../uia-improve-target-guide.md#stabilize-a-window-selector) says when it becomes `*`.
Before wildcarding window attributes, scan Window Level Context for other elements that would also match — if wildcarding collides with other open windows, use more specific attribute or tighter wildcard.