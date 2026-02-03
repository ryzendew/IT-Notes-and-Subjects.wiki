## Table of Contents
1. [**The Fundamental Concept: a = 3**](#the-fundamental-concept-a--3)
2. [**Variables: Boxes for Your Data**](#variables-boxes-for-your-data)
3. [**Data Types: What Kind of Number is This?**](#data-types-what-kind-of-number-is-this)
4. [**Math Operators: Your Digital Calculator**](#math-operators-your-digital-calculator)
5. [**Order of Operations: PEMDAS in Java**](#order-of-operations-pemdas-in-java)
6. [**Type Conversion: When 5/2 Should Be 2.5**](#type-conversion-when-52-should-be-25)
7. [**Math Library: Supercharged Calculations**](#math-library-supercharged-calculations)
8. [**Practical Examples: Real-World Math Problems**](#practical-examples-real-world-math-problems)
9. [**Common Mistakes & Debugging**](#common-mistakes--debugging)
10. [**Visual Learning Aids**](#visual-learning-aids)

---

## The Fundamental Concept: a = 3

### What Does `a = 3` Actually Mean?

```java
// This simple line has THREE parts:
// VARIABLE = VALUE
//    |       |
//    a   =   3

public class TheBasicConcept {
    public static void main(String[] args) {
        
        // PART 1: DECLARATION (Creating the box)
        // "int a" means: "Hey Java, I need a box called 'a' 
        // that can hold whole numbers"
        int a;
        
        // PART 2: ASSIGNMENT (Putting something in the box)
        // "a = 3" means: "Put the number 3 into box 'a'"
        a = 3;
        
        // PART 3: USAGE (Looking at what's in the box)
        // "System.out.println(a)" means: "Show me what's in box 'a'"
        System.out.println("The value of a is: " + a);
        
        // You can also combine declaration and assignment:
        int b = 5;  // Create box 'b' AND put 5 in it
        System.out.println("The value of b is: " + b);
    }
}
```

### Analogy Time: Think of Variables Like Nametags

Imagine a classroom with 30 chairs. Each chair can hold one student.

```java
// DECLARING variables is like putting nametags on chairs
String chair1;  // Chair with "chair1" nametag (empty)
String chair2;  // Chair with "chair2" nametag (empty)
String chair3;  // Chair with "chair3" nametag (empty)

// ASSIGNING values is like students sitting in chairs
chair1 = "Alice";    // Alice sits in chair1
chair2 = "Bob";      // Bob sits in chair2  
chair3 = "Charlie";  // Charlie sits in chair3

// USING variables is like calling roll
System.out.println(chair1);  // "Who's in chair1?" → "Alice"
System.out.println(chair2);  // "Who's in chair2?" → "Bob"

// REASSIGNING is like students switching chairs
chair2 = "Diana";    // Now Diana sits in chair2, Bob leaves
System.out.println(chair2);  // "Who's in chair2?" → "Diana"
```

---

## Variables: Boxes for Your Data

### Four Essential Rules About Variables

```java
public class VariableRules {
    public static void main(String[] args) {
        
        // RULE 1: Variables must be DECLARED before use
        int x;           // ✅ Correct: Declaration first
        x = 10;          // ✅ Then assignment
        // y = 20;       // ❌ ERROR: y not declared yet!
        
        // RULE 2: Variable names have rules
        int score;        // ✅ Good: descriptive
        int playerScore;  // ✅ Good: camelCase
        int _temp;        // ✅ OK: can start with underscore
        int $price;       // ✅ OK: can start with dollar sign
        // int 2ndPlace;  // ❌ ERROR: can't start with number
        // int my-score;  // ❌ ERROR: no hyphens
        // int class;     // ❌ ERROR: can't use Java keywords
        
        // RULE 3: Variables store ONE value at a time
        int counter = 1;
        System.out.println("Counter: " + counter);  // Shows: 1
        
        counter = 2;  // REPLACES the 1 with 2
        System.out.println("Counter now: " + counter);  // Shows: 2
        
        // RULE 4: Variables have SCOPE (where they work)
        int globalCounter = 100;  // Available in entire main method
        
        {
            // This is a CODE BLOCK (inside curly braces)
            int blockCounter = 200;  // Only exists inside these braces
            System.out.println("Inside block: " + blockCounter);  // ✅ Works
            System.out.println("Global: " + globalCounter);      // ✅ Works
        }
        
        // System.out.println(blockCounter);  // ❌ ERROR: Outside block!
        System.out.println("Global still works: " + globalCounter);  // ✅
    }
}
```

### Variable Naming: Good vs Bad Examples

```java
public class GoodVariableNames {
    public static void main(String[] args) {
        
        // === BAD NAMES (Confusing) ===
        int a = 10;        // What does 'a' represent?
        int x1 = 20;       // What is x1?
        int temp = 30;     // Temporary what?
        
        // === GOOD NAMES (Clear) ===
        int playerHealth = 100;
        int highScore = 2500;
        int numberOfStudents = 30;
        double taxRate = 0.08;
        boolean isGameOver = false;
        String playerName = "Alex";
        
        // === EVEN BETTER: Related variables together ===
        int enemyCount = 5;
        int enemyDamage = 10;
        int enemyHealth = 50;
        
        // Or using arrays (we'll learn these later):
        // int[] enemyStats = {5, 10, 50};
        
        System.out.println("Enemies: " + enemyCount);
        System.out.println("Each deals: " + enemyDamage + " damage");
        System.out.println("Each has: " + enemyHealth + " health");
    }
}
```

---

## Data Types: What Kind of Number is This?

### The 8 Primitive Data Types (Memory Efficient)

```java
public class DataTypeDetails {
    public static void main(String[] args) {
        
        System.out.println("=== PRIMITIVE DATA TYPES ===");
        System.out.println("Think of these as different SIZED boxes\n");
        
        // ========== INTEGER TYPES (Whole numbers) ==========
        
        // byte: Tiny box (-128 to 127)
        byte tinyNumber = 100;                 // 8 bits (1 byte)
        System.out.println("byte example: " + tinyNumber);
        System.out.println("Min: " + Byte.MIN_VALUE + ", Max: " + Byte.MAX_VALUE);
        
        // short: Small box (-32,768 to 32,767)
        short smallNumber = 30000;             // 16 bits (2 bytes)
        System.out.println("\nshort example: " + smallNumber);
        
        // int: Standard box (-2 billion to 2 billion)
        int normalNumber = 2000000000;         // 32 bits (4 bytes) ★ MOST COMMON ★
        System.out.println("\nint example: " + normalNumber);
        
        // long: Huge box (Very big numbers)
        long hugeNumber = 9000000000000000000L; // 64 bits (8 bytes) - Note the 'L'
        System.out.println("\nlong example: " + hugeNumber);
        
        // ========== FLOATING-POINT TYPES (Decimal numbers) ==========
        
        // float: Decimal box (7 digits precision)
        float decimalLight = 3.1415927f;        // 32 bits - Note the 'f'
        System.out.println("\nfloat example: " + decimalLight);
        System.out.println("Precision test: " + (1.0f / 3.0f));  // Shows ~0.33333334
        
        // double: Precise decimal box (15 digits precision)
        double decimalPrecise = 3.141592653589793; // 64 bits ★ MOST COMMON ★
        System.out.println("\ndouble example: " + decimalPrecise);
        System.out.println("Precision test: " + (1.0 / 3.0));    // Shows ~0.3333333333333333
        
        // ========== OTHER PRIMITIVES ==========
        
        // char: Single character box
        char letter = 'A';                     // 16 bits (Unicode)
        char symbol = '$';
        char unicodeChar = '\u0041';           // Unicode for 'A'
        System.out.println("\nchar examples: " + letter + ", " + symbol + ", " + unicodeChar);
        
        // boolean: True/False box
        boolean isJavaFun = true;              // 1 bit (theoretically)
        boolean isRaining = false;
        System.out.println("\nboolean examples: " + isJavaFun + ", " + isRaining);
        
        // ========== SIZE COMPARISON ==========
        System.out.println("\n=== MEMORY SIZES ===");
        System.out.println("byte:    1 byte  (like a small envelope)");
        System.out.println("short:   2 bytes (like a letter envelope)");  
        System.out.println("int:     4 bytes (like a shoebox)");
        System.out.println("long:    8 bytes (like a moving box)");
        System.out.println("float:   4 bytes (decimal shoebox)");
        System.out.println("double:  8 bytes (decimal moving box)");
        System.out.println("char:    2 bytes (character envelope)");
        System.out.println("boolean: ~1 bit  (light switch)");
    }
}
```

### Reference Types vs Primitives

```java
public class ReferenceVsPrimitive {
    public static void main(String[] args) {
        
        System.out.println("=== PRIMITIVE vs REFERENCE TYPES ===\n");
        
        // ========== PRIMITIVE TYPE EXAMPLE ==========
        System.out.println("PRIMITIVE TYPES: Store the ACTUAL VALUE");
        
        int a = 5;      // Box 'a' contains the number 5
        int b = a;      // COPY the 5 from a into box b
        a = 10;         // Change a to 10
        
        System.out.println("a = " + a);  // Shows: 10
        System.out.println("b = " + b);  // Shows: 5 (unchanged!)
        
        // Analogy: Two separate notebooks
        // You copy notes from Notebook A to Notebook B
        // Changing notes in A doesn't affect B
        
        // ========== REFERENCE TYPE EXAMPLE ==========
        System.out.println("\nREFERENCE TYPES: Store a LOCATION/ADDRESS");
        
        int[] array1 = {1, 2, 3};  // array1 stores ADDRESS of where [1,2,3] is
        int[] array2 = array1;      // array2 gets SAME ADDRESS as array1
        
        array1[0] = 100;            // Change the data at that address
        
        System.out.println("array1[0] = " + array1[0]);  // Shows: 100
        System.out.println("array2[0] = " + array2[0]);  // Shows: 100 (also changed!)
        
        // Analogy: Two remote controls for same TV
        // Both remotes point to same TV
        // Changing channel with one remote affects what you see with both
        
        // ========== COMMON REFERENCE TYPES ==========
        System.out.println("\nCommon Reference Types:");
        
        String text = "Hello";           // Strings are reference types
        Scanner input = new Scanner(System.in);  // Scanner objects
        ArrayList<Integer> list = new ArrayList<>();  // Collections
        BankAccount account = new BankAccount();  // Custom classes
        
        // But primitives are still essential for math!
        int score = 0;
        double price = 19.99;
        boolean isActive = true;
    }
}
```

---

## Math Operators: Your Digital Calculator

### Basic Arithmetic Operators

```java
public class BasicMathOperators {
    public static void main(String[] args) {
        
        System.out.println("=== BASIC ARITHMETIC OPERATORS ===\n");
        
        // ADDITION (+)
        int sum = 5 + 3;        // sum = 8
        System.out.println("5 + 3 = " + sum);
        
        double priceWithTax = 19.99 + 1.60;  // Works with decimals too
        System.out.println("Price + tax = $" + priceWithTax);
        
        // SUBTRACTION (-)  
        int difference = 10 - 4; // difference = 6
        System.out.println("\n10 - 4 = " + difference);
        
        double balance = 100.50 - 25.75;
        System.out.println("Balance after purchase: $" + balance);
        
        // MULTIPLICATION (*)  ← Use ASTERISK, not ×
        int product = 6 * 7;     // product = 42
        System.out.println("\n6 * 7 = " + product);
        
        double area = 5.5 * 3.2;  // Area of rectangle
        System.out.println("Area (5.5 × 3.2) = " + area);
        
        // DIVISION (/)  ← Use FORWARD SLASH, not ÷
        int quotient = 20 / 4;   // quotient = 5
        System.out.println("\n20 / 4 = " + quotient);
        
        double average = 85.0 / 3.0;  // Need decimals for precise division
        System.out.println("Average (85/3) = " + average);
        
        // REMAINDER/MODULUS (%) ← What's LEFT OVER after division
        int remainder = 17 % 5;  // 17 ÷ 5 = 3 remainder 2
        System.out.println("\n17 % 5 = " + remainder);
        
        // Practical uses of modulus:
        int seconds = 125;
        int minutes = seconds / 60;  // How many whole minutes
        int remainingSeconds = seconds % 60;  // Seconds left over
        System.out.println(seconds + " seconds = " + minutes + 
                         " minutes and " + remainingSeconds + " seconds");
        
        // Check if number is even (divisible by 2 with 0 remainder)
        int number = 42;
        if (number % 2 == 0) {
            System.out.println(number + " is EVEN");
        }
    }
}
```

### Compound Assignment Operators (Shortcuts!)

```java
public class CompoundOperators {
    public static void main(String[] args) {
        
        System.out.println("=== COMPOUND ASSIGNMENT OPERATORS ===\n");
        System.out.println("These are SHORTCUTS for common operations\n");
        
        int score = 10;
        System.out.println("Starting score: " + score);
        
        // Instead of: score = score + 5;
        score += 5;  // Add 5 to score
        System.out.println("After += 5: " + score);  // 15
        
        score -= 3;  // Subtract 3: score = score - 3
        System.out.println("After -= 3: " + score);  // 12
        
        score *= 2;  // Multiply by 2: score = score * 2  
        System.out.println("After *= 2: " + score);  // 24
        
        score /= 4;  // Divide by 4: score = score / 4
        System.out.println("After /= 4: " + score);  // 6
        
        score %= 4;  // Remainder after dividing by 4: score = score % 4
        System.out.println("After %= 4: " + score);  // 2 (6 ÷ 4 = 1 remainder 2)
        
        // Works with other types too!
        double price = 100.0;
        price *= 1.08;  // Add 8% tax: price = price * 1.08
        System.out.println("\nPrice with tax: $" + price);  // 108.0
        
        String message = "Hello";
        message += " World!";  // Concatenate strings
        System.out.println("Message: " + message);  // "Hello World!"
        
        // ========== INCREMENT & DECREMENT ==========
        System.out.println("\n=== INCREMENT (++) and DECREMENT (--) ===");
        
        int counter = 0;
        
        // POST-increment: Use value, THEN add 1
        System.out.println("counter++ gives: " + counter++);  // Shows 0, then counter becomes 1
        System.out.println("Now counter is: " + counter);     // Shows 1
        
        // PRE-increment: Add 1, THEN use value  
        System.out.println("\n++counter gives: " + ++counter);  // counter becomes 2, shows 2
        
        // POST-decrement
        System.out.println("\ncounter-- gives: " + counter--);  // Shows 2, then becomes 1
        System.out.println("Now counter is: " + counter);       // Shows 1
        
        // PRE-decrement
        System.out.println("\n--counter gives: " + --counter);  // Becomes 0, shows 0
        
        // ========== PRACTICAL EXAMPLE: GAME SCORING ==========
        System.out.println("\n=== PRACTICAL GAME EXAMPLE ===");
        
        int gameScore = 0;
        int coins = 10;
        boolean hasPowerUp = false;
        
        System.out.println("Game starts!");
        System.out.println("Score: " + gameScore + ", Coins: " + coins);
        
        // Collect coin
        coins++;
        gameScore += 100;
        System.out.println("\nCollected a coin!");
        System.out.println("Score: " + gameScore + ", Coins: " + coins);
        
        // Defeat enemy
        gameScore += 250;
        coins += 5;
        System.out.println("\nDefeated an enemy!");
        System.out.println("Score: " + gameScore + ", Coins: " + coins);
        
        // Buy power-up (costs 8 coins)
        coins -= 8;
        hasPowerUp = true;
        System.out.println("\nBought power-up!");
        System.out.println("Score: " + gameScore + ", Coins: " + coins);
        System.out.println("Has power-up: " + hasPowerUp);
    }
}
```

### Comparison and Logical Operators

```java
public class ComparisonOperators {
    public static void main(String[] args) {
        
        System.out.println("=== COMPARISON OPERATORS (Return true/false) ===\n");
        
        int a = 10;
        int b = 5;
        
        // EQUAL TO (==) ← DOUBLE equals sign!
        boolean isEqual = (a == b);      // false
        System.out.println(a + " == " + b + " : " + isEqual);
        
        // NOT EQUAL TO (!=)
        boolean notEqual = (a != b);     // true
        System.out.println(a + " != " + b + " : " + notEqual);
        
        // GREATER THAN (>)
        boolean greater = (a > b);       // true
        System.out.println(a + " > " + b + " : " + greater);
        
        // LESS THAN (<)
        boolean less = (a < b);          // false
        System.out.println(a + " < " + b + " : " + less);
        
        // GREATER THAN OR EQUAL (>=)
        boolean greaterOrEqual = (a >= 10);  // true
        System.out.println(a + " >= 10 : " + greaterOrEqual);
        
        // LESS THAN OR EQUAL (<=)
        boolean lessOrEqual = (a <= 9);      // false
        System.out.println(a + " <= 9 : " + lessOrEqual);
        
        System.out.println("\n=== LOGICAL OPERATORS (Combine true/false) ===\n");
        
        boolean isRaining = true;
        boolean hasUmbrella = false;
        boolean isWeekend = true;
        
        // AND (&&) - BOTH must be true
        boolean goOutside = isRaining && hasUmbrella;  // false (need both)
        System.out.println("Go outside? " + goOutside);
        
        // OR (||) - EITHER can be true  
        boolean stayInside = isRaining || hasUmbrella;  // true (raining is true)
        System.out.println("Stay inside? " + stayInside);
        
        // NOT (!) - Reverse the value
        boolean isNotRaining = !isRaining;  // false (opposite of true)
        System.out.println("Is it NOT raining? " + isNotRaining);
        
        // Complex condition
        boolean goToPark = !isRaining && isWeekend;  // false && true = false
        System.out.println("Go to park? " + goToPark);
        
        // ========== PRACTICAL EXAMPLE: LOGIN SYSTEM ==========
        System.out.println("\n=== PRACTICAL: LOGIN SYSTEM ===");
        
        String correctUsername = "admin";
        String correctPassword = "secret123";
        
        String enteredUsername = "admin";
        String enteredPassword = "wrongpass";
        
        boolean usernameCorrect = enteredUsername.equals(correctUsername);
        boolean passwordCorrect = enteredPassword.equals(correctPassword);
        
        boolean loginSuccessful = usernameCorrect && passwordCorrect;
        
        System.out.println("Username correct? " + usernameCorrect);      // true
        System.out.println("Password correct? " + passwordCorrect);      // false
        System.out.println("Login successful? " + loginSuccessful);      // false
        
        if (loginSuccessful) {
            System.out.println("Access granted!");
        } else {
            System.out.println("Access denied!");
        }
    }
}
```

---

## Order of Operations: PEMDAS in Java

```java
public class OrderOfOperations {
    public static void main(String[] args) {
        
        System.out.println("=== ORDER OF OPERATIONS (PEMDAS/BODMAS) ===\n");
        System.out.println("Java follows the same math rules you learned in school!\n");
        
        // PEMDAS = Parentheses, Exponents, Multiplication/Division, Addition/Subtraction
        // (Java doesn't have exponent operator ^, uses Math.pow() instead)
        
        // ========== EXAMPLE 1: Basic PEMDAS ==========
        System.out.println("EXAMPLE 1: 2 + 3 * 4");
        
        int result1 = 2 + 3 * 4;      // Multiplication first: 3*4=12, then +2=14
        int wrong1 = (2 + 3) * 4;     // Parentheses first: 2+3=5, then *4=20
        
        System.out.println("Correct (multiply first): 2 + 3 * 4 = " + result1);
        System.out.println("With parentheses: (2 + 3) * 4 = " + wrong1);
        
        // ========== EXAMPLE 2: Division and Multiplication ==========
        System.out.println("\nEXAMPLE 2: 12 / 3 * 2");
        
        // Multiplication/Division have SAME priority, left to right
        int result2 = 12 / 3 * 2;     // Left to right: 12/3=4, then *2=8
        int wrong2 = 12 / (3 * 2);    // Different: 3*2=6, then 12/6=2
        
        System.out.println("Left to right: 12 / 3 * 2 = " + result2);
        System.out.println("With grouping: 12 / (3 * 2) = " + wrong2);
        
        // ========== EXAMPLE 3: Complex Expression ==========
        System.out.println("\nEXAMPLE 3: 5 + 3 * 2 - 8 / 4");
        
        // Step by step:
        // 1. 3 * 2 = 6       (Multiplication)
        // 2. 8 / 4 = 2       (Division)  
        // 3. 5 + 6 = 11      (Addition)
        // 4. 11 - 2 = 9      (Subtraction)
        
        int result3 = 5 + 3 * 2 - 8 / 4;
        System.out.println("5 + 3 * 2 - 8 / 4 = " + result3);
        
        // ========== EXAMPLE 4: Using Parentheses for Clarity ==========
        System.out.println("\nEXAMPLE 4: Always use parentheses when unsure!");
        
        // Hard to read:
        int hardToRead = 3 + 4 * 2 / (1 - 5) + 6 % 3;
        
        // Same thing, easier to read:
        int easierToRead = 3 + (4 * 2 / (1 - 5)) + (6 % 3);
        
        System.out.println("Hard to read: " + hardToRead);
        System.out.println("Easier to read: " + easierToRead);
        
        // ========== PRACTICAL EXAMPLE: Calculate Total Price ==========
        System.out.println("\n=== PRACTICAL: SHOPPING CART ===");
        
        double itemPrice = 24.99;
        int quantity = 3;
        double taxRate = 0.08;  // 8%
        double discount = 5.00;
        
        // Calculate total: price * quantity, minus discount, plus tax
        // WRONG way (calculates tax on discounted total only):
        double totalWrong = itemPrice * quantity - discount + itemPrice * quantity * taxRate;
        
        // RIGHT way (using parentheses for correct order):
        double subtotal = itemPrice * quantity;
        double totalAfterDiscount = subtotal - discount;
        double taxAmount = totalAfterDiscount * taxRate;
        double totalCorrect = totalAfterDiscount + taxAmount;
        
        // Or in one line with parentheses:
        double totalOneLine = (itemPrice * quantity - discount) * (1 + taxRate);
        
        System.out.println("Item: $" + itemPrice + " × " + quantity + " = $" + subtotal);
        System.out.println("After $" + discount + " discount: $" + totalAfterDiscount);
        System.out.println("Tax (8%): $" + taxAmount);
        System.out.println("Total (correct): $" + totalCorrect);
        System.out.println("Total (one line): $" + totalOneLine);
        System.out.println("Wrong total: $" + totalWrong + " ← See the difference!");
    }
}
```

### Visual PEMDAS Chart

```
EXPRESSION: 3 + 4 * 2 ^ 2 / (1 - 5) + 6

STEP-BY-STEP:
1. Parentheses: (1 - 5) = -4
   → 3 + 4 * 2 ^ 2 / (-4) + 6

2. Exponents: 2 ^ 2 = 4  
   → 3 + 4 * 4 / (-4) + 6

3. Multiplication/Division (left to right):
   4 * 4 = 16
   16 / (-4) = -4
   → 3 + (-4) + 6

4. Addition/Subtraction (left to right):
   3 + (-4) = -1
   -1 + 6 = 5

FINAL ANSWER: 5
```

---

## Type Conversion: When 5/2 Should Be 2.5

```java
public class TypeConversion {
    public static void main(String[] args) {
        
        System.out.println("=== TYPE CONVERSION (CASTING) ===\n");
        
        // ========== PROBLEM: INTEGER DIVISION ==========
        System.out.println("PROBLEM: Integer division loses decimals");
        
        int numerator = 5;
        int denominator = 2;
        
        int badResult = numerator / denominator;  // = 2 (WRONG!)
        System.out.println("5 / 2 (as int) = " + badResult + " ← Where's the .5?");
        
        // ========== SOLUTION 1: Use double from start ==========
        System.out.println("\nSOLUTION 1: Use double variables");
        
        double num1 = 5.0;
        double num2 = 2.0;
        double goodResult1 = num1 / num2;  // = 2.5
        System.out.println("5.0 / 2.0 = " + goodResult1 + " ← Correct!");
        
        // ========== SOLUTION 2: Explicit Casting ==========
        System.out.println("\nSOLUTION 2: Cast (convert) to double");
        
        // CASTING: Temporarily treat a variable as another type
        // Syntax: (desiredType) variable
        
        int a = 5;
        int b = 2;
        double goodResult2 = (double) a / b;  // Cast a to double before division
        System.out.println("(double) 5 / 2 = " + goodResult2 + " ← Correct!");
        
        // What's happening:
        // 1. (double) a converts 5 to 5.0
        // 2. 5.0 / 2 → Java converts 2 to 2.0 automatically (implicit cast)
        // 3. 5.0 / 2.0 = 2.5
        
        // Alternative: Cast the result
        double goodResult3 = a / (double) b;
        double goodResult4 = (double) (a / b);  // CAREFUL: Does division FIRST, then cast!
        System.out.println("5 / (double) 2 = " + goodResult3);      // 2.5
        System.out.println("(double) (5 / 2) = " + goodResult4);    // 2.0 ← WRONG!
        
        // ========== WIDENING vs NARROWING CASTS ==========
        System.out.println("\n=== WIDENING (Safe) vs NARROWING (Risky) ===");
        
        // WIDENING: Small type → Large type (Java does automatically)
        int smallInt = 100;
        double largeDouble = smallInt;  // Auto-cast: int → double
        System.out.println("Widening (safe): int " + smallInt + " → double " + largeDouble);
        
        // NARROWING: Large type → Small type (Need explicit cast, can lose data)
        double bigDouble = 123.456;
        int smallInt2 = (int) bigDouble;  // Explicit cast required
        System.out.println("Narrowing (risky): double " + bigDouble + " → int " + smallInt2);
        System.out.println("Lost the .456 part!");
        
        // ========== PRACTICAL CASTING EXAMPLES ==========
        System.out.println("\n=== PRACTICAL CASTING EXAMPLES ===");
        
        // Example 1: Calculate percentage
        int pointsEarned = 17;
        int totalPoints = 20;
        double percentage = (double) pointsEarned / totalPoints * 100;
        System.out.println("Score: " + pointsEarned + "/" + totalPoints + 
                         " = " + percentage + "%");
        
        // Example 2: Convert between temperature scales
        double celsius = 25.0;
        int fahrenheit = (int) (celsius * 9/5 + 32);  // Cast final result to int
        System.out.println(celsius + "°C = " + fahrenheit + "°F (as integer)");
        
        // Example 3: Money calculations (always use double or BigDecimal)
        double price = 19.99;
        int quantity = 3;
        double total = price * quantity;  // price is already double
        System.out.println("$" + price + " × " + quantity + " = $" + total);
        
        // Example 4: Get whole and fractional parts
        double measurement = 12.75;
        int wholePart = (int) measurement;                // Gets 12
        double fractionalPart = measurement - wholePart;  // Gets 0.75
        System.out.println(measurement + " = " + wholePart + " + " + fractionalPart);
        
        // ========== CHAR AND INT CONVERSION ==========
        System.out.println("\n=== CHAR ↔ INT CONVERSION ===");
        
        // Chars are actually numbers (Unicode values)
        char letter = 'A';
        int letterCode = (int) letter;  // Cast char to int
        System.out.println("'" + letter + "' = Unicode code " + letterCode);
        
        int code = 66;
        char newLetter = (char) code;   // Cast int to char
        System.out.println("Code " + code + " = character '" + newLetter + "'");
        
        // Useful for shifting letters (simple encryption)
        char secret = (char) (letter + 3);  // 'A' → 'D'
        System.out.println("'A' + 3 = '" + secret + "'");
    }
}
```

### Type Conversion Rules Cheat Sheet

```
SAFE (Widening - Java does automatically):
byte → short → int → long → float → double
char → int

RISKY (Narrowing - Need explicit cast, may lose data):
double → float → long → int → short → byte
int → char

SPECIAL CASES:
int + int = int          (5/2 = 2)
double + int = double    (5.0/2 = 2.5)
int + double = double    (5/2.0 = 2.5)

RULES FOR DIVISION:
1. If BOTH operands are int → Result is int (truncated)
2. If EITHER operand is double → Result is double
3. Use casting when unsure: (double) numerator / denominator
```

---

## Math Library: Supercharged Calculations

```java
// Need to import Math library
// Actually, java.lang.Math is automatically available, but good to know

public class MathLibrary {
    public static void main(String[] args) {
        
        System.out.println("=== JAVA MATH LIBRARY ===\n");
        System.out.println("Math class provides COMMON MATHEMATICAL FUNCTIONS\n");
        
        // ========== BASIC CONSTANTS ==========
        System.out.println("=== CONSTANTS ===");
        
        System.out.println("Math.PI = " + Math.PI);           // 3.141592653589793
        System.out.println("Math.E = " + Math.E);             // 2.718281828459045
        System.out.println();
        
        // ========== ABSOLUTE VALUE ==========
        System.out.println("=== ABSOLUTE VALUE (always positive) ===");
        
        System.out.println("Math.abs(10) = " + Math.abs(10));      // 10
        System.out.println("Math.abs(-10) = " + Math.abs(-10));    // 10
        System.out.println("Math.abs(-3.14) = " + Math.abs(-3.14)); // 3.14
        
        // ========== POWER AND ROOTS ==========
        System.out.println("\n=== POWERS AND ROOTS ===");
        
        // Math.pow(base, exponent) - base^exponent
        System.out.println("Math.pow(2, 3) = 2³ = " + Math.pow(2, 3));      // 8.0
        System.out.println("Math.pow(5, 2) = 5² = " + Math.pow(5, 2));      // 25.0
        System.out.println("Math.pow(16, 0.5) = √16 = " + Math.pow(16, 0.5)); // 4.0
        
        // Square root (special case of pow)
        System.out.println("Math.sqrt(25) = √25 = " + Math.sqrt(25));       // 5.0
        System.out.println("Math.sqrt(2) = √2 = " + Math.sqrt(2));          // ~1.414
        
        // Cube root
        System.out.println("Math.cbrt(27) = ³√27 = " + Math.cbrt(27));      // 3.0
        System.out.println("Math.cbrt(64) = ³√64 = " + Math.cbrt(64));      // 4.0
        
        // ========== ROUNDING FUNCTIONS ==========
        System.out.println("\n=== ROUNDING ===");
        
        double number = 3.7;
        
        System.out.println("Original: " + number);
        System.out.println("Math.round(" + number + ") = " + Math.round(number));    // 4
        System.out.println("Math.floor(" + number + ") = " + Math.floor(number));    // 3.0
        System.out.println("Math.ceil(" + number + ") = " + Math.ceil(number));      // 4.0
        
        double negative = -2.3;
        System.out.println("\nFor negative " + negative + ":");
        System.out.println("Math.round(" + negative + ") = " + Math.round(negative));  // -2
        System.out.println("Math.floor(" + negative + ") = " + Math.floor(negative));  // -3.0
        System.out.println("Math.ceil(" + negative + ") = " + Math.ceil(negative));    // -2.0
        
        // ========== MINIMUM AND MAXIMUM ==========
        System.out.println("\n=== MIN & MAX ===");
        
        System.out.println("Math.max(10, 20) = " + Math.max(10, 20));      // 20
        System.out.println("Math.min(10, 20) = " + Math.min(10, 20));      // 10
        System.out.println("Math.max(-5, 5) = " + Math.max(-5, 5));        // 5
        
        // Works with multiple values (chain them)
        int biggest = Math.max(10, Math.max(20, 15));  // Nested max calls
        System.out.println("Max of 10, 20, 15 = " + biggest);  // 20
        
        // ========== TRIGONOMETRY (SOH-CAH-TOA) ==========
        System.out.println("\n=== TRIGONOMETRY (Angles in RADIANS) ===");
        
        // Convert degrees to radians: radians = degrees × π/180
        double degrees = 45;
        double radians = Math.toRadians(degrees);
        
        System.out.println(degrees + "° = " + radians + " radians");
        System.out.println("Math.sin(" + radians + ") = " + Math.sin(radians));   // ~0.707
        System.out.println("Math.cos(" + radians + ") = " + Math.cos(radians));   // ~0.707
        System.out.println("Math.tan(" + radians + ") = " + Math.tan(radians));   // ~1.0
        
        // Inverse functions (return radians)
        double value = 0.5;
        System.out.println("\nMath.asin(" + value + ") = " + Math.asin(value) + " radians");
        System.out.println("Math.acos(" + value + ") = " + Math.acos(value) + " radians");
        System.out.println("Math.atan(" + value + ") = " + Math.atan(value) + " radians");
        
        // Convert back to degrees
        double angleRadians = Math.asin(0.5);
        double angleDegrees = Math.toDegrees(angleRadians);
        System.out.println("asin(0.5) in degrees = " + angleDegrees + "°");
        
        // ========== LOGARITHMS ==========
        System.out.println("\n=== LOGARITHMS ===");
        
        System.out.println("Math.log(10) = natural log ln(10) = " + Math.log(10));   // ~2.302
        System.out.println("Math.log10(100) = log₁₀(100) = " + Math.log10(100));     // 2.0
        
        // ========== RANDOM NUMBERS ==========
        System.out.println("\n=== RANDOM NUMBERS ===");
        
        // Math.random() gives double between 0.0 (inclusive) and 1.0 (exclusive)
        System.out.println("Math.random() = " + Math.random());  // Random 0.0 to 0.999...
        
        // Common patterns for random integers:
        // Random between 0 and 9:
        int random0to9 = (int) (Math.random() * 10);
        System.out.println("Random 0-9: " + random0to9);
        
        // Random between 1 and 6 (dice roll):
        int diceRoll = (int) (Math.random() * 6) + 1;
        System.out.println("Dice roll (1-6): " + diceRoll);
        
        // Random between min and max inclusive:
        int min = 10;
        int max = 20;
        int randomInRange = (int) (Math.random() * (max - min + 1)) + min;
        System.out.println("Random " + min + "-" + max + ": " + randomInRange);
        
        // ========== EXPONENTIAL ==========
        System.out.println("\n=== EXPONENTIAL ===");
        
        System.out.println("Math.exp(1) = e¹ = " + Math.exp(1));      // ~2.718 (e)
        System.out.println("Math.exp(2) = e² = " + Math.exp(2));      // ~7.389
        
        // ========== PRACTICAL EXAMPLES ==========
        System.out.println("\n=== PRACTICAL MATH EXAMPLES ===");
        
        // Example 1: Calculate circle area
        double radius = 5.0;
        double circleArea = Math.PI * Math.pow(radius, 2);
        System.out.println("Circle area (r=" + radius + ") = " + circleArea);
        
        // Example 2: Distance between two points (Pythagorean theorem)
        double x1 = 0, y1 = 0;
        double x2 = 3, y2 = 4;
        double distance = Math.sqrt(Math.pow(x2 - x1, 2) + Math.pow(y2 - y1, 2));
        System.out.println("Distance between (0,0) and (3,4) = " + distance);
        
        // Example 3: Compound interest
        double principal = 1000.0;
        double rate = 0.05;  // 5%
        int years = 10;
        double compoundInterest = principal * Math.pow(1 + rate, years);
        System.out.println("$" + principal + " at " + (rate*100) + "% for " + 
                         years + " years = $" + Math.round(compoundInterest));
        
        // Example 4: Generate random password character
        char randomChar = (char) ((int) (Math.random() * 26) + 'A');  // Random A-Z
        System.out.println("Random uppercase letter: " + randomChar);
    }
}
```

### Math Library Quick Reference

```
CONSTANTS:
Math.PI        - 3.141592653589793
Math.E         - 2.718281828459045

BASIC:
Math.abs(x)    - Absolute value
Math.sqrt(x)   - Square root
Math.cbrt(x)   - Cube root
Math.pow(a, b) - a raised to power b

ROUNDING:
Math.round(x)  - Nearest whole number
Math.floor(x)  - Round down
Math.ceil(x)   - Round up

COMPARISON:
Math.max(a, b) - Larger of two values
Math.min(a, b) - Smaller of two values

TRIG:
Math.sin(x)    - Sine (x in radians)
Math.cos(x)    - Cosine
Math.tan(x)    - Tangent
Math.toRadians(deg) - Degrees to radians
Math.toDegrees(rad) - Radians to degrees

LOG/EXP:
Math.log(x)    - Natural log (ln)
Math.log10(x)  - Base-10 log
Math.exp(x)    - e^x

RANDOM:
Math.random()  - Random 0.0 to 0.999...
```

---

## Practical Examples: Real-World Math Problems

```java
public class RealWorldMath {
    public static void main(String[] args) {
        
        System.out.println("=== REAL-WORLD MATH PROBLEMS ===\n");
        
        // ========== EXAMPLE 1: SHOPPING CART CALCULATOR ==========
        System.out.println("EXAMPLE 1: SHOPPING CART");
        
        double item1Price = 12.99;
        double item2Price = 8.49;
        double item3Price = 24.95;
        
        int item1Qty = 2;
        int item2Qty = 1;
        int item3Qty = 3;
        
        // Calculate subtotal
        double subtotal = (item1Price * item1Qty) + 
                         (item2Price * item2Qty) + 
                         (item3Price * item3Qty);
        
        // Apply 10% discount if over $50
        double discount = 0;
        if (subtotal > 50) {
            discount = subtotal * 0.10;
        }
        
        double afterDiscount = subtotal - discount;
        
        // Add 8% tax
        double taxRate = 0.08;
        double tax = afterDiscount * taxRate;
        
        double total = afterDiscount + tax;
        
        // Display receipt
        System.out.println("=== RECEIPT ===");
        System.out.printf("Item 1: $%.2f × %d = $%.2f\n", item1Price, item1Qty, item1Price * item1Qty);
        System.out.printf("Item 2: $%.2f × %d = $%.2f\n", item2Price, item2Qty, item2Price * item2Qty);
        System.out.printf("Item 3: $%.2f × %d = $%.2f\n", item3Price, item3Qty, item3Price * item3Qty);
        System.out.println("----------------");
        System.out.printf("Subtotal: $%.2f\n", subtotal);
        
        if (discount > 0) {
            System.out.printf("Discount (10%%): -$%.2f\n", discount);
            System.out.printf("After discount: $%.2f\n", afterDiscount);
        }
        
        System.out.printf("Tax (8%%): $%.2f\n", tax);
        System.out.println("================");
        System.out.printf("TOTAL: $%.2f\n", total);
        
        // ========== EXAMPLE 2: BMI CALCULATOR ==========
        System.out.println("\n\nEXAMPLE 2: BMI CALCULATOR");
        
        double weightKg = 70.5;    // Weight in kilograms
        double heightM = 1.75;     // Height in meters
        
        // BMI = weight / (height × height)
        double bmi = weightKg / Math.pow(heightM, 2);
        
        System.out.printf("Weight: %.1f kg\n", weightKg);
        System.out.printf("Height: %.2f m\n", heightM);
        System.out.printf("BMI: %.1f\n", bmi);
        
        // Categorize BMI
        String category;
        if (bmi < 18.5) {
            category = "Underweight";
        } else if (bmi < 25) {
            category = "Normal";
        } else if (bmi < 30) {
            category = "Overweight";
        } else {
            category = "Obese";
        }
        
        System.out.println("Category: " + category);
        
        // ========== EXAMPLE 3: LOAN PAYMENT CALCULATOR ==========
        System.out.println("\n\nEXAMPLE 3: LOAN PAYMENT");
        
        double loanAmount = 25000.0;    // Principal
        double annualRate = 0.05;       // 5% annual interest
        int loanYears = 5;              // 5 year loan
        
        // Monthly interest rate
        double monthlyRate = annualRate / 12;
        
        // Number of payments
        int numberOfPayments = loanYears * 12;
        
        // Monthly payment formula: P × [r(1+r)^n] / [(1+r)^n - 1]
        double monthlyPayment = loanAmount * 
                               (monthlyRate * Math.pow(1 + monthlyRate, numberOfPayments)) / 
                               (Math.pow(1 + monthlyRate, numberOfPayments) - 1);
        
        double totalPaid = monthlyPayment * numberOfPayments;
        double totalInterest = totalPaid - loanAmount;
        
        System.out.printf("Loan amount: $%.2f\n", loanAmount);
        System.out.printf("Interest rate: %.1f%%\n", annualRate * 100);
        System.out.printf("Loan term: %d years\n", loanYears);
        System.out.println("----------------");
        System.out.printf("Monthly payment: $%.2f\n", monthlyPayment);
        System.out.printf("Total payments: $%.2f\n", totalPaid);
        System.out.printf("Total interest: $%.2f\n", totalInterest);
        
        // ========== EXAMPLE 4: GAME PHYSICS (Simple) ==========
        System.out.println("\n\nEXAMPLE 4: GAME PHYSICS");
        
        // Projectile motion: Calculate where a thrown ball lands
        double initialVelocity = 20.0;   // meters/second
        double launchAngle = 45.0;       // degrees
        double gravity = 9.81;           // m/s²
        
        // Convert angle to radians
        double angleRad = Math.toRadians(launchAngle);
        
        // Calculate horizontal and vertical components
        double vx = initialVelocity * Math.cos(angleRad);  // Horizontal velocity
        double vy = initialVelocity * Math.sin(angleRad);  // Vertical velocity
        
        // Time of flight (when ball hits ground)
        double timeOfFlight = (2 * vy) / gravity;
        
        // Horizontal distance traveled
        double distance = vx * timeOfFlight;
        
        // Maximum height
        double maxHeight = Math.pow(vy, 2) / (2 * gravity);
        
        System.out.printf("Initial velocity: %.1f m/s\n", initialVelocity);
        System.out.printf("Launch angle: %.0f°\n", launchAngle);
        System.out.printf("Time of flight: %.2f seconds\n", timeOfFlight);
        System.out.printf("Distance traveled: %.2f meters\n", distance);
        System.out.printf("Maximum height: %.2f meters\n", maxHeight);
        
        // ========== EXAMPLE 5: STATISTICS ==========
        System.out.println("\n\nEXAMPLE 5: BASIC STATISTICS");
        
        int[] testScores = {85, 92, 78, 90, 88, 95, 76, 89, 91, 87};
        
        // Calculate average
        int sum = 0;
        for (int score : testScores) {
            sum += score;
        }
        double average = (double) sum / testScores.length;
        
        // Find minimum and maximum
        int minScore = testScores[0];
        int maxScore = testScores[0];
        
        for (int score : testScores) {
            if (score < minScore) minScore = score;
            if (score > maxScore) maxScore = score;
        }
        
        // Calculate standard deviation
        double sumOfSquares = 0;
        for (int score : testScores) {
            double difference = score - average;
            sumOfSquares += difference * difference;
        }
        double variance = sumOfSquares / testScores.length;
        double stdDev = Math.sqrt(variance);
        
        System.out.println("Test Scores: " + java.util.Arrays.toString(testScores));
        System.out.printf("Average: %.1f\n", average);
        System.out.println("Minimum: " + minScore);
        System.out.println("Maximum: " + maxScore);
        System.out.printf("Standard Deviation: %.2f\n", stdDev);
        
        // Letter grade distribution
        int aCount = 0, bCount = 0, cCount = 0, dCount = 0, fCount = 0;
        for (int score : testScores) {
            if (score >= 90) aCount++;
            else if (score >= 80) bCount++;
            else if (score >= 70) cCount++;
            else if (score >= 60) dCount++;
            else fCount++;
        }
        
        System.out.println("\nGrade Distribution:");
        System.out.println("A: " + aCount + " students");
        System.out.println("B: " + bCount + " students");
        System.out.println("C: " + cCount + " students");
        System.out.println("D: " + dCount + " students");
        System.out.println("F: " + fCount + " students");
    }
}
```

---

## Common Mistakes & Debugging

```java
public class CommonMathMistakes {
    public static void main(String[] args) {
        
        System.out.println("=== COMMON MATH MISTAKES ===\n");
        
        // ========== MISTAKE 1: Integer Division ==========
        System.out.println("MISTAKE 1: Integer Division");
        
        int a = 5;
        int b = 2;
        double result1 = a / b;           // WRONG: 5/2 = 2 (integer division)
        double result2 = (double) a / b;  // CORRECT: 5.0/2 = 2.5
        
        System.out.println("WRONG: 5/2 = " + result1 + " (lost decimal)");
        System.out.println("RIGHT: (double)5/2 = " + result2);
        
        // ========== MISTAKE 2: Operator Precedence ==========
        System.out.println("\nMISTAKE 2: Forgetting PEMDAS");
        
        double wrongAvg = 5 + 10 + 15 / 3;    // WRONG: 15/3=5, +5+10=20
        double rightAvg = (5 + 10 + 15) / 3.0; // CORRECT: (30)/3=10
        
        System.out.println("WRONG: 5 + 10 + 15 / 3 = " + wrongAvg);
        System.out.println("RIGHT: (5 + 10 + 15) / 3 = " + rightAvg);
        
        // ========== MISTAKE 3: Floating Point Precision ==========
        System.out.println("\nMISTAKE 3: Floating Point Errors");
        
        // Computers can't store some decimals exactly in binary
        double tricky = 0.1 + 0.2;
        System.out.println("0.1 + 0.2 = " + tricky);  // Shows 0.30000000000000004
        
        // Fix: Use rounding or BigDecimal for money
        double fixed = Math.round((0.1 + 0.2) * 100.0) / 100.0;
        System.out.println("Fixed (rounded): " + fixed);
        
        // ========== MISTAKE 4: Division by Zero ==========
        System.out.println("\nMISTAKE 4: Division by Zero");
        
        int numerator = 10;
        int denominator = 0;
        
        // This will crash: int crash = numerator / denominator;
        
        // Always check first!
        if (denominator != 0) {
            int safeResult = numerator / denominator;
            System.out.println("Safe division: " + safeResult);
        } else {
            System.out.println("Cannot divide by zero!");
        }
        
        // ========== MISTAKE 5: Overflow ==========
        System.out.println("\nMISTAKE 5: Integer Overflow");
        
        int maxInt = Integer.MAX_VALUE;  // 2,147,483,647
        System.out.println("Max int value: " + maxInt);
        
        int overflow = maxInt + 1;       // Wraps around to negative!
        System.out.println("Max + 1 = " + overflow + " (WRONG!)");
        
        // Solution: Use long or check bounds
        long safeSum = (long) maxInt + 1;
        System.out.println("Using long: " + safeSum + " (CORRECT)");
        
        // ========== MISTAKE 6: Comparing Floating Point ==========
        System.out.println("\nMISTAKE 6: Comparing Floating Point with ==");
        
        double x = 0.1 + 0.2;
        double y = 0.3;
        
        System.out.println("x = 0.1 + 0.2 = " + x);
        System.out.println("y = 0.3");
        
        if (x == y) {
            System.out.println("x == y: TRUE (expected but might fail due to precision)");
        } else {
            System.out.println("x == y: FALSE (due to floating point precision)");
        }
        
        // Correct way: Compare with tolerance
        double tolerance = 0.000001;
        if (Math.abs(x - y) < tolerance) {
            System.out.println("x ≈ y (within tolerance)");
        }
        
        // ========== DEBUGGING TIPS ==========
        System.out.println("\n=== DEBUGGING TIPS ===");
        
        int value1 = 5;
        int value2 = 2;
        double finalResult = 0;
        
        // TIP 1: Print intermediate values
        System.out.println("\nTIP 1: Print step-by-step");
        System.out.println("value1 = " + value1);
        System.out.println("value2 = " + value2);
        
        double intermediate = (double) value1 / value2;
        System.out.println("(double) value1 / value2 = " + intermediate);
        
        finalResult = intermediate * 100;
        System.out.println("× 100 = " + finalResult);
        
        // TIP 2: Use parentheses to force order
        System.out.println("\nTIP 2: Use parentheses for clarity");
        
        int unclear = 2 + 3 * 4 / 2 - 1;      // Hard to read
        int clear = 2 + ((3 * 4) / 2) - 1;    // Clear order
        
        System.out.println("Unclear: 2 + 3 * 4 / 2 - 1 = " + unclear);
        System.out.println("Clear: 2 + ((3 * 4) / 2) - 1 = " + clear);
        
        // TIP 3: Check data types
        System.out.println("\nTIP 3: Know your data types");
        
        Object[] values = {5, 5.0, (double)5, 5/2, 5.0/2};
        
        for (Object val : values) {
            System.out.println(val + " is type: " + val.getClass().getSimpleName());
        }
        
        // TIP 4: Test with simple values
        System.out.println("\nTIP 4: Test with simple cases");
        
        // If formula works for 1, should work for others
        double test1 = calculateTax(1.00, 0.10);  // Should be 0.10
        double test2 = calculateTax(100.00, 0.10); // Should be 10.00
        
        System.out.println("Tax on $1.00 (10%) = $" + test1);
        System.out.println("Tax on $100.00 (10%) = $" + test2);
        
        // TIP 5: Use Math.round for display
        System.out.println("\nTIP 5: Format output nicely");
        
        double messy = 19.987654321;
        System.out.println("Messy: " + messy);
        System.out.println("Rounded to 2 decimals: " + Math.round(messy * 100.0) / 100.0);
        System.out.println("Formatted: $" + String.format("%.2f", messy));
    }
    
    public static double calculateTax(double amount, double rate) {
        return amount * rate;
    }
}
```

---

## Visual Learning Aids

### Mental Models for Understanding Variables and Math

#### Model 1: The Scoreboard Analogy
```
Think of variables like a basketball scoreboard:

int homeScore = 0;    // Score starts at 0
homeScore = homeScore + 2;  // Home team scores 2 points
homeScore += 3;       // Home team scores 3 more (now 5)
homeScore++;          // Free throw (now 6)

// The variable tracks changing values over time
```

#### Model 2: The Recipe Converter
```
Cooking for 1 person vs 4 people:

int servings = 1;
double flourCups = 2.0 * servings;    // 2 cups for 1
double sugarCups = 1.5 * servings;    // 1.5 cups for 1

servings = 4;  // Now cooking for 4
flourCups = 2.0 * servings;  // Automatically 8 cups
sugarCups = 1.5 * servings;  // Automatically 6 cups

// Variables let you change input, get new output
```

#### Model 3: The Bank Account Tracker
```
double balance = 100.00;  // Start with $100
balance = balance - 25.99;  // Buy coffee
balance = balance + 500.00; // Get paycheck
balance = balance * 1.01;   // Add 1% interest

// Variables accumulate changes
```

### Quick Reference Card

```java
// DECLARATION & ASSIGNMENT
int x;           // Create integer variable x
x = 5;           // Put 5 in x
int y = 10;      // Create y and put 10 in it

// BASIC MATH
int sum = 5 + 3;      // 8
int diff = 10 - 4;    // 6  
int prod = 6 * 7;     // 42
int quot = 20 / 4;    // 5
int rem = 17 % 5;     // 2

// COMPOUND ASSIGNMENT
score += 5;      // score = score + 5
score -= 3;      // score = score - 3
score *= 2;      // score = score * 2
score /= 4;      // score = score / 4
score %= 4;      // score = score % 4

// INCREMENT/DECREMENT
count++;         // count = count + 1 (POST)
++count;         // count = count + 1 (PRE)
count--;         // count = count - 1 (POST)
--count;         // count = count - 1 (PRE)

// TYPE CONVERSION
double d = (double) 5 / 2;    // 2.5
int i = (int) 3.7;            // 3 (truncates)
int code = (int) 'A';         // 65
char letter = (char) 66;      // 'B'

// COMMON MATH FUNCTIONS
Math.abs(-5)              // 5
Math.sqrt(25)             // 5.0
Math.pow(2, 3)            // 8.0
Math.round(3.7)           // 4
Math.max(10, 20)          // 20
Math.min(10, 20)          // 10
Math.random()             // Random 0.0-0.999...
```

### Practice Problems (Try These!)

```java
public class PracticeProblems {
    public static void main(String[] args) {
        System.out.println("=== PRACTICE PROBLEMS ===\n");
        
        // PROBLEM 1: Convert Fahrenheit to Celsius
        // Formula: C = (F - 32) × 5/9
        double fahrenheit = 77.0;
        // YOUR CODE HERE
        
        // PROBLEM 2: Calculate pizza area
        // Formula: Area = π × radius²
        double diameter = 14.0;  // inches
        // YOUR CODE HERE
        
        // PROBLEM 3: Compound interest
        // Formula: A = P(1 + r/n)^(nt)
        double principal = 1000.0;
        double rate = 0.05;  // 5%
        int years = 10;
        int compoundsPerYear = 12;  // monthly
        // YOUR CODE HERE
        
        // PROBLEM 4: Find the hypotenuse
        // Pythagorean theorem: c = √(a² + b²)
        double a = 3.0;
        double b = 4.0;
        // YOUR CODE HERE
        
        // PROBLEM 5: Time conversion
        // Convert 3675 seconds to hours, minutes, seconds
        int totalSeconds = 3675;
        // YOUR CODE HERE
        
        System.out.println("\nCheck your answers:");
        System.out.println("1. 77°F = 25°C");
        System.out.println("2. 14\" pizza area ≈ 153.94 in²");
        System.out.println("3. $1000 at 5% for 10 years ≈ $1647.01");
        System.out.println("4. Hypotenuse of 3-4-5 triangle = 5.0");
        System.out.println("5. 3675 seconds = 1 hour, 1 minute, 15 seconds");
    }
}
```

### Solutions
```java
// SOLUTION 1:
double celsius = (fahrenheit - 32) * 5.0/9.0;

// SOLUTION 2:
double radius = diameter / 2.0;
double pizzaArea = Math.PI * Math.pow(radius, 2);

// SOLUTION 3:
double compound = principal * Math.pow(1 + rate/compoundsPerYear, 
                                      compoundsPerYear * years);

// SOLUTION 4:
double hypotenuse = Math.sqrt(Math.pow(a, 2) + Math.pow(b, 2));

// SOLUTION 5:
int hours = totalSeconds / 3600;
int remainingSeconds = totalSeconds % 3600;
int minutes = remainingSeconds / 60;
int seconds = remainingSeconds % 60;
```