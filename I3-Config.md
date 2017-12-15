# i3 Config
General configuration for i3.

Useful Links:
* [Docs](https://i3wm.org/docs/)
* [Get window criteria script](https://faq.i3wm.org/question/2172/how-do-i-find-the-criteria-for-use-with-i3-config-commands-like-for_window-eg-to-force-splashscreens-and-dialogs-to-show-in-floating-mode.1.html)

## Assign application to workspace
To assign an application to open on a specific workspace add the following line to your i3 config file (using eclipse as an example):

`assign [class="Eclipse"] #`
 
Just replace "Eclipse" with the desire application window class and # with the workspace number you want.

You can use `xwininfo` or `xprop` to get an application window class just run the command and click on the application.



***

TODO:
* Implement script on useful link section and update page with instructions.