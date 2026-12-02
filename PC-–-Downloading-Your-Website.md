*We have made this page as simple as possible. If you have ideas for making it easier, please email us!*

Pwika works by continually **keeping these two folders synchronized**:

- `SYNC` on **your website's server** — used to display your website
- `SYNC` on **your computer** – where you design your website

**The sync folder on the server already exists** — this page helps you copy it to your computer.

---
#### 1. Configure WinSCP

Open WinSCP and enter the information from your **Pwika email**:

![](images/1-new-site-config.jpg)

**Click the arrow** to the right of the **Save ▼** button and choose **Set Defaults**

![](images/2-save-set-defaults.jpg)

Click the **green Login button** to connect to your site

- Choose **Yes** when asked "**Continue connecting to an unknown server?**"

At this point, you should see **your documents** in the left pane and **your website files** in the right pane:

![](images/3-initial-view-1.jpg)

*Note: `SYNC` must be uppercase even though in the image it is in lowercase.*

---
#### 2. Download Your Website Files

In the **left pane** of WinSCP, navigate to where you'd like to store your website, then:

- create a folder (F7) with the **name of the website** (example.svija.site)
- create a folder inside that called **`SYNC`**
- double-click until you are **inside the `SYNC` folder**

To download your website, **select everything** in the right pane except the ".." and **drag it to the left pane**:

![](images/4-copy-all-1.jpg)

*The “..” is not a real folder — it's a shortcut to the parent folder.*

---
#### 3. Save the Configuration

Type ctrl-N to bring up the Login window, then

- **select** your website
- click the **Advanced **▼**** button
- in the left column choose **Directories**

Fill out the directories as follows:

- **Remote:** `/home/example/SYNC`\
  replace "example" with your Connect ID
- **Local:** click **...** and navigate to the sync folder from the previous section
- check **Synchronize browsing**
- click **OK**

![](images/5-choose-directories-1.jpg)

*Note: `SYNC` must be uppercase even though in the image it is in lowercase.*

---
#### You’ve successfully downloaded your website

Now you’re ready to try [changing the text on a page](PC-%E2%80%93-Changing-the-Text-on-a-Page).
