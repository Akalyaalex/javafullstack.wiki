Welcome to the javafullstack wiki!
QN 1. JAVA PROGRAM TO PRINT SUM,MULTIPLY,SUBTRACT,DIVIDE,REMAINDER OF TWO NUMBERS
import java.util.Scanner;
                 
public class JavaProgram
{
    public static void main(String args[])
  {
    int first, second, add, subtract, multiply,remainder;
    float divide;
    Scanner scanner = new Scanner(System.in);

    System.out.print("Enter Two Numbers : ");
    first = scanner.nextInt();
    second = scanner.nextInt();

    add = first + second;
    subtract = first - second;
    multiply = first * second;
    divide = (float) first / second;
    remainder= first%second;

    System.out.println("Sum = " + add);
    System.out.println("\nDifference = " + subtract);
    System.out.println("Multiplication = " + multiply);
    System.out.println("Division = " + divide);
    System.out.println("Remainder= "+remainder);
    
  }
}
//OUTPUT//
****
![QN1](QN1)