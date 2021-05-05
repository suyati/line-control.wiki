# LineControl Editor
LineControl allows you to add a beautiful, responsive and fast online Text Editor to your web application/site. LineControl is designed to work with Twitter Bootstrap and as a Jquery Plugin. To add the plugin to your project, just include the JS and CSS files to your HTML template:

<script src="editor.js"></script>
<link type="text/css" href="editor.css" rel="stylesheet"/>

and then in your script section just call:

    var editor = $("#placeHolder").Editor();

### Dependencies

LineControl is built as a JQuery Plugin and supports Jquery 2.1.0. LineControl is also built for responsiveness and uses Twitter Bootstrap and Font-Awesome icons to render its Interface. The following is required for your LineControl to function perfectly

    Jquery (2.1.0)
    Twitter Bootstrap (3.1.1)
    Font-Awesome (4.0.3)

### Browser Support

LineControl uses HTML5 for some of its functions to deliver a faster user experience. LineControl works well for most Modern browsers:

    Google Chrome
    Mozilla Firefox
    Safari
    Internet Explorer (>=10)

### Adding Custom Options

If you want to add custom Options to the editor just do:

    editor('createMenuItem', {"text": "TouchGlasses", //Text replaces icon if its not available
                          "icon":"fa fa-glass", //This is a Font-Awesome Icon 
                          "tooltip": "Touch Glasses",
                          "custom": function(button, parameters){ 
                                        //Your Custom Function.
                                      alert("Cheers!!!");
                                    },
                          "params": {'option1':"value1"} //Any custom parameters you want to pass
                                                           //to your custom function.
    });

### Show/Hide toolbar buttons

To hide one button, for example bold: 

    editor({"bold":false});

### Set Text

To set saved text back to the editor:

    editor("setText","my text");

### MySQL Integration (Posting and Getting for editing) by @KK4HFJ

`<script>`
	`$(document).ready(function() `
	`{`
	  `$("#txtEditor").Editor();`
	`});`
`</script>`

`<script>`
`function postText() {`
	`var contents = $("#txtEditor").Editor("getText");`
	
	
	`$.ajax({`
			`type : "POST",  //type of method`
			`url  : "contents_post.php",  //your page`
			`data : { contents : contents },// passing the values`
			`success: function(res){  `
					`window.location.href = "index.php";`
				`}`
		`});`
	`}`
`</script>`
		
		
<script>
function getText() {
	
	var id = document.getElementById("id").value;
	
	$.ajax({    //create an ajax request to display.php
        type: "GET",
        url: "contents_get.php?id="+id,             
        dataType: "html",   //expect html to be returned                
        success: function(response){                    
            $("#txtEditor").Editor("setText", response)	
            //alert(response);
        }

    });
		
		
	}
</script>

<button onclick="postText()">Submit</button>
	
	
<?php 
	
if ($action == 'edit'){
    echo '<script type="text/javascript">',
    'getText();',
    '</script>';
}
	
?>

### PHP:
contents_get.php
<?php

// Include config file
require_once "config.php";

$id = trim($_GET["id"]);


$sql = "select contents from initiatives WHERE id = '$id'";

$result = $link->query($sql);
	
	if ($result->num_rows > 0) {
		// output data of each row
		while($row = $result->fetch_assoc()) {
					
		echo $row["contents"];
					
		}
	}

?>

contents_post.php
<?php

// Include config file
require_once "config.php";


$contents = trim($_POST["contents"]);	

$sql = "INSERT into initiatives (contents) Values ('$contents')";
	
	if ($link->query($sql) === TRUE) {
	}

?>

### Authors and Contributors

LineControl is developed by Suyati Technologies. It is written and maintained by their Open Source Development Team:

    Krishnanunni P N (@kpnunni)
    Arun V B (@abalakrishnan)
    Naveen Bos TM (@naveenbos)
    Sujith Panikkam (@spanikkam)

### Support or Contact

Have Suggestions? Want to give us something to do? Contact us at : lcsupport@suyati.com