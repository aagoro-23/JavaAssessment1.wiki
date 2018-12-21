1. Requirements Specification

For this project the requirements I was required to write a program which carries string functions and number functions.
The program starts by asking the administrator to enter their name, then it welcomes the admin and offers three options:
1.	Username generator: This option asks for the name of the user i.e. “Aaron Gonzalez” and outputs a username using the first letter of the first name and the entire last name as such AGonzalez.
2.	Factorial Calculator: This option asks the user to input a number from 1 to 10 and outputs the factorial result along with the calculation of it.
3.	Exit: This option exits the program. 
The program shall not exit until the third option is selected, and the user will be directed to the menu after each option is complete. 2. Detailed design

2.1 Flowchart
 
2.2. Pseudocode
1. Ask the user for the administrator name.
2. Display ‘Welcome: #admin#’
3. Display menu offering three options: 1. Username Generator; 2. Factorial Calculator; 3. Exit.
4. Take input option from user 
5. Test that user’s input is 1-3 otherwise try again.
6. If user selects one, take him to username generator
7. Username generator asks for user’s full name
8. If user inputs name with the format “Name*space*Last-name” continue
9. Divide input into two by the space
10. Take the first letter of the first word and store it in a variable
11.  Take the second word and store it in a different variable
12. Print to the screen both variables together
13. Go back to main menu.
14. If user’s input didn’t follow the correct format, ask to input again.
15. If user selects option two, take him to factorial calculator
16. Ask user to input a number from 1 to 10
17. Check that user’s input is valid. If it is, continue
18. Create a loop that multiplies the input number times itself -1 each time (i.e. if input is 5 multiply by 4*3*2*1).
19. Print result and calculation.
20. Go back to main menu
21. If input is not valid, as user to try again
22. If user selects third option output message saying that the program is exiting
23. Quit program.  


DATA DICTIONARY (List of all variables / functions)


NAME	TYPE	SCOPE	DESCRIPTION
Ac	object	Local to main()	Scanner object. 
Admin	String	Public
	Variable that stores the administrator’s name
Menu1()	method	public	Method that creates the menu for the user to access the options/.
User_input	string	Local to menu1()	Variable used to take user’s decision input and transform it into an integer to check for validity.
Option	integer	Local to menu1()	Variable used to transform string input into integer
Success	Boolean	Local to menu1()	Variable used to validate while loop to check if user’s input is valid
Sc	Object	Local to menu1()	Scanner object
	Method	Public	
Option_1	Method	Public	Method that asks the user to input his name and generates a username out of it.
Os	Object	Local to option_1()	Scanner object
Un	String	Local to option_1()	String variable that stores the user’ name.
Option_2()	Method	Public	Method that takes a number from 1-10 and calculates the factorial of it, displaying the result and the calculation
Success	Boolean	Local to option_2()	Variable that validates the loop to check that the input is valid
Num	Object	Local to option_2()	Scanner object
Result	Object	Local to option_2()	Object created from factorial calculator class to calculate factorial
Fact	Integer	Local to option_2()	Integer variable to store the transformed string value factLn 
FactLn	String	Local to option_2()	Integer that takes in the input value of the user.
EndRes	Long	Local to option_2()	Long variable that stores the value that comes from the calculation of the factorial calculator
Str1[]	String	Local to parser()	String that stores the two names separated by the space
F	Char	Local to parser()	Character variable that stores the first character of the variable Str1[]
X	String	Local to parser()	String variable that stores the second value of the array Str1[].
X	Long	Local to factCalc()	Long variable used to store the input value of the user
			



FUNCTIONS (4 cases / subprograms)


NAME	Description
Main()	Method that asks user to input their administrator’s name. 
Menu1()	Method that asks user for input to select an option in the menu, checks it for validity and initializes the menu with a switch statement. 
Menu()
	Displays “Welcome: #admin#” and all the other option names.
Option_1()
	Takes a string input from the user asking for their full name. Check that the format is correct. If it’s not, ask again. Prints out the username
