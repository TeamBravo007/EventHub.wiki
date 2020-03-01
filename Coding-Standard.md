To build an application, which is reliable, scalable and maintainable, it is important for the team to adopt  design techniques and good coding standards. The adoption of coding standard makes it easier to understand, develop and maintain the application. By following the right coding techniques at a granular level, the programmer can make the code more efficient and performance effective.

## By:
**Md. Riajul Alam Khan - 1713098642 (JAVA, HTML, CSS)                                                                   
  Md. Saiful Islam - 1721648642 (PHP, JQuery, XML)**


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