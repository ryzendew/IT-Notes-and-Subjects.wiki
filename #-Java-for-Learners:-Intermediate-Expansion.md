## Table of Contents
1. [**Full Program Examples**](#full-program-examples)
2. [**Object-Oriented Programming (OOP) Made Visual**](#object-oriented-programming-oop-made-visual)
3. [**Arrays and Collections**](#arrays-and-collections)
4. [**File Handling**](#file-handling)
5. [**Error Handling**](#error-handling)
6. [**Intermediate Project: Bank System**](#intermediate-project-bank-system)
7. [**Going Further: APIs & Libraries**](#going-further-apis--libraries)

---

## Full Program Examples

### Example 1: Complete Calculator Program
```java
// File: Calculator.java
// This is a COMPLETE, runnable program

// We need Scanner to read user input
import java.util.Scanner;

public class Calculator {
    
    // The main method - program starts here
    public static void main(String[] args) {
        
        // Create a Scanner to read from keyboard
        Scanner scanner = new Scanner(System.in);
        
        // Display welcome message
        System.out.println("=== JAVA CALCULATOR ===");
        System.out.println();
        
        // Main program loop - keeps running until user quits
        boolean keepRunning = true;
        while (keepRunning) {
            
            // Show menu options
            System.out.println("\n--- MENU ---");
            System.out.println("1. Add");
            System.out.println("2. Subtract");
            System.out.println("3. Multiply");
            System.out.println("4. Divide");
            System.out.println("5. Exit");
            System.out.print("Choose option (1-5): ");
            
            // Read user's choice
            int choice = scanner.nextInt();
            
            // Process the choice
            switch (choice) {
                case 1:  // Addition
                    doAddition(scanner);
                    break;
                    
                case 2:  // Subtraction
                    doSubtraction(scanner);
                    break;
                    
                case 3:  // Multiplication
                    doMultiplication(scanner);
                    break;
                    
                case 4:  // Division
                    doDivision(scanner);
                    break;
                    
                case 5:  // Exit
                    System.out.println("\nGoodbye! Thanks for using the calculator!");
                    keepRunning = false;  // This will exit the loop
                    break;
                    
                default:  // Invalid choice
                    System.out.println("Invalid choice! Please enter 1-5.");
            }
        }
        
        // Close the scanner (good practice!)
        scanner.close();
    }
    
    // METHOD: Handles addition
    // static means: belongs to Calculator class, not a specific object
    public static void doAddition(Scanner scanner) {
        System.out.println("\n--- ADDITION ---");
        System.out.print("Enter first number: ");
        double num1 = scanner.nextDouble();
        
        System.out.print("Enter second number: ");
        double num2 = scanner.nextDouble();
        
        double result = num1 + num2;
        System.out.println("Result: " + num1 + " + " + num2 + " = " + result);
    }
    
    // METHOD: Handles subtraction
    public static void doSubtraction(Scanner scanner) {
        System.out.println("\n--- SUBTRACTION ---");
        System.out.print("Enter first number: ");
        double num1 = scanner.nextDouble();
        
        System.out.print("Enter second number: ");
        double num2 = scanner.nextDouble();
        
        double result = num1 - num2;
        System.out.println("Result: " + num1 + " - " + num2 + " = " + result);
    }
    
    // METHOD: Handles multiplication
    public static void doMultiplication(Scanner scanner) {
        System.out.println("\n--- MULTIPLICATION ---");
        System.out.print("Enter first number: ");
        double num1 = scanner.nextDouble();
        
        System.out.print("Enter second number: ");
        double num2 = scanner.nextDouble();
        
        double result = num1 * num2;
        System.out.println("Result: " + num1 + " × " + num2 + " = " + result);
    }
    
    // METHOD: Handles division (with error checking!)
    public static void doDivision(Scanner scanner) {
        System.out.println("\n--- DIVISION ---");
        System.out.print("Enter numerator: ");
        double numerator = scanner.nextDouble();
        
        System.out.print("Enter denominator: ");
        double denominator = scanner.nextDouble();
        
        // Check for division by zero
        if (denominator == 0) {
            System.out.println("ERROR: Cannot divide by zero!");
        } else {
            double result = numerator / denominator;
            System.out.println("Result: " + numerator + " ÷ " + denominator + " = " + result);
        }
    }
}
```

**To Run This:**
1. Save as `Calculator.java`
2. Compile: `javac Calculator.java`
3. Run: `java Calculator`
4. Follow the menu prompts!

---

## Object-Oriented Programming (OOP) Made Visual

### OOP Analogy: The Car Factory
Think of OOP like building cars:
- **Class** = Blueprint for a car
- **Object** = Actual car made from blueprint
- **Properties** = Color, model, speed
- **Methods** = Drive(), brake(), honk()
- **Constructor** = Factory assembly line

### Example 2: Bank Account System
```java
// File: BankAccount.java
// This is a CLASS - a blueprint for bank accounts

public class BankAccount {
    // ========== PROPERTIES (also called fields or attributes) ==========
    // These store the data for each account
    
    private String accountNumber;  // Each account has unique number
    private String ownerName;      // Name of account owner
    private double balance;        // Current money in account
    private double interestRate;   // Annual interest rate (e.g., 0.05 = 5%)
    
    // ========== CONSTRUCTOR ==========
    // Special method that runs WHEN OBJECT IS CREATED
    // Think: Assembly line that sets up a new account
    
    public BankAccount(String accountNumber, String ownerName, 
                       double initialDeposit, double interestRate) {
        
        // "this" refers to THIS object being created
        this.accountNumber = accountNumber;
        this.ownerName = ownerName;
        this.balance = initialDeposit;
        this.interestRate = interestRate;
        
        System.out.println("New account created for " + ownerName);
        System.out.println("Account #: " + accountNumber);
        System.out.println("Initial balance: $" + initialDeposit);
    }
    
    // ========== METHODS ==========
    // Actions the account can perform
    
    // Deposit money
    public void deposit(double amount) {
        if (amount > 0) {
            balance = balance + amount;
            System.out.println("Deposited: $" + amount);
            System.out.println("New balance: $" + balance);
        } else {
            System.out.println("Deposit amount must be positive!");
        }
    }
    
    // Withdraw money (with overdraft check)
    public void withdraw(double amount) {
        if (amount > 0) {
            if (amount <= balance) {
                balance = balance - amount;
                System.out.println("Withdrew: $" + amount);
                System.out.println("New balance: $" + balance);
            } else {
                System.out.println("Insufficient funds!");
                System.out.println("Available: $" + balance);
                System.out.println("Attempted: $" + amount);
            }
        } else {
            System.out.println("Withdrawal amount must be positive!");
        }
    }
    
    // Add interest for one year
    public void addAnnualInterest() {
        double interest = balance * interestRate;
        balance = balance + interest;
        System.out.println("Interest added: $" + interest);
        System.out.println("New balance: $" + balance);
    }
    
    // Transfer to another account
    public void transferTo(BankAccount otherAccount, double amount) {
        System.out.println("\n=== TRANSFER ===");
        System.out.println("From: " + this.ownerName);
        System.out.println("To: " + otherAccount.ownerName);
        System.out.println("Amount: $" + amount);
        
        if (this.balance >= amount) {
            this.withdraw(amount);        // Take from this account
            otherAccount.deposit(amount); // Add to other account
            System.out.println("Transfer successful!");
        } else {
            System.out.println("Transfer failed: insufficient funds.");
        }
    }
    
    // ========== GETTER METHODS ==========
    // Allow safe access to private properties
    
    public double getBalance() {
        return balance;
    }
    
    public String getAccountNumber() {
        return accountNumber;
    }
    
    public String getOwnerName() {
        return ownerName;
    }
    
    // ========== DISPLAY METHOD ==========
    // Shows account summary
    
    public void displayAccountInfo() {
        System.out.println("\n=== ACCOUNT SUMMARY ===");
        System.out.println("Account #: " + accountNumber);
        System.out.println("Owner: " + ownerName);
        System.out.println("Balance: $" + balance);
        System.out.println("Interest Rate: " + (interestRate * 100) + "%");
    }
}

// ========== SEPARATE FILE: BankTest.java ==========
// This file USES the BankAccount class

public class BankTest {
    public static void main(String[] args) {
        System.out.println("=== BANK SYSTEM DEMO ===\n");
        
        // Create FIRST bank account object
        // Using the constructor we defined
        BankAccount aliceAccount = new BankAccount(
            "ACC001",           // accountNumber
            "Alice Johnson",    // ownerName
            1000.00,           // initialDeposit
            0.05               // interestRate (5%)
        );
        
        // Create SECOND bank account object
        BankAccount bobAccount = new BankAccount(
            "ACC002",
            "Bob Smith",
            500.00,
            0.03               // 3% interest
        );
        
        // === USE THE ACCOUNTS ===
        
        // Show initial state
        aliceAccount.displayAccountInfo();
        bobAccount.displayAccountInfo();
        
        // Perform transactions on Alice's account
        System.out.println("\n--- Alice's Transactions ---");
        aliceAccount.deposit(250.00);
        aliceAccount.withdraw(100.00);
        
        // Try to withdraw too much
        aliceAccount.withdraw(2000.00);  // Should fail!
        
        // Transfer from Alice to Bob
        aliceAccount.transferTo(bobAccount, 300.00);
        
        // Add interest to both accounts
        System.out.println("\n--- Annual Interest ---");
        aliceAccount.addAnnualInterest();
        bobAccount.addAnnualInterest();
        
        // Final balances
        System.out.println("\n=== FINAL BALANCES ===");
        System.out.println("Alice: $" + aliceAccount.getBalance());
        System.out.println("Bob: $" + bobAccount.getBalance());
    }
}
```

**Key OOP Concepts Illustrated:**
- **Encapsulation**: Data (`balance`) is private, accessed via methods
- **Abstraction**: User doesn't see internal calculations
- **Objects**: `aliceAccount` and `bobAccount` are separate instances
- **Methods**: Actions the objects can perform

---

## Arrays and Collections

### Arrays: Like a numbered list of boxes

```java
// File: ArrayExamples.java

public class ArrayExamples {
    public static void main(String[] args) {
        
        System.out.println("=== ARRAY BASICS ===\n");
        
        // ========== CREATING ARRAYS ==========
        
        // Method 1: Declare, then create, then fill
        int[] testScores;               // DECLARE an array
        testScores = new int[5];        // CREATE array with 5 slots
        
        // Fill the array (indexes start at 0!)
        testScores[0] = 95;  // First student's score
        testScores[1] = 87;  // Second student
        testScores[2] = 92;
        testScores[3] = 78;
        testScores[4] = 88;  // Fifth student
        
        // Method 2: Declare and fill in one line
        String[] studentNames = {"Alice", "Bob", "Charlie", "Diana", "Eve"};
        
        // Method 3: Array of objects
        BankAccount[] accounts = new BankAccount[3];
        accounts[0] = new BankAccount("ACC100", "John", 1000, 0.05);
        accounts[1] = new BankAccount("ACC101", "Jane", 2000, 0.04);
        accounts[2] = new BankAccount("ACC102", "Jim", 1500, 0.03);
        
        // ========== WORKING WITH ARRAYS ==========
        
        // 1. Access elements
        System.out.println("First student: " + studentNames[0]);
        System.out.println("Third test score: " + testScores[2]);
        
        // 2. Get array length
        System.out.println("\nNumber of students: " + studentNames.length);
        
        // 3. Loop through array (FOR loop)
        System.out.println("\n--- All Test Scores ---");
        for (int i = 0; i < testScores.length; i++) {
            System.out.println("Student " + (i + 1) + ": " + testScores[i]);
        }
        
        // 4. Enhanced FOR loop (for-each)
        System.out.println("\n--- All Student Names ---");
        for (String name : studentNames) {
            System.out.println("Student: " + name);
        }
        
        // 5. Sum all scores
        int total = 0;
        for (int score : testScores) {
            total += score;
        }
        double average = (double) total / testScores.length;
        System.out.println("\nAverage score: " + average);
        
        // ========== 2D ARRAYS (TABLES/MATRICES) ==========
        
        System.out.println("\n=== 2D ARRAYS (Like a Spreadsheet) ===\n");
        
        // Create a 3x3 tic-tac-toe board
        char[][] ticTacToe = new char[3][3];
        
        // Fill the board
        ticTacToe[0][0] = 'X';  // Row 0, Column 0
        ticTacToe[0][1] = 'O';
        ticTacToe[0][2] = 'X';
        ticTacToe[1][0] = 'O';
        ticTacToe[1][1] = 'X';
        ticTacToe[1][2] = 'O';
        ticTacToe[2][0] = 'X';
        ticTacToe[2][1] = 'O';
        ticTacToe[2][2] = 'X';
        
        // Display the board
        System.out.println("Tic-Tac-Toe Board:");
        for (int row = 0; row < 3; row++) {
            for (int col = 0; col < 3; col++) {
                System.out.print(ticTacToe[row][col] + " ");
            }
            System.out.println();  // New line after each row
        }
        
        // ========== ARRAY OF OBJECTS EXAMPLE ==========
        
        System.out.println("\n=== Bank Account Array ===\n");
        
        BankAccount[] allAccounts = {
            new BankAccount("A100", "Alice", 1000, 0.05),
            new BankAccount("A101", "Bob", 2000, 0.04),
            new BankAccount("A102", "Charlie", 1500, 0.03)
        };
        
        // Deposit to all accounts
        for (BankAccount account : allAccounts) {
            account.deposit(100);
        }
        
        // Find account with highest balance
        BankAccount richestAccount = allAccounts[0];
        for (BankAccount account : allAccounts) {
            if (account.getBalance() > richestAccount.getBalance()) {
                richestAccount = account;
            }
        }
        
        System.out.println("\nRichest account holder: " + 
                          richestAccount.getOwnerName() +
                          " ($" + richestAccount.getBalance() + ")");
    }
}
```

### ArrayList: Flexible arrays that grow automatically

```java
// File: ArrayListExamples.java
import java.util.ArrayList;  // Need to import
import java.util.Collections; // For sorting

public class ArrayListExamples {
    public static void main(String[] args) {
        
        System.out.println("=== ARRAYLIST EXAMPLES ===\n");
        
        // Create ArrayList (specify type in angle brackets)
        ArrayList<String> shoppingList = new ArrayList<>();
        
        // ========== ADDING ELEMENTS ==========
        
        shoppingList.add("Milk");
        shoppingList.add("Eggs");
        shoppingList.add("Bread");
        shoppingList.add("Coffee");
        
        System.out.println("Shopping List: " + shoppingList);
        System.out.println("Number of items: " + shoppingList.size());
        
        // Add at specific position
        shoppingList.add(1, "Butter");  // Adds at index 1
        System.out.println("\nAfter adding Butter: " + shoppingList);
        
        // ========== ACCESSING ELEMENTS ==========
        
        System.out.println("\nFirst item: " + shoppingList.get(0));
        System.out.println("Last item: " + shoppingList.get(shoppingList.size() - 1));
        
        // ========== MODIFYING ELEMENTS ==========
        
        shoppingList.set(2, "Organic Eggs");  // Change index 2
        System.out.println("\nModified list: " + shoppingList);
        
        // ========== REMOVING ELEMENTS ==========
        
        shoppingList.remove("Bread");  // Remove by value
        System.out.println("\nAfter removing Bread: " + shoppingList);
        
        shoppingList.remove(0);  // Remove by index
        System.out.println("After removing first item: " + shoppingList);
        
        // ========== SEARCHING ==========
        
        if (shoppingList.contains("Coffee")) {
            System.out.println("\nWe need coffee!");
        }
        
        int coffeeIndex = shoppingList.indexOf("Coffee");
        System.out.println("Coffee is at index: " + coffeeIndex);
        
        // ========== SORTING ==========
        
        Collections.sort(shoppingList);
        System.out.println("\nSorted list: " + shoppingList);
        
        // ========== ITERATION ==========
        
        System.out.println("\n--- Iterating with for-each ---");
        for (String item : shoppingList) {
            System.out.println("Don't forget: " + item);
        }
        
        // ========== ARRAYLIST OF OBJECTS ==========
        
        ArrayList<BankAccount> bankAccounts = new ArrayList<>();
        
        bankAccounts.add(new BankAccount("B001", "Alice", 1000, 0.05));
        bankAccounts.add(new BankAccount("B002", "Bob", 2000, 0.04));
        bankAccounts.add(new BankAccount("B003", "Charlie", 1500, 0.03));
        
        System.out.println("\n=== Bank Accounts in ArrayList ===");
        for (BankAccount account : bankAccounts) {
            account.displayAccountInfo();
        }
        
        // Find account by owner name
        String searchName = "Bob";
        for (BankAccount account : bankAccounts) {
            if (account.getOwnerName().equals(searchName)) {
                System.out.println("\nFound account for " + searchName + ":");
                account.displayAccountInfo();
                break;
            }
        }
        
        // ========== CLEARING ==========
        
        shoppingList.clear();
        System.out.println("\nCleared shopping list. Size: " + shoppingList.size());
        
        if (shoppingList.isEmpty()) {
            System.out.println("Shopping list is empty!");
        }
    }
}
```

---

## File Handling

```java
// File: FileExamples.java
import java.io.*;  // Import all input/output classes
import java.util.Scanner;

public class FileExamples {
    public static void main(String[] args) {
        
        System.out.println("=== FILE HANDLING EXAMPLES ===\n");
        
        // ========== WRITING TO A FILE ==========
        
        try {
            // Create FileWriter (true = append mode, false = overwrite)
            FileWriter writer = new FileWriter("diary.txt", false);
            
            writer.write("=== MY PERSONAL DIARY ===\n");
            writer.write("Date: 2024-03-15\n");
            writer.write("Today I learned Java file handling!\n");
            writer.write("It's actually pretty cool.\n");
            writer.write("Mood: Excited!\n");
            
            writer.close();  // IMPORTANT: Always close the file!
            
            System.out.println("Successfully wrote to diary.txt");
            
        } catch (IOException e) {
            System.out.println("Error writing file: " + e.getMessage());
        }
        
        // ========== READING FROM A FILE ==========
        
        System.out.println("\n--- Reading file with Scanner ---");
        
        try {
            File file = new File("diary.txt");
            Scanner fileScanner = new Scanner(file);
            
            int lineNumber = 1;
            while (fileScanner.hasNextLine()) {
                String line = fileScanner.nextLine();
                System.out.println("Line " + lineNumber + ": " + line);
                lineNumber++;
            }
            
            fileScanner.close();
            
        } catch (FileNotFoundException e) {
            System.out.println("File not found: " + e.getMessage());
        }
        
        // ========== APPENDING TO A FILE ==========
        
        System.out.println("\n--- Appending to diary ---");
        
        try {
            FileWriter writer = new FileWriter("diary.txt", true);  // true = append
            
            writer.write("\n=== NEXT DAY ===\n");
            writer.write("Date: 2024-03-16\n");
            writer.write("Today I'm working on arrays.\n");
            writer.write("I built a bank account system!\n");
            
            writer.close();
            
            System.out.println("Appended new entry to diary.txt");
            
        } catch (IOException e) {
            System.out.println("Error appending to file: " + e.getMessage());
        }
        
        // ========== READING WITH BUFFERED READER (FASTER) ==========
        
        System.out.println("\n--- Reading with BufferedReader ---");
        
        try {
            BufferedReader reader = new BufferedReader(new FileReader("diary.txt"));
            
            String line;
            System.out.println("\nFull diary contents:");
            System.out.println("======================");
            
            while ((line = reader.readLine()) != null) {
                System.out.println(line);
            }
            
            reader.close();
            
        } catch (IOException e) {
            System.out.println("Error reading file: " + e.getMessage());
        }
        
        // ========== FILE INFORMATION ==========
        
        File diaryFile = new File("diary.txt");
        
        System.out.println("\n=== File Information ===");
        System.out.println("File name: " + diaryFile.getName());
        System.out.println("Absolute path: " + diaryFile.getAbsolutePath());
        System.out.println("File size: " + diaryFile.length() + " bytes");
        System.out.println("Can read: " + diaryFile.canRead());
        System.out.println("Can write: " + diaryFile.canWrite());
        System.out.println("Exists: " + diaryFile.exists());
        
        // ========== PRACTICAL EXAMPLE: TODO LIST MANAGER ==========
        
        System.out.println("\n=== TODO List Example ===\n");
        
        // Initialize todo list
        ArrayList<String> todoList = new ArrayList<>();
        
        // Load existing todos from file (if it exists)
        try {
            File todoFile = new File("todo.txt");
            if (todoFile.exists()) {
                Scanner todoScanner = new Scanner(todoFile);
                while (todoScanner.hasNextLine()) {
                    String todo = todoScanner.nextLine();
                    if (!todo.trim().isEmpty()) {
                        todoList.add(todo);
                    }
                }
                todoScanner.close();
                System.out.println("Loaded " + todoList.size() + " existing todos");
            }
        } catch (FileNotFoundException e) {
            System.out.println("No existing todo file. Starting fresh.");
        }
        
        // Add some sample todos if empty
        if (todoList.isEmpty()) {
            todoList.add("Learn Java file handling");
            todoList.add("Build a bank system");
            todoList.add("Practice arrays");
        }
        
        // Display current todos
        System.out.println("\nCurrent TODO List:");
        for (int i = 0; i < todoList.size(); i++) {
            System.out.println((i + 1) + ". " + todoList.get(i));
        }
        
        // Add a new todo
        todoList.add("Complete file examples");
        
        // Save todos to file
        try {
            FileWriter todoWriter = new FileWriter("todo.txt");
            for (String todo : todoList) {
                todoWriter.write(todo + "\n");
            }
            todoWriter.close();
            System.out.println("\nSaved " + todoList.size() + " todos to todo.txt");
        } catch (IOException e) {
            System.out.println("Error saving todos: " + e.getMessage());
        }
    }
}
```

---

## Error Handling

```java
// File: ErrorHandlingExamples.java
import java.util.InputMismatchException;
import java.util.Scanner;

public class ErrorHandlingExamples {
    public static void main(String[] args) {
        
        System.out.println("=== ERROR HANDLING (TRY-CATCH) ===\n");
        
        Scanner scanner = new Scanner(System.in);
        
        // ========== EXAMPLE 1: DIVISION BY ZERO ==========
        
        System.out.println("--- Example 1: Safe Division ---");
        
        try {
            System.out.print("Enter numerator: ");
            int num1 = scanner.nextInt();
            
            System.out.print("Enter denominator: ");
            int num2 = scanner.nextInt();
            
            int result = num1 / num2;
            System.out.println("Result: " + num1 + " / " + num2 + " = " + result);
            
        } catch (ArithmeticException e) {
            System.out.println("ERROR: Cannot divide by zero!");
            System.out.println("Details: " + e.getMessage());
            
        } catch (InputMismatchException e) {
            System.out.println("ERROR: Please enter valid integers!");
            scanner.nextLine();  // Clear invalid input
            
        } finally {
            System.out.println("Division operation complete.");
        }
        
        // ========== EXAMPLE 2: ARRAY BOUNDS ==========
        
        System.out.println("\n--- Example 2: Array Access ---");
        
        int[] numbers = {10, 20, 30, 40, 50};
        
        try {
            System.out.print("Enter index to access (0-4): ");
            int index = scanner.nextInt();
            
            System.out.println("Value at index " + index + ": " + numbers[index]);
            
        } catch (ArrayIndexOutOfBoundsException e) {
            System.out.println("ERROR: Index out of bounds! Must be 0-4.");
            
        } catch (InputMismatchException e) {
            System.out.println("ERROR: Please enter a valid number!");
            scanner.nextLine();
        }
        
        // ========== EXAMPLE 3: MULTIPLE CATCH BLOCKS ==========
        
        System.out.println("\n--- Example 3: Multiple Error Types ---");
        
        try {
            System.out.println("Performing complex operation...");
            
            // Simulate different possible errors
            System.out.print("Enter operation (1=divide, 2=parse, 3=custom): ");
            int operation = scanner.nextInt();
            
            switch (operation) {
                case 1:
                    // Division by zero
                    int x = 10 / 0;
                    break;
                    
                case 2:
                    // Number format exception
                    String text = "abc";
                    int num = Integer.parseInt(text);
                    break;
                    
                case 3:
                    // Custom exception
                    throw new IllegalArgumentException("Custom error message!");
                    
                default:
                    System.out.println("Valid operation selected.");
            }
            
        } catch (ArithmeticException e) {
            System.out.println("Math error: " + e.getMessage());
            
        } catch (NumberFormatException e) {
            System.out.println("Format error: " + e.getMessage());
            
        } catch (IllegalArgumentException e) {
            System.out.println("Argument error: " + e.getMessage());
            
        } catch (Exception e) {
            // Catch-all for any other exception
            System.out.println("General error: " + e.getClass().getName());
            System.out.println("Message: " + e.getMessage());
        }
        
        // ========== EXAMPLE 4: CUSTOM EXCEPTIONS ==========
        
        System.out.println("\n--- Example 4: Custom Exceptions ---");
        
        try {
            System.out.print("Enter age: ");
            int age = scanner.nextInt();
            
            validateAge(age);
            System.out.println("Age is valid!");
            
        } catch (InvalidAgeException e) {
            System.out.println("Age validation failed: " + e.getMessage());
            
        } catch (InputMismatchException e) {
            System.out.println("Please enter a valid number!");
            scanner.nextLine();
        }
        
        // ========== EXAMPLE 5: RESOURCE MANAGEMENT ==========
        
        System.out.println("\n--- Example 5: Try-with-Resources ---");
        
        // try-with-resources automatically closes resources
        try (Scanner fileScanner = new Scanner(new File("diary.txt"))) {
            
            System.out.println("Reading file with auto-close:");
            while (fileScanner.hasNextLine()) {
                System.out.println(fileScanner.nextLine());
            }
            
        } catch (FileNotFoundException e) {
            System.out.println("File not found: diary.txt");
            System.out.println("Create it first by running FileExamples.java");
            
        }  // No need to close scanner - it's done automatically!
        
        scanner.close();
        System.out.println("\n=== Error handling examples complete! ===");
    }
    
    // ========== CUSTOM EXCEPTION CLASS ==========
    
    // Define our own exception type
    static class InvalidAgeException extends Exception {
        public InvalidAgeException(String message) {
            super(message);
        }
    }
    
    // Method that throws our custom exception
    static void validateAge(int age) throws InvalidAgeException {
        if (age < 0) {
            throw new InvalidAgeException("Age cannot be negative!");
        }
        if (age > 150) {
            throw new InvalidAgeException("Age seems unrealistic!");
        }
        if (age < 18) {
            throw new InvalidAgeException("Must be 18 or older!");
        }
    }
}
```

---

## Intermediate Project: Bank System

```java
// File: BankingSystem.java
import java.io.*;
import java.util.*;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;

// ========== MAIN CLASS ==========

public class BankingSystem {
    
    private static ArrayList<BankAccount> accounts = new ArrayList<>();
    private static Scanner scanner = new Scanner(System.in);
    private static final String DATA_FILE = "bank_data.txt";
    
    public static void main(String[] args) {
        System.out.println("=== WELCOME TO JAVA BANK ===\n");
        
        // Load existing accounts from file
        loadAccounts();
        
        boolean running = true;
        
        while (running) {
            displayMainMenu();
            int choice = getIntInput("Enter choice: ");
            
            switch (choice) {
                case 1:
                    createNewAccount();
                    break;
                case 2:
                    performDeposit();
                    break;
                case 3:
                    performWithdrawal();
                    break;
                case 4:
                    performTransfer();
                    break;
                case 5:
                    viewAccountDetails();
                    break;
                case 6:
                    listAllAccounts();
                    break;
                case 7:
                    deleteAccount();
                    break;
                case 8:
                    addInterestToAll();
                    break;
                case 9:
                    running = false;
                    break;
                default:
                    System.out.println("Invalid choice! Please try again.");
            }
            
            // Save after each operation
            saveAccounts();
        }
        
        System.out.println("\nThank you for using Java Bank!");
        scanner.close();
    }
    
    // ========== DISPLAY METHODS ==========
    
    private static void displayMainMenu() {
        System.out.println("\n=== MAIN MENU ===");
        System.out.println("1. Create New Account");
        System.out.println("2. Deposit Money");
        System.out.println("3. Withdraw Money");
        System.out.println("4. Transfer Funds");
        System.out.println("5. View Account Details");
        System.out.println("6. List All Accounts");
        System.out.println("7. Delete Account");
        System.out.println("8. Add Annual Interest (All Accounts)");
        System.out.println("9. Exit");
        System.out.println("==================");
    }
    
    // ========== ACCOUNT CREATION ==========
    
    private static void createNewAccount() {
        System.out.println("\n=== CREATE NEW ACCOUNT ===");
        
        String accountNumber = generateAccountNumber();
        System.out.println("Generated Account #: " + accountNumber);
        
        System.out.print("Enter customer name: ");
        String name = scanner.nextLine();
        
        double initialDeposit = getDoubleInput("Enter initial deposit: $");
        
        double interestRate = getDoubleInput("Enter annual interest rate (%): ") / 100.0;
        
        // Create and add account
        BankAccount newAccount = new BankAccount(accountNumber, name, initialDeposit, interestRate);
        accounts.add(newAccount);
        
        // Log transaction
        logTransaction(accountNumber, "ACCOUNT_CREATION", initialDeposit, initialDeposit);
        
        System.out.println("\nAccount created successfully!");
        newAccount.displayAccountInfo();
    }
    
    private static String generateAccountNumber() {
        // Simple account number generator
        LocalDateTime now = LocalDateTime.now();
        DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyyyMMddHHmmss");
        return "ACC" + now.format(formatter);
    }
    
    // ========== TRANSACTION METHODS ==========
    
    private static void performDeposit() {
        System.out.println("\n=== DEPOSIT MONEY ===");
        
        BankAccount account = findAccount();
        if (account == null) return;
        
        double amount = getDoubleInput("Enter deposit amount: $");
        double oldBalance = account.getBalance();
        
        account.deposit(amount);
        
        // Log transaction
        logTransaction(account.getAccountNumber(), "DEPOSIT", amount, account.getBalance());
        
        System.out.println("Deposit completed!");
        System.out.println("Old balance: $" + oldBalance);
        System.out.println("New balance: $" + account.getBalance());
    }
    
    private static void performWithdrawal() {
        System.out.println("\n=== WITHDRAW MONEY ===");
        
        BankAccount account = findAccount();
        if (account == null) return;
        
        double amount = getDoubleInput("Enter withdrawal amount: $");
        double oldBalance = account.getBalance();
        
        account.withdraw(amount);
        
        // Log transaction
        logTransaction(account.getAccountNumber(), "WITHDRAWAL", amount, account.getBalance());
    }
    
    private static void performTransfer() {
        System.out.println("\n=== TRANSFER FUNDS ===");
        
        System.out.println("FROM ACCOUNT:");
        BankAccount fromAccount = findAccount();
        if (fromAccount == null) return;
        
        System.out.println("\nTO ACCOUNT:");
        BankAccount toAccount = findAccount();
        if (toAccount == null) return;
        
        if (fromAccount.getAccountNumber().equals(toAccount.getAccountNumber())) {
            System.out.println("Cannot transfer to the same account!");
            return;
        }
        
        double amount = getDoubleInput("Enter transfer amount: $");
        
        // Record balances before transfer
        double fromOldBalance = fromAccount.getBalance();
        double toOldBalance = toAccount.getBalance();
        
        // Perform transfer
        fromAccount.transferTo(toAccount, amount);
        
        // Log transactions
        logTransaction(fromAccount.getAccountNumber(), "TRANSFER_OUT", amount, fromAccount.getBalance());
        logTransaction(toAccount.getAccountNumber(), "TRANSFER_IN", amount, toAccount.getBalance());
    }
    
    // ========== ACCOUNT MANAGEMENT ==========
    
    private static void viewAccountDetails() {
        System.out.println("\n=== ACCOUNT DETAILS ===");
        
        BankAccount account = findAccount();
        if (account == null) return;
        
        account.displayAccountInfo();
        
        // Show transaction history
        showTransactionHistory(account.getAccountNumber());
    }
    
    private static void listAllAccounts() {
        System.out.println("\n=== ALL ACCOUNTS ===");
        
        if (accounts.isEmpty()) {
            System.out.println("No accounts found.");
            return;
        }
        
        System.out.printf("%-20s %-20s %-15s %-10s\n", 
                          "Account #", "Owner", "Balance", "Interest Rate");
        System.out.println("=".repeat(65));
        
        for (BankAccount account : accounts) {
            System.out.printf("%-20s %-20s $%-14.2f %-9.1f%%\n",
                account.getAccountNumber(),
                account.getOwnerName(),
                account.getBalance(),
                account.getBalance() * 100);  // Simplified - need getter for interest rate
        }
        
        double totalBalance = 0;
        for (BankAccount account : accounts) {
            totalBalance += account.getBalance();
        }
        
        System.out.println("\nTotal accounts: " + accounts.size());
        System.out.println("Total bank assets: $" + totalBalance);
    }
    
    private static void deleteAccount() {
        System.out.println("\n=== DELETE ACCOUNT ===");
        
        BankAccount account = findAccount();
        if (account == null) return;
        
        System.out.print("Are you sure you want to delete account for " + 
                        account.getOwnerName() + "? (yes/no): ");
        String confirmation = scanner.nextLine();
        
        if (confirmation.equalsIgnoreCase("yes")) {
            // Log before deleting
            logTransaction(account.getAccountNumber(), "ACCOUNT_DELETION", 
                          account.getBalance(), 0);
            
            accounts.remove(account);
            System.out.println("Account deleted successfully.");
        } else {
            System.out.println("Deletion cancelled.");
        }
    }
    
    private static void addInterestToAll() {
        System.out.println("\n=== ADD ANNUAL INTEREST ===");
        
        if (accounts.isEmpty()) {
            System.out.println("No accounts to add interest to.");
            return;
        }
        
        System.out.print("Are you sure you want to add annual interest to ALL accounts? (yes/no): ");
        String confirmation = scanner.nextLine();
        
        if (confirmation.equalsIgnoreCase("yes")) {
            for (BankAccount account : accounts) {
                double oldBalance = account.getBalance();
                account.addAnnualInterest();
                
                // Log interest addition
                double interestAdded = account.getBalance() - oldBalance;
                logTransaction(account.getAccountNumber(), "INTEREST", 
                              interestAdded, account.getBalance());
            }
            System.out.println("Interest added to all accounts.");
        } else {
            System.out.println("Operation cancelled.");
        }
    }
    
    // ========== HELPER METHODS ==========
    
    private static BankAccount findAccount() {
        System.out.print("Enter account number: ");
        String accountNumber = scanner.nextLine();
        
        for (BankAccount account : accounts) {
            if (account.getAccountNumber().equals(accountNumber)) {
                return account;
            }
        }
        
        System.out.println("Account not found!");
        return null;
    }
    
    private static int getIntInput(String prompt) {
        while (true) {
            try {
                System.out.print(prompt);
                return scanner.nextInt();
            } catch (InputMismatchException e) {
                System.out.println("Please enter a valid number!");
                scanner.nextLine();  // Clear invalid input
            } finally {
                scanner.nextLine();  // Clear the newline
            }
        }
    }
    
    private static double getDoubleInput(String prompt) {
        while (true) {
            try {
                System.out.print(prompt);
                return scanner.nextDouble();
            } catch (InputMismatchException e) {
                System.out.println("Please enter a valid number!");
                scanner.nextLine();  // Clear invalid input
            } finally {
                scanner.nextLine();  // Clear the newline
            }
        }
    }
    
    // ========== FILE HANDLING METHODS ==========
    
    private static void saveAccounts() {
        try (PrintWriter writer = new PrintWriter(new FileWriter(DATA_FILE))) {
            
            for (BankAccount account : accounts) {
                // Save in CSV format: number,name,balance,interestRate
                writer.printf("%s,%s,%.2f,%.4f\n",
                    account.getAccountNumber(),
                    account.getOwnerName(),
                    account.getBalance(),
                    0.05);  // Simplified - need getter for interest rate
            }
            
        } catch (IOException e) {
            System.out.println("Error saving accounts: " + e.getMessage());
        }
    }
    
    private static void loadAccounts() {
        File dataFile = new File(DATA_FILE);
        
        if (!dataFile.exists()) {
            System.out.println("No existing data file found. Starting fresh.");
            return;
        }
        
        try (Scanner fileScanner = new Scanner(dataFile)) {
            
            int loadedCount = 0;
            while (fileScanner.hasNextLine()) {
                String line = fileScanner.nextLine();
                String[] parts = line.split(",");
                
                if (parts.length == 4) {
                    String accountNumber = parts[0];
                    String ownerName = parts[1];
                    double balance = Double.parseDouble(parts[2]);
                    double interestRate = Double.parseDouble(parts[3]);
                    
                    BankAccount account = new BankAccount(accountNumber, ownerName, 
                                                        balance, interestRate);
                    accounts.add(account);
                    loadedCount++;
                }
            }
            
            System.out.println("Loaded " + loadedCount + " accounts from file.");
            
        } catch (FileNotFoundException e) {
            System.out.println("Data file not found: " + e.getMessage());
        }
    }
    
    private static void logTransaction(String accountNumber, String type, 
                                      double amount, double newBalance) {
        
        String logFile = "transactions_" + accountNumber + ".txt";
        LocalDateTime now = LocalDateTime.now();
        DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");
        
        try (FileWriter writer = new FileWriter(logFile, true)) {
            
            writer.write(String.format("%s | %-15s | %10.2f | %10.2f\n",
                now.format(formatter),
                type,
                amount,
                newBalance));
            
        } catch (IOException e) {
            System.out.println("Error logging transaction: " + e.getMessage());
        }
    }
    
    private static void showTransactionHistory(String accountNumber) {
        String logFile = "transactions_" + accountNumber + ".txt";
        File file = new File(logFile);
        
        if (!file.exists()) {
            System.out.println("\nNo transaction history found.");
            return;
        }
        
        System.out.println("\n=== TRANSACTION HISTORY ===");
        System.out.printf("%-20s %-15s %-12s %-12s\n", 
                         "Date/Time", "Type", "Amount", "New Balance");
        System.out.println("=".repeat(60));
        
        try (Scanner fileScanner = new Scanner(file)) {
            
            while (fileScanner.hasNextLine()) {
                System.out.println(fileScanner.nextLine());
            }
            
        } catch (FileNotFoundException e) {
            System.out.println("Error reading transaction history.");
        }
    }
}

// ========== ENHANCED BANK ACCOUNT CLASS ==========

class BankAccount {
    private String accountNumber;
    private String ownerName;
    private double balance;
    private double interestRate;
    
    public BankAccount(String accountNumber, String ownerName, 
                      double initialDeposit, double interestRate) {
        this.accountNumber = accountNumber;
        this.ownerName = ownerName;
        this.balance = initialDeposit;
        this.interestRate = interestRate;
    }
    
    // Getters
    public String getAccountNumber() { return accountNumber; }
    public String getOwnerName() { return ownerName; }
    public double getBalance() { return balance; }
    public double getInterestRate() { return interestRate; }
    
    // Transaction methods (same as before, but updated to use the balance field)
    public void deposit(double amount) {
        if (amount > 0) {
            balance += amount;
        }
    }
    
    public void withdraw(double amount) {
        if (amount > 0 && amount <= balance) {
            balance -= amount;
        }
    }
    
    public void addAnnualInterest() {
        double interest = balance * interestRate;
        balance += interest;
    }
    
    public void transferTo(BankAccount otherAccount, double amount) {
        if (amount > 0 && amount <= balance) {
            this.withdraw(amount);
            otherAccount.deposit(amount);
        }
    }
    
    public void displayAccountInfo() {
        System.out.println("\nAccount #: " + accountNumber);
        System.out.println("Owner: " + ownerName);
        System.out.println("Balance: $" + balance);
        System.out.println("Interest Rate: " + (interestRate * 100) + "%");
    }
}
```

---

## Going Further: APIs & Libraries

### Example: Using External Libraries (JSON Processing)

```java
// File: JsonExample.java
// Requires: Add Jackson library to your project
// Download from: https://github.com/FasterXML/jackson

import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.databind.SerializationFeature;
import java.util.*;

// Simple class to represent a user
class User {
    private String name;
    private String email;
    private int age;
    private List<String> hobbies;
    
    // Constructors
    public User() {}  // Default constructor needed for Jackson
    
    public User(String name, String email, int age, List<String> hobbies) {
        this.name = name;
        this.email = email;
        this.age = age;
        this.hobbies = hobbies;
    }
    
    // Getters and Setters (Jackson needs these)
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
    
    public int getAge() { return age; }
    public void setAge(int age) { this.age = age; }
    
    public List<String> getHobbies() { return hobbies; }
    public void setHobbies(List<String> hobbies) { this.hobbies = hobbies; }
    
    @Override
    public String toString() {
        return "User{name='" + name + "', email='" + email + 
               "', age=" + age + ", hobbies=" + hobbies + "}";
    }
}

public class JsonExample {
    public static void main(String[] args) {
        System.out.println("=== JSON PROCESSING EXAMPLE ===\n");
        
        ObjectMapper mapper = new ObjectMapper();
        mapper.enable(SerializationFeature.INDENT_OUTPUT);  // Pretty print
        
        try {
            // ========== CREATE USER OBJECT ==========
            List<String> hobbies = Arrays.asList("Programming", "Reading", "Gaming");
            User user = new User("Alex", "alex@example.com", 25, hobbies);
            
            // ========== CONVERT OBJECT TO JSON ==========
            System.out.println("1. Converting Java object to JSON:");
            String jsonString = mapper.writeValueAsString(user);
            System.out.println(jsonString);
            
            // ========== SAVE JSON TO FILE ==========
            mapper.writeValue(new File("user.json"), user);
            System.out.println("\n2. Saved JSON to user.json");
            
            // ========== READ JSON FROM FILE ==========
            System.out.println("\n3. Reading JSON from file:");
            User readUser = mapper.readValue(new File("user.json"), User.class);
            System.out.println("Read user: " + readUser);
            
            // ========== WORK WITH JSON ARRAYS ==========
            System.out.println("\n4. Working with multiple users:");
            
            List<User> users = new ArrayList<>();
            users.add(user);
            users.add(new User("Bob", "bob@example.com", 30, 
                             Arrays.asList("Hiking", "Photography")));
            users.add(new User("Charlie", "charlie@example.com", 28,
                             Arrays.asList("Cooking", "Travel")));
            
            // Save list to JSON
            mapper.writeValue(new File("users.json"), users);
            System.out.println("Saved user list to users.json");
            
            // Read list from JSON
            List<User> readUsers = mapper.readValue(
                new File("users.json"),
                mapper.getTypeFactory().constructCollectionType(List.class, User.class)
            );
            
            System.out.println("\nAll users:");
            for (User u : readUsers) {
                System.out.println("  - " + u.getName() + " (" + u.getEmail() + ")");
            }
            
            // ========== MODIFY AND UPDATE ==========
            System.out.println("\n5. Modifying and updating:");
            
            // Add a new hobby to first user
            readUsers.get(0).getHobbies().add("Music");
            
            // Update file
            mapper.writeValue(new File("users_updated.json"), readUsers);
            System.out.println("Updated users saved to users_updated.json");
            
        } catch (Exception e) {
            System.out.println("Error: " + e.getMessage());
            e.printStackTrace();
        }
    }
}
```

---

## Next Steps for Intermediate Learners

### Project Ideas:
1. **Inventory Management System** - Track products, stock levels, sales
2. **Expense Tracker** - Categorize expenses, generate reports
3. **Library Management** - Books, members, loans, overdue tracking
4. **Simple Game** - Text-based adventure or card game
5. **Weather App** - Connect to weather API, display forecasts

### Skills to Learn Next:
1. **Database Connectivity** - JDBC with MySQL/PostgreSQL
2. **Unit Testing** - JUnit for testing your code
3. **Version Control** - Git & GitHub for collaboration
4. **Build Tools** - Maven or Gradle for project management
5. **APIs** - RESTful services with Spring Boot