To build an application, which is reliable, scalable and maintainable, it is important for the team to adopt  design techniques and good coding standards. The adoption of coding standard makes it easier to understand, develop and maintain the application. By following the right coding techniques at a granular level, the programmer can make the code more efficient and performance effective.

## By:
**Md. Riajul Alam Khan - 1713098642 (JAVA & HTML)                                                                   
  Md. Saiful Islam - 1721648642 (PHP & jQuery)**


## JAVA Coding Standard:

**Variables:** Variable name should be noun starting with lowercase letter. If it contains multiple word then every inner word should start with uppercase.
Eg: name, age, mobileNumber

**Classes:** Class name should be noun starting with uppercase letter. If it contains multiple word then every inner word should start with uppercase.
Eg: String, StringBuffer, Dog

**Interface:** Interface name should be adjective and starting with uppercase letter. If it contains multiple word then every inner word should start with uppercase.
Eg: Runnable, Serializable, Comparable

**Constants:** Numerical constants (literals) should not be coded directly, except for -1, 0, and 1. which can appear in a for loop as counter values. It should contain only uppercase. If it contains multiple word then words are separated with underscore (_) symbol. 

**Methods:** Method name should either be verb or verb noun combination starting with lower letter. If it contains multiple word then every inner word should start with uppercase.
Eg: print(), sleep(), setSalary()

**Getter Methods:** It should be public method. Their name should be prefixed with “get”. It should not take any argument.

Eg:                                                                                                                        
public class StudentBean{                                                                                                  
private String name;                                                                                                       
public String getName(){                                                                                                 
return name;                                                                                                            
}                                                                                                                       
}                                                                                                                     

**Setter Methods:**  It should be public method. Return Type should be void. Their name should be prefixed with “set”. It should take some argument.   
                                                                                             
Eg:                                                                                                                        
public class StudentBean{                                                                                                 
private String name;                                                                                                      
public void setName(String name){                                                                                         
this.name=name;                                                                                                         
}                                                                                                                     
}                                                                                                                      

**Loop Statements:**
**for loop:** A for statement should have the following form: 
                                                                                                                           
 for(int i=1;i<=10;i++){                                                                                                      
        System.out.println(i);                                                                                         
    }                                                                                                                      

**while loop:** A while statement should have the following form: 
                                                                                                                  
 int i=1;                                                                                                               
    while(i<=10){                                                                                                        
        System.out.println(i);                                                                                              
    i++;                                                                                                                   
    }                                                                                                                      

**do-while loop:** A do-while statement should have the following form: 
                                                                                                                           
 int i=1;                                                                                                                 
    do{                                                                                                                    
        System.out.println(i);                                                                                             
    i++;                                                                                                                   
    }while(i<=10);                                                                                                         

**Line Length:** Avoid lines longer than 80 characters. Because they are not handled well by many terminals and tools.


## HTML & CSS Coding standard:


**Validation:** All HTML pages should be verified against the W3C validator to ensure that the markup is well formed. It helps to weed out problems that are able to be tested via automation. 

**Document Type:** The type of the document should be declared in the first line of your document. If you want consistency with lower case tags, you can use.
Eg: <!DOCTYPE html> or <!doctype html>                                                                                

**Close all Elements:** All tags should be properly closed.
Eg:                                                                                           
<section>                                                                                                            
  <p>This is a paragraph.</p>                                                                                          
  <p>This is a paragraph.</p>                                                                                          
</section>                                                                                                           

**Attributes:** All attributes should written in lowercase.HTML allows mixing uppercase and lowercase letters in attribute names. But, lowercase looks cleaner and are easier to write.
Eg: <div class="menu">                                                                                                    

**Quotes:** According to the W3C specifications for XHTML, all attributes must have a value, and must use double or single quotes. 
Eg: <table class="striped">                                                                                             

**Blank Line:** Do not add blank lines without any reason. For readability, add blank lines to separate large or logical code blocks. For readability, add two spaces of indentation. Do not use the tab key.

**Indentation:** As with PHP, HTML indentation should always reflect logical structure. You should use tabs and not spaces. When mixing PHP and HTML together, indent PHP blocks to match the surrounding HTML code. Closing PHP blocks should match the same indentation level as the opening block.
Eg:                                                                                                    
<p>                                                                                                            
       Lorem ipsum                                                                                            
        <br> Dolor sit amet                                                                                      
</p>                                                                                                               

**Image Attribute:** Always add the alt attribute to images. This attribute is important when the image for some reason cannot be displayed. Also, always define image width and height.                                                         
Eg: <img src="html5.gif" alt="HTML5" style="width:128px;height:128px">                                                  

