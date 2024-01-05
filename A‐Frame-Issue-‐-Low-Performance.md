# Issue Overview
The browser have **low performance** issue where the framerate would drop significantly or the webpage will require a set amount of time to adapt the A-Frame.

# Hardware Limitation
When running A-Frame on a webpage, the browser will take up some resources and causes low performance issue, where the browser's framerate would drop significantly or it will take a set amount of time to adapt the A-Frame.

Therefore, to run A-Frame smoothly on a webpage, we need a certain hardware specification. Luckily A-Frame official developers have mention this in their documentation.

You may refer [A-Frame Specification](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-%E2%80%90-Specification) for the details.

# Other possible causes
If hardware was not the issue, the lack in performance might be due to **excess JavaScript loading or calculation**, which increase the work load of the browser. Try reduce the JavaScript code's runtime or load the JavaScript in an efficient way.

It could also be caused by **browser settings or browser version**. Try re-configure the browser setting or update browser version.