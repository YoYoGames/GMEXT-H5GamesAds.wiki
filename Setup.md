<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="Setup">Setup

1. Select HTML5 export<br>
      ![](images/SelectHTML5.png)

2. Build your project from within the IDE.<br>
      ![](images/Build.png)

3. Click the `Package as Zip` option and select an exporting path.<br>
      ![](images/BuildOption.png)

4. Locate the exported zip file, unpack it and move the `index.html` to file to the included files of your project.<br>
      ![](images/searchTheIndex.png)

5. Open the index and paste the following code between `</head>` and `<body>`:

```gml
   <script async
       data-ad-frequency-hint="30s"
       data-adbreak-test="on"
       src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=APPID"
       crossorigin="anonymous">
   </script>
   
   <script>
      window.adsbygoogle = window.adsbygoogle || [];
      var adBreak = adConfig = function(o) {adsbygoogle.push(o);}
      adConfig({preloadAdBreaks: 'on'});
   </script>
```

> **:information_source: NOTE**
>
> Replace &quot;APPID&quot; with your actual application ID.

6. Go to `Game Options -> Platform Settings -> HTML5 -> Advanced` and select the new index.html:<br>
      ![](images/SelectTheIndexInGM.png)

7. Your project is now ready to use the H5 Game Ads extension.


<br><br>

---