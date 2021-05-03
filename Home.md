Welcome to the cifojava2021-javase-1 wiki!

### WordsOpertations

just few exercises of strings: class operations and editing (subString, indexOf, length, etc)

### WordsOpertations2

refactor WordsOperations to emailManagement

### WordsOpertations3

create serveral classes to order emailManagement functinality:
>  * AccountCreation.java
>  * AccountDeleting.java
>  * AccountManagment.java
>  * AccountUpdating.java
>  * Init.java
>  * Utils.java

### WordsOpertations4

we define our inint as a kind of controller:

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


### WordsOpertations6


### WordsOpertations7


### WordsOpertations8


### WordsOpertations9





