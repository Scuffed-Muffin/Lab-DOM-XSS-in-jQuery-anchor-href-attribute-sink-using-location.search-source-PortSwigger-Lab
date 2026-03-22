**Lab name: DOM XSS in jQuery anchor href attribute sink using location.search source**
<br>
*Link to Lab* https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-jquery-href-attribute-sink
<br><br><br><br><br>
When I enetered the Lab I was greeted with a bolg hosting website.
<img width="1219" height="970" alt="image" src="https://github.com/user-attachments/assets/a2e8c97f-80f5-4d0d-8d26-0ff95b2c55bc" />
The ideal XSS input would be the comments section. Learning from the previous labs, I entered this payload initially:
```
<img src="" onerror="alert()">
```
No alert was outputted.
