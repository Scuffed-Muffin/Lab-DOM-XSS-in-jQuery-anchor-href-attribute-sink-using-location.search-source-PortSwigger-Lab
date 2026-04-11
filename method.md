**Lab name: DOM XSS in jQuery anchor href attribute sink using location.search source**
<br>
*Link to Lab* https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-jquery-href-attribute-sink
<br><br><br><br><br>
When I enetered the Lab I was greeted with a blog hosting website.
<img width="1219" height="970" alt="image" src="https://github.com/user-attachments/assets/a2e8c97f-80f5-4d0d-8d26-0ff95b2c55bc" />
Firstly, I tried inputting this into the comment section:
```
<img src="" onerror="alert()">
```
No alert was outputted.
After this I looked around the website looking for a page that included the``` location.search ```function in it's source code.
By doing this i found that the feedback section of the website is the vulnrable opening since it's source code looked like this:
```
 <script>
   $(function() {
     $('#backLink').attr("href", (new URLSearchParams(window.location.search)).get('returnPath'));
   });
 </script>
```
Therefore, looking at the URL I changed the parameters of the return path using this payload:
```
returnPath=javascript:alert(document.domain)
```
And then the lab was marked as done.
