_In this section, you will learn how to forbid any external web pages, programs, or mobile apps to make an unauthorized POST petition to this web application (MVCBlogLaravel)._

## Execution

1. Make sure Wampserver or Xampp is running.

2. Copy this link on your browser: _http://127.0.0.1:8000_ (Refresh if you're already on this page).

3. Click on the **posts section** or the "**POSTS**" tab.

<a href="https://ibb.co/NWybWKt"><img src="https://i.ibb.co/kqSvqX5/pageIni.jpg" alt="pageIni" border="0"></a>

4. Write whatever you want (Both post title and post description are both required) and click on "Submit".

<a href="https://ibb.co/wSY1h0F"><img src="https://i.ibb.co/dP7y4Ww/ccc11.jpg" alt="ccc11" border="0"></a>

**_You just check that the application works normally._**

## Advanced REST Client

_In the previous section, you added a post successfully but it's necessary to check that the last form will be the **only** option to add a post by forbidding other sources like external web pages or mobile apps to do it. So you're going to add a post from an external app to test the CSRF protection, in this case, you can use this program **Advanced REST Client.**_

1. Download and Install it: **https://install.advancedrestclient.com/install**.

_Once you've installed and executed it, the program will look like this:_

<a href="https://ibb.co/R7SMxfL"><img src="https://i.ibb.co/SJx1hbq/desktoparc1.jpg" alt="desktoparc1" border="0"></a>

2. Click on **"Save and Open the Application".**

<a href="https://ibb.co/vQKPDBq"><img src="https://i.ibb.co/TbF8rT2/desktoparc2.jpg" alt="desktoparc2" border="0"></a>

3. Change HTTP Method (By Clicking) from "**GET**" to "**POST**".

<a href="https://ibb.co/8NcbJp1"><img src="https://i.ibb.co/PFQMRnq/desktoparc3.jpg" alt="desktoparc3" border="0"></a>

4. Copy the following URL on the _"Request URL" field_.

`http://127.0.0.1:8000/posts/save`

<a href="https://ibb.co/zJsQVpq"><img src="https://i.ibb.co/TLcYM69/desktoparc4.jpg" alt="desktoparc4" border="0"></a>

5. Click on the edit icon.

<a href="https://ibb.co/bFTVQZ2"><img src="https://i.ibb.co/nB9y6vn/parametrsdesktop1.jpg" alt="parametrsdesktop1" border="0"></a>

6. Click on "**Add**" (Do it Twice).

<a href="https://imgbb.com/"><img src="https://i.ibb.co/PxxR85m/parametrsdesktop2.jpg" alt="parametrsdesktop2" border="0"></a>

7. Write "title" and "description" on the **Name** Fields, write whatever you want on the **Value** fields, and close the editor.

<a href="https://ibb.co/s3C1rv2"><img src="https://i.ibb.co/88bxVD0/ffjf.jpg" alt="ffjf" border="0"></a>

8. Click on the icon to send an HTTP request.

<a href="https://ibb.co/wYwbwws"><img src="https://i.ibb.co/DL8688p/htthh.jpg" alt="htthh" border="0"></a>

_Note: If you go down and check the "**Response**" page, you`ll see a message "**Page Expired**" which means the HTTP request was unable to reach the Web page. It means the Web Application is protected against CSRF attacks._

<a href="https://ibb.co/7KKhyXH"><img src="https://i.ibb.co/njjpkbT/nocsrf.jpg" alt="nocsrf" border="0"></a>

## Checking HTTP request

1. Go back to http://127.0.0.1:8000/posts.

<a href="https://ibb.co/Drv5rZ5"><img src="https://i.ibb.co/kmwQmtQ/nocsrf2.jpg" alt="nocsrf2" border="0"></a> 

**_Now you can see the data wasn't added from the external app, which indicates the application is protected against CSRF Attacks._**

2. Go to http://127.0.0.1/phpmyadmin/ (If the session was closed by inactivity, just log in again by writing in username **_root_** and clicking on "Go").

_2a. Expand "**blog.**"_

_2b. Expand "**blog_laravel.**"_

_2c. Click on "**posts.**"_

<a href="https://imgbb.com/"><img src="https://i.ibb.co/7zFvk37/xss4.jpg" alt="xss4" border="0"></a>

<a href="https://imgbb.com/"><img src="https://i.ibb.co/1XGv3zS/nocsrf3.jpg" alt="nocsrf3" border="0"></a>

**_With this project, you avoided that unknown or unauthorized programs could make a POST petition to the application._**

## Applied Code to Protection

This Web Application is automatically protected against CSRF attacks through a token for each active user session managed by the application. To make use of this protection, it's necessary to put _**@csrf**_ in the place you want to make use of that protection(in this case, the view named "**list.blade.php, line 44**"), you can check it on [resources -> views-> post-> list.blade.php](https://github.com/FrameworksSecurity/LaravelWithProtection/blob/master/resources/views/post/list.blade.php).

<a href="https://imgbb.com/"><img src="https://i.ibb.co/FVDbCXf/csrfprot2-JPG.png" alt="csrfprot2-JPG" border="0"></a>