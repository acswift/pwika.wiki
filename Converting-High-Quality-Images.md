Put all the quality 90 jpg’s in **jpg-orig **in the root directory.

**Desktop Site Images**

In Photoshop, navigate under File to Scripts:

![image](images/tumblr_inline_p8ih3mt2Tv1s47ox4_1280.jpg)

And then from Scripts to Image Processor:

![image](images/tumblr_inline_p8ih3yGc3X1s47ox4_1280.jpg)

Choose the “**Links**” folder for your desktop SVG’s.

**Check “Keep folder structure”** or an unnecessary JPEG folder will be created.

**Uncheck “Include ICC Profile”**. Safari uses ICC profiles but other browsers do not. By leaving this box unchecked all browsers will show the same colors.

Set the quality to 0 (you can redo the conversion if the quality is too bad).

![image](images/tumblr_inline_p8ihay9imS1s47ox4_1280.jpg)

Click **Run**.

**Mobile Site Images**

Mobile images are processed in the same way except that there will be an action to reduce the pixel dimensions by 2/3.

**Record an Action to make image size 35%**

1.  Open any image in Photoshop
2.  Open the Window › Actions palette
3.  Create a new folder called Pwika
4.  Click the page icon (new action)
5.  Call it “Reduce to 35%” and change the set to Pwika
6.  Click Record
7.  Go to Image › Image Size
8.  Change the units to Percent and make sure that the aspect ratio is constrained (chain icon)
9.  Change Width to 35 Percent and click OK
10. Click the Stop button on the Actions palette (square)

*You can now close the image.*

* * *

**Repeat all the steps for the desktop site images**, except:

Change the destination folder.

Under 4  Preferences, check “Run Action” and select Pwika and Reduce to 35%.

![image](images/tumblr_inline_p8ihlksZfC1s47ox4_1280.jpg)

Click **Run**.
