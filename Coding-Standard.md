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
