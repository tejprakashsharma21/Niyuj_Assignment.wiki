# que - how to automate when you dont find ID / 3 object with no id and similar classname

 ans-  for example we have-
     <div id="abc">
        <a href="/" class="Home" >Selenium</a>
        <a href="/" class="Home" >Selenium</a>
        <a href="/" class="Home" >Selenium</a>
    </div>




----------------------------------------------------
1st way-By using indexing
1-xpath for Selenium 001--> //div[@id='abc']/a[1]
2-xpath for Selenium 002--> //div[@id='abc']/a[2]
3-xpath for Selenium 003--> //div[@id='abc']/a[3]
---------------------------------------------------


2nd way-By using 3rd party party Tool(AutoIT)
step 1-import autoit
step 2-use some method like control_focus() ,control_send(),control_click() and win_wait()


----------------------------------------------------------






