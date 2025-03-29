## Java Interfaces, Abstract Classes, and Subclasses - Notes
 
**1. Need for Interface, Abstract Class, and Subclasses:**
 
* **Interface:**

    * Achieving multiple inheritance of type.

    * Defining contracts (guaranteed method implementations).

    * Decoupling implementation from specification.

    * Enabling polymorphism.
 
* **Abstract Class:**

    * Providing a common base for subclasses.

    * Enforcing common behavior (abstract methods).

    * Providing partial implementation (concrete methods).

    * Used when there's an "is-a" relationship and shared functionality with specific implementations required.
 
* **Subclasses:**

    * Specializing and extending superclass functionality.

    * Promoting code reusability through inheritance.

    * Enabling polymorphism (treating subclass objects as superclass objects).
 
**2. Advantage of Using Abstraction:**
 
* Reduced complexity (hiding implementation details).

* Increased reusability of abstracted components.

* Improved maintainability (changes in implementation less likely to affect the interface).

* Enhanced flexibility (allowing different implementations of the same concept).

* Better design (modular and well-organized).
 
**3. Rules on Return Types and Throws in Case of Overriding Method:**
 
* **Return Type (Covariant Return Types - Since Java 5):**

    * Can be the same as the overridden method's return type.

    * Can be a more specific subtype of the overridden method's return type.
 
* **Throws Clause:**

    * Cannot throw a broader checked exception than the overridden method.

    * Can throw the same checked exceptions as the overridden method.

    * Can throw a narrower checked exception (subtype).

    * Can throw unchecked exceptions (even if not declared by the overridden method).

    * Can choose not to throw any exceptions.
 
**4. Method Hiding and Variable Hiding:**
 
* **Method Hiding (for `static` methods):**

    * Occurs when a subclass declares a `static` method with the same signature as a `static` method in its superclass.

    * The method called depends on the reference type.
 
    ```java

    class Superclass {

        public static void display() {

            System.out.println("Superclass static method");

        }

    }
 
    class Subclass extends Superclass {

        public static void display() {

            System.out.println("Subclass static method");

        }

    }
 
    public class Main {

        public static void main(String[] args) {

            Superclass sup = new Superclass();

            Subclass sub = new Subclass();

            Superclass supRef = new Subclass();
 
            sup.display();     // Output: Superclass static method

            sub.display();     // Output: Subclass static method

            supRef.display();  // Output: Superclass static method (method hiding)

        }

    }

    ```
 
* **Variable Hiding (for instance and static variables):**

    * Occurs when a subclass declares a variable with the same name as a variable in its superclass.

    * The subclass's variable hides the superclass's variable.

    * Accessing the variable within the subclass gets the subclass's variable. Use `super` to access the superclass's variable.

    * The variable accessed through a superclass reference pointing to a subclass object will be the superclass's variable.
 
    ```java

    class Superclass {

        public String message = "Superclass message";

    }
 
    class Subclass extends Superclass {

        public String message = "Subclass message";
 
        public void printMessages() {

            System.out.println("Subclass message: " + message);

            System.out.println("Superclass message: " + super.message);

        }

    }
 
    public class Main {

        public static void main(String[] args) {

            Subclass sub = new Subclass();

            sub.printMessages();

            // Output:

            // Subclass message: Subclass message

            // Superclass message: Superclass message
 
            Superclass supRef = new Subclass();

            System.out.println("Message from superclass reference: " + supRef.message);

            // Output: Message from superclass reference: Superclass message (variable hiding)

        }

    }

    ```
 
**Key Differences:**
 
* **Overriding:** Instance methods, runtime polymorphism.

* **Hiding:** `static` methods and variables, determined by reference type at compile time.
 