**Code Length:** Try to avoid code lines longer than 80 characters.

**Meta Data:** The <title> element is required in HTML. Make the title as meaningful as possible.                      
Eg:  <title>HTML Syntax and Coding Style</title>                                                                         
 
**Comments: **
Short comments should be written on one line.                           
Eg: <!-- This is a comment -->                                                          

Comments that spans more than one line, should be written like this:
                                                      
<!--                                                                     
  This is a long comment example. This is a long comment example.                                                              
  This is a long comment example. This is a long comment example.                                                            
-->           


## PHP Coding Standard      

PHP follows few rules and maintains its style of coding. As there are many coders and developers all over the world, so each of them can follow different coding styles and standards but this would have raised great confusion and difficulty for a developer to understand another developers code. It would have been hard to manage and store the code for future reference. Here is where the coding standards come into play. This not only makes a code easy to read but also makes the code very easy to refer in the future. This makes the code understandable and clearer to decipher, just like a blueprint. This also makes the code more formal and industry or software oriented. Below mentioned are few guidelines that one must follow in order to maintain the standard of PHP coding.

**1.	PHP tags:** One must use the PHP standard tags (), rather than the shorthand tags () to delimit the PHP code.

**2.	Commenting:** Use of standard C and C++ commenting style i.e., (//) – for single line and (/* */) – for multi-line, is highly encouraged and use of Python or Perl style of commenting i.e., (#), is discouraged.

**3.	Line length and Indentation:** It is a standard recommendation to not exceed more than 75-85 characters per line of code. One must not use tabs for indentation instead use 4 spaces as it is the standard indenting method in most of the programming languages.

**4.	Structuring the control flow statements:** The control flow or conditional statements must be written in such a way so that it could be differentiated from function call statements. While writing if, for, while, switch and other control flow statements there must be one space between the keyword and the opening parenthesis.
**Example:**

<?php 
  
$n = 5; 
if ($n > 0){ 
    echo "Positive"; 
} 
elseif ($n < 0){ 
    echo "Negative"; 
} 
else{ 
    echo "Zero"; 
} 
  
?> 


**5.	Function Calls:** While writing a function call statement, there must be no space between the function name and the opening parenthesis.
 
**Example:**

<?php 
echo testFunc(5, 6);  
function testFunc($num1, $num2) { 

 $val = $num1 + $num2;
 
   return $val; 
} 
  
?> 


**6.	Naming Variables :** Here are few conventions that one must follow in order to name the variables:

	~Use of lower case letters to name the variables.

	~Use of ‘_’ to separate the words in a variable.

	~Static variable names may be started with a letter‘s’.

	~Global variable names must start a with letter ‘g’.

	~Use of upper-case letters to define global constants with ‘_’ as a separator.

**7.       Block alignment:** Every block of code and curly braces must be aligned.

**8.       Short Functions:** All functions and methods must limit themselves to a single page and must not be lengthy.


**Note:** The above rules are provided just to make the code easily understandable and to manage the code easily. There will not be any specific error in case of violation of the rules mentioned above. However, it is highly recommended to follow the above convention to improve the overall quality of code from a developer’s perspective.


##jQuery C0ding Standard

 We provide all additional functionality as plugins.

General Rules
Use the short notation ($) to summon all jQuery methods:

$.browser.msie;
$('#test').ourMethod();
Don’t use the jQuery variable to summon methods.

When you create plugins, use the jQuery coding style. Functions follow the standard PHP guidelines.

$(window).myFunc();
myVar = 123;
Format inline JavaScript as follows:

<script type="text/javascript">
...
</script>
Try to keep inline JavaScript to a minimum. If you have to write logic in a template, then there is a problem with logic. Use inline JavaScript only to pass data from PHP to JavaScript.

Connect external scripts with the {script} Smarty function

{script src="js/core.js"}
If you must load an external script with JavaScript, use ONLY the $.getScript function—it is adjusted to track the loaded scripts and to work with namespaces and third-party libraries.

We store third-party JavaScript libraries in the js/lib directory. If we want to extend functionality, we write a wrapper like ceDialog.

Use full notation with the reference to document for the ready event, that is summoned when the document is loaded.

Right:

$(document).ready(function() {
    // do something
    });
or

$(function() {
      // do something
     });
Wrong:

$(function()), $(window).ready()
Features
Callbacks
Callbacks are used in AJAX requests and in many other places. If you want to pass a callback to the method of a particular object, use an anonymous function:

$.ceAjax('request', url, {callback: function() {
    obj.method();
}});

                                                