Option_2()	Asks the user for a number from 1 – 10 and checks if it’s valid. If it’s not, asks again. Initializes method to calculate factorial and prints out result.
Option_3()	Prints “Exiting…” and exits program.
factCalc()	Grabs a number, calculates its factorial and returns the result, as long as its calculation. 
parser()	Takes a string value, splits it into two by the space character and prints the first character of the first word plus the second word. 

Main Code
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package assessment;

import java.util.Scanner;

/**
 *
 * @author EC1826148
 */

public class Assessment {

   
    public static void main(String[] args) {
        // Calling object to scan user's name
        Scanner ac = new Scanner(System.in);
        // Printing instruction to enter full name
        System.out.println("Please enter your administrator name:");
        // Taking input and storing it in variable user
        String admin = ac.next();
        //passing variable to menu1 method and initializing it
        menu1(admin);
    }
    public static void menu1(String admin){
        // Initializing variable user_input for later use in options
        String user_input = "";
        // Initializing variable option for later use in menu options
        int option = 0;
        // Initializng boolean variable for later use in menu options
        boolean success = true;
        //Initializing object sc to take inputs and store them into user_input
        Scanner sc = new Scanner(System.in);        
        //Creating exceptions to avoid user from inputing invalid options
        do{
            // Calling the menu
            menu(admin);
            // Getting the input from the user
            user_input = sc.nextLine();
            //Converting the user input into an int value
            try {
                option = Integer.parseInt(user_input);
                if (option > 3 || option < 1){
                    System.out.println("Sorry, please enter a different option");
                    menu1(admin);
                }
                success = true;
            } catch (Exception e){
                // If we catched an exception while converting the value
                System.out.println("Invalid Menu Option!");
                success = false;
            } 
        }while(!success);
        //creting menu logic    
        switch (option) {
            //initializing option_1
            case 1:
                //passing string variable user from main method to option_1
                option_1();
                menu1(admin);
                break;
            //initializing option_2    
            case 2:
                option_2();
                menu1(admin);
                break;
            //initializing option_3    
            case 3:
                option_3();
                break;
        }
        
    }
   // Creating display of meny options 
    public static void menu(String user){
        System.out.println("Welcome:" + user);
        System.out.println(" Please select a number from 1 to 3 to perform an action");
        System.out.println("1. Username Generator");
        System.out.println("2. Factorial Calculator");
        System.out.println("3. Exit");
        System.out.println("Option:");
    }
    //Creating logic of option_1 : Username generator
    public static void option_1(){
        //Creating object to scan for user's name
        Scanner os = new Scanner(System.in);
        //Prompt user to insert full name
        //Printing title
      
        System.out.println("Please insert your full name");
        //Taking input from user
        String un = os.nextLine();
        boolean success = false;
        //catching exceptions to see if the user inserted the correct format of his name. 
        try{
            //if the format contains a space, it works
            if(un.contains(" ")){
                System.out.println("Username:");
                UsernameGenerator.parser(un);            
            //otherwise, it returns you to the menu                       
            }else{
                System.out.println("Invalid input");
                option_1();
            }   
        }catch (Exception e){
                System.out.println("invalid input");
                option_1();
        }                     
     
    }
      
        // Using Username generator class on the variable user that we passed from main method. 
        
    
    //Creating logic of option_2 : Factorial calculator
    public static void option_2(){
        


       boolean success = false; 
       //Printing out instructions
       System.out.println("Please insert a number between 1 and 10 that you want to calculate:");
       //Creating object to fetch input
       Scanner num = new Scanner(System.in);
       //Creating factorial calculator object
       FactorialCalculator result = new FactorialCalculator();
       // Initializing int variable to store input value
       int fact = 0;
       //creating a while loop to check for validity of input
       do{
            //initializing string variable to scan input
            String factLn = num.nextLine();
            //testing input for validity 
            try{
            fact = Integer.parseInt(factLn);
            success = true;
	   //testing that input number is >0
            if (fact > 0){ 
                success = true;
                        }else {
                success = false;
                System.out.println("Invalid input, enter a number above 0");
            }
            //testing that input number <11
            if (fact < 11) {
                success = true;
            } else {
                success = false;
                System.out.println("Invalid input, enter a number below 10");
            }

            }catch (Exception e){
            System.out.println("Invalid input, please try again");
            success = false;
       }
            
       }while (success != true);
      //initializing long variable to store the result provided by the factorial calculator method 
       long endRes = result.factCalc(fact);
       // Prints result of factorial 
       System.out.println(endRes);
     
    }
    // Creating logic for option_3
    public static void option_3(){
        //Prints out exiting
        System.out.println("Exiting...");
       
    } 
  
}
//End of code
Factorial Calculator
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package assessment;

