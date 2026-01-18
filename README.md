# Interactive-Calculator-
import java.util.Scanner;

public class CalculatorDemo {

    // Static variable (class-level)
    static double pi = 3.14159;

    // Instance variable (object-level)
    int instanceValue = 10;

    public static void main(String[] args) {

        // Local variables (method-level)
        byte b = 10;          // 1 byte
        short s = 100;        // 2 bytes
        int i = 1000;         // 4 bytes
        long l = 100000L;     // 8 bytes
        float f = 10.5f;      // 4 bytes
        double d = 20.99;     // 8 bytes
        char c = 'A';         // 2 bytes
        boolean flag = true;  // true/false

        Scanner sc = new Scanner(System.in);

        // Taking user input
        System.out.print("Enter first number: ");
        double num1 = sc.nextDouble();

        System.out.print("Enter second number: ");
        double num2 = sc.nextDouble();

        // Basic arithmetic operations
        double sum = num1 + num2;
        double diff = num1 - num2;
        double product = num1 * num2;

        // Handling invalid input (division by zero)
        if (num2 != 0) {
            double quotient = num1 / num2;
            System.out.printf("Division: %.2f%n", quotient);
        } else {
            System.out.println("Division not possible (division by zero)");
        }

        // Type casting
        int castedValue = (int) d; // Explicit casting
        double autoCast = i;       // Implicit casting

        // Formatted output
        System.out.printf("Sum: %.2f%n", sum);
        System.out.printf("Difference: %.2f%n", diff);
        System.out.printf("Product: %.2f%n", product);

        System.out.println("Explicit Casting (double to int): " + castedValue);
        System.out.println("Implicit Casting (int to double): " + autoCast);

        sc.close();
    }
}
