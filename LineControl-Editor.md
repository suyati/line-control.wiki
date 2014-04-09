LineControl allows you to add a beautiful, responsive and fast online Text Editor to your web application/site. LineControl is designed to work with Twitter Bootstrap and as a Jquery Plugin. To add the plugin to your project, just include the JS and CSS files to your HTML template:

<script src="editor.js"></script>
<link type="text/css" href="editor.css" rel="stylesheet"/>

and then in your script section just call:

var editor = $("#placeHolder").Editor();

Dependencies

LineControl is built as a JQuery Plugin and supports Jquery 1.9.1. ST_Editor is also built for responsiveness and uses Twitter Bootstrap and Font-Awesome icons to render its Interface. The following is required for your ST_Editor to function perfectly

    Jquery (1.9.1)
    Twitter Bootstrap
    Font-Awesome

Browser Support

LineControl uses HTML5 for some of its functions to deliver a faster user experience. LineControl works well for most Modern browsers:

    Google Chrome
    Mozilla Firefox
    Safari
    Internet Explorer (>=10)

Adding Custom Options

If you want to add custom Options to the editor just do:

<div class="snippet-container"><div class="sh_default snippet-wrap"><div class="snippet-menu sh_sourceCode"><a class="snippet-window sh_url" href="#">pop-up</a><a class="snippet-text sh_url" href="#">text</a></div><pre class="shi_pre sh_javascript snippet-formatted sh_sourceCode"><ol class="snippet-num"><li><span class="sh_function">editor</span><span class="sh_symbol">(</span><span class="sh_string">'createMenuItem'</span><span class="sh_symbol">,</span> <span class="sh_cbracket">{</span><span class="sh_string">"text"</span><span class="sh_symbol">:</span> <span class="sh_string">"TouchGlasses"</span><span class="sh_symbol">,</span> <span class="sh_comment">//Text replaces icon if its not available</span></li><li>                          <span class="sh_string">"icon"</span><span class="sh_symbol">:</span><span class="sh_string">"icon icon-glass"</span><span class="sh_symbol">,</span> <span class="sh_comment">//This is a Font-Awesome Icon </span></li><li>                          <span class="sh_string">"tooltip"</span><span class="sh_symbol">:</span> <span class="sh_string">"Touch Glasses"</span><span class="sh_symbol">,</span></li><li>                          <span class="sh_string">"custom"</span><span class="sh_symbol">:</span> <span class="sh_keyword">function</span><span class="sh_symbol">(</span>button<span class="sh_symbol">,</span> parameters<span class="sh_symbol">)</span><span class="sh_cbracket">{</span> </li><li>                                        <span class="sh_comment">//Your Custom Function.</span></li><li>                                      <span class="sh_function">alert</span><span class="sh_symbol">(</span><span class="sh_string">"Cheers!!!"</span><span class="sh_symbol">);</span></li><li>                                    <span class="sh_cbracket">}</span><span class="sh_symbol">,</span></li><li>                          <span class="sh_string">"params"</span><span class="sh_symbol">:</span> <span class="sh_cbracket">{</span><span class="sh_string">'option1'</span><span class="sh_symbol">:</span><span class="sh_string">"value1"</span><span class="sh_cbracket">}</span> <span class="sh_comment">//Any custom parameters you want to pass</span></li><li>                                                           <span class="sh_comment">//to your custom function.</span></li><li> <span class="sh_cbracket">}</span><span class="sh_symbol">);</span></li></ol></pre><pre class="snippet-textonly sh_sourceCode" style="display:none;" tabindex="0" contenteditable="">editor('createMenuItem', {"text": "TouchGlasses", //Text replaces icon if its not available
                          "icon":"icon icon-glass", //This is a Font-Awesome Icon 
                          "tooltip": "Touch Glasses",
                          "custom": function(button, parameters){ 
                                        //Your Custom Function.
                                      alert("Cheers!!!");
                                    },
                          "params": {'option1':"value1"} //Any custom parameters you want to pass
                                                           //to your custom function.
 });</pre></div></div>

Read more about extending LineControl here
Authors and Contributors

LineControl is developed by Suyati Technologies. It is written and maintained by their Open Source Development Team:

    Krishnanunni P N (@kpnunni)
    Arun V B (@abalakrishnan)
    Naveen Bos TM (@naveenbos)
    Sujith Panikkam (@spanikkam)

Support or Contact

Have Suggestions? Want to give us something to do? Contact us at : support@suyati.com