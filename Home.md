Welcome to the Unitrends.Appliance-API wiki! To go to the main page, click [here.](API-Document)

This wiki is written in markdown format.  It can be converted to pdf in the following way:

*  First, clone the wiki to get all .md files
```
git clone https://<your_username_here>@bitbucket.org/Unitrends/unitrends.appliance-api.git/wiki
```
Enter your username and password.

* Install pandoc on a Linux appliance or on Windows
```
yum install pandoc
```

pandoc must be version 1.10 or higher to process GitHub markdown tables.  I found a Windows version of pandoc, version 1.12 that works well.

* run makeit.bat on Windows (or equivalent shell script) to generate appliance-api.html

* Run pandoc to generate the html, order the document as you want.  makeit.bat orders the documents as they should be ordered.

```
pandoc API-Document.md Clients.md post_clients.md Backups.md post_backups.md > doc.html
```

* convert the html to pdf, using wkhtmltopdf
```
wkhtmltopdf appliance-api.html appliance-api.pdf
```

_note: pandoc is currently installed on 10.101.208.18 for use_

* create makeit.bat as follows as a Windows file:

```
<path to pandoc>\pandoc.exe --from=markdown --to=html --smart API-Document.md Alert.md
     Backups.md get_backups.md post_backups.md Clients.md get_clients.md post_clients.md
     Users.md get_users.md users_id.md > appliance-api.html

```

* Tips: ordering html file output.

The following tool can be used to order the individual HTML files for processing by wkhtmltopdf.  You can then on a UEB or RS system, _cat_ the files in this order to _doc.html_ and run wkhtmltopdf as outlined previously.

```
<?php

$filelist = scandir(".");
$resources = array();
$outlist = array();
var_dump($filelist);
foreach ($filelist as $file) {
	if (strstr($file, "get_") || strstr($file, "put_") ||
		strstr($file, "post_") || strstr($file, "delete_") ||
		($file == ".") || ($file == "..") ||
		(strstr($file,"process.php"))) {
		continue;
	}
	$resources[] = $file;
}

foreach ($resources as $resource) {
	$outlist[] = $resource;

	$tokens = explode('.', $resource);
	$token = $tokens[0];
	
	$i = 0;
	foreach ($filelist as $file) {
		var_dump("checking for " . $token . " in file " . $file);
		if (stristr($file, $token) && ($file != $resource)) {
			$outlist[] = $file;
			unset($filelist[$i]);
		}
		$i++;
	}
}
var_dump($outlist);

$out = implode($outlist, "\n");
file_put_contents("/tmp/file-order", $out);

?>
```

Next, create the html document by going to the directory where the html files are and using this command to create a large html document with page breaks between each page.

```
for i in `cat /tmp/file-order`;
   do echo '<div style="page-break-after: always">' >> /tmp/REST-9.0.html;
   cat $i >> /tmp/REST-9.0.html; echo '</div>' >> /tmp/REST-9.0.html;
done

```
Next, use wkhtmltopdf to convert the html to pdf. You can include a header on each PDF page by including it on the wkhtmltopdf command line:

```
wkhtmltopdf --toc --toc-depth 1 --toc-l1-font-size 10 --footer-html /tmp/footer.html /tmp/REST.html REST.pdf

```

Where the header /tmp/footer.html looks like this:

```
<html>
 <head>
  <script>
  function subst() {
    var vars={};
    var x=window.location.search.substring(1).split('&');
    for (var i in x) {var z=x[i].split('=',2);vars[z[0]] = unescape(z[1]);}
    var x=['frompage','topage','page','webpage','section','subsection','subsubsection'];
    for (var i in x) {
      var y = document.getElementsByClassName(x[i]);
      for (var j=0; j<y.length; ++j) y[j].textContent = vars[x[i]];
    }
  }
  </script>
  </head>
  <body style="border:0; margin:0 0 0 0;" onload="subst()">
   <table style="border-top: 1px solid black; width: 100%">
    <tr>
      <td class="section" style="font-size:10px;"></td>
      <td style="text-align:right;font-size:10px;">
        Page <span class="page"></span> of <span class="topage"></span>
      </td>
    </tr>
   </table>
   <br/>
  </body>
</html>



```

* A training video can be found at https://bitbucket.org/Unitrends/unitrends.appliance-api/downloads/API%20Training.mp4

* The slides that go with the video are at https://bitbucket.org/Unitrends/unitrends.appliance-api/downloads/REST%20APIs%20and%20Satori.pptx