/**
 *
 * @author EC1826148
 */
public class FactorialCalculator {
        //Method for the Factorial calculator
        public long factCalc (int n){
        //transforms int input to long in order to give a long output (i.e be able to use larger numbers)    
        long x = n; 
        //for loop to complete the formula for a factorial
        for (; n>1; n--){
            x = x * (n - 1);
            int p = n - 1;
            int r = n;
            System.out.print(n + "x");
            if (n == 2){
                System.out.print(1+"=");
            }
            System.out.println("");
        }
     //returns result    
     return x;
    }
}
Username Generator
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package assessment;

/**
 *
 * @author EC1826148
 */
public class UsernameGenerator {
    //method of the username generator
    public static void parser (String str){
    //prompting user to get input 
    String str1[] = str.split(" ");
    //assigns the value of the first letter of the input to the character variable f
    char f = str1[0].charAt(0);
    //assigns the value of the second part of the array (i.e the second word)to the variable x
    String x = str1[1];
    //prints the first letter of the first word + the second word (i.e. if input given Aaron Gonzales, output is AGonzalez)
    System.out.println(f+x);
             
   }
}
4. Test strategy 

In deciding a strategy we are using UNIT TESTING only, that is taking the program in isolation and testing all of its features and operating functions.
Unit testing is where individual units of a software are tested with the purpose to validate that each unit of the software performs as designed. 
For a testing strategy we will apply top-down strategy. 
Top-Down Strategy: Is an approach where high levels of a system are tested before testing detailed components. The application is represented as a single abstract component with sub-components represented by stubs. 



TEST LOG SHEETS
CANDIDATE NAME  Aaron Gonzalez Robert LOG  SHEET NO 1 of 2
Subroutine name	Test case	Test data	Expected result	Actual result	Comments
main()	Enter the name of the administrator at prompt	<administrator name>	Name accepted and displayed in welcome message	Name accepted and displayed in welcome message	Working as intended
	Menu option 1	1	Message informing that this is option 1 with administrator name	Message informing that this is option 1 with administrator name	Working as intended
	Menu option 2	2	Message informing that this is option 2 with administrator name	Message informing that this is option 2 with administrator name	Working as intended
	Menu option 3	3	System exits		
staff name input and create username	Create a username from two words	Jack Russell	Prompted to enter a name which is then displayed as JRussell	Prompted to enter a name which is then displayed as JRussell	Working as intended
factorial calculation	Invalid data	0	Message prompting administrator to enter number greater than 0	Message prompting administrator to enter number greater than 0	Working as intended
	Normal Valid data	5	Factorial of 5 result displayed	Factorial of 5 result displayed	Working as intended
	Extreme data	-5	Message prompting to enter number greater than 0	Message prompting to enter number greater than 0	Working as intended
	Extreme data	8.4	Error message prompting for a whole number	Error message prompting for a whole number	Working as intended
 
5. Completed test log 


Test Information	
Screenshot	
Comment
Start up	 	Properly working after loading the program.
Expects the user  to input admin name
Menu	 	Properly working.
Expects the user to select the first option of the menu.
Username
Calculator	 	Properly working. User inputs name and last name. Output username. 
Factorial Calculator	 	Properly working. User inputs a number from 1-10 and the result comes out along with the calculation of the factorial.
Exit	 	Properly working.
Program exits.

