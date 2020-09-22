# #] Compositing
For Windows/macOS users, this is completely irrelevant to you.

Compositing on Linux is the tool that renders all the fancy graphics, like transparency, blur, and scaling. Apps like pygame [which PRIZ PLAYER uses as the front end] automatically disable the compositor for an unknown reason. Luckily, Linux includes the wonderful shortcut `ALT`+`SHIFT`+`F12` which toggles the compositor.

As a courtesy to the following Window Manager users, I have added the feature to automatically re-enable the compositor upon startup ***if*** the compositor was active before starting up:
- KWin by KDE

Other window managers are coming soon, but because I use KWin as my own WM, of course I'd like that to get working first.