Welcome to the cifojava2021-javase-1 wiki!

### WordsOpertations

just few exercises of strings: class operations and editing (subString, indexOf, length, etc)

### WordsOpertations2


refactor WordsOperations to emailManagement

### WordsOpertations3

create serveral classes to order emailManagement functionality:

>  * AccountCreation.java
>  * AccountDeleting.java
>  * AccountManagment.java
>  * AccountUpdating.java
>  * Init.java
>  * Utils.java

### WordsOpertations4

we define our **init** as a kind of controller that tells us what to execute and most important, the order of execution (sync):

`public class Init {
	// scope #1
	public static void main(String[] args) {

		// scope #2
		Scanner reader = new Scanner(System.in);
		
		System.out.println("Type user (name and surname) to create Account ...");
		String userToCreateAccount = reader.nextLine();
		
		String account = AccountManagment.createAccount(userToCreateAccount);
		
		//System.out.println(account);
		
		String user = Utils.fromStringToUser (account);
		String password = Utils.fromStringToPassword (account);
		
		boolean  isValidated  =  Login.validateAccount (reader, user, password);
		
		if (isValidated) {
			
			//to-do
			//AccountUpdating
			//AccountDeleting
			
			isValidated = false;
		} 
		
		System.out.println("\nBye bye my friend...");
		reader.close();
	}

	

}`

### WordsOpertations5

we implement login class and methods:

`String user = Utils.fromStringToUser (account);`
`String password = Utils.fromStringToPassword (account);`

### WordsOpertations6

we implement update class

### WordsOpertations7

we implement delete class

### WordsOpertations8

we migrate from `String` **account** (user, email and password) to `ArrayList<String>` **account**

we need to change some classes:

### WordsOpertations9

final writing, comments and create Controller class in order to clean Init class



