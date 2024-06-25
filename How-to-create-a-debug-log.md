Set the debug level to 4 (in `Settings - Image Browser`)\
![image](https://user-images.githubusercontent.com/99896447/231201224-0ddb78ed-d15c-485b-8120-41f2fadb440a.png)

Save and restart webui.

Continue until the issue you have is occurring.

Then go into the Maintenance tab and press the following new button. This should work even if other tabs are not responding.

![image](https://user-images.githubusercontent.com/99896447/230941099-a62c48b6-4eec-4bfa-b86d-33ecec6070a9.png)

By now a file `image_browser.log` will have been created in your extension directory. So for example in my case: `c:\tools\ai\stable-diffusion-webui\extensions\stable-diffusion-webui-images-browser\image_browser.log` 

Please post this log file in your issue.

If you are using Vladmandic's fork: This currently suppresses extension debug. In this case before replicating your issue, head to the Maintenance tab and press `Restart debug`.