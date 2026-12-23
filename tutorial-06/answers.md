# Tutorial 06 — Answers
TIANG XIN YUAN 24082911

### Question 1
Write statements for each of the following

a. Define a static method that returns the maximum number from 3 integer
   parameters.
``` 
public static int max (int a, int b, int c){
    
    int max = num1;
    
    if (num2 > max){
        max = num2;
    }
    
    if (num3 > max){
        max = num3;
    }
    
    return max;

}

```
   
b. Define a static method that that determine whether the given integer is a
   square number.
``` 
public static boolean isSquare (int num) {
    
    if (num < 0){
        return false;
    }
    
    int x = (int) Math.sqrt(num);
    
    root * root = num;
    
    return root;
}
```
   c. Define a static method that use to compute combination function C(n,k).
   C(n,k) gives the number of different k-element subsets that can be found in a
   given set of n elements. C(n,k) = n! / (k! (n-k)!
``` 
public static double factorial(int n){
   double result = 1;
   
   for (int i = 1; i <= n; i++){
      result *= i;
   }
   return result;
}   

public static double combination(int n, int k){
   
   if (n < 0 || k < 0 || k > n){
      return 0;
   }
   
   return factorial(n) / (factorial(k) * factorial(n - k);
}  
```

   d. Define a static method that used to determine whether the parameter is a
   pentagonal number. A pentagonal number is a figurate number that extends
   the concept of triangular and square numbers to the pentagon. Pn = ½ n(3n -1)
``` 
public static void main(){
   
   Scanner input = new Scanner(System.in);
   System.out.print("Enter a number");
   int n = input.nextInt;
   
   System.out.println(isPentagonal(n));
}
   
public static boolean isPentagonal(int n){
   
   if (n <= 0){
      return false;
   }
   
   double N = (1 + Math.sqrt(1 + 24.0 * n)) / 6;
   
   return N == (int) N;
   

```

   e. Define a static method that displays the number of letters and the number of
   digits of a String parameter.

``` 
public static void main(){
   
   Scanner scanner = new Scanner(System.in);
   String input = nextLine.scanner;
      
   int letters = 0;
   int digits = 0;
}

public static void count (String input){

   
   for (int i = 0; i < input.length(); i++){
      
      char ch = input.charAt(i);
      
      if (Character.isLetter(ch)){
         letters++;
      }
      
      else if (Character.isDigit(ch)){
         digits++;
      }
   }
   
   System.out.println(letters);
   System.out.println(digits);
}
   
```

   f. Define a static void method that generates 10 random numbers within 0 to 100
   to the method’s parameter. The random numbers can be accessed by the main
   method.
``` 
import java.util.Random;

public static void generateRandom (int[] numbers){

   Random random = new Random();
   
   for (int i = 0; i < 10; i++){
      numbers[i] = random.nextInt(101);
   }
}

void main(){
   
   generateRandom(numbers);
   
   for (int i = 0; i < numbers.length; i++;
      System.out.println(numbers[i]);
   }
   
}
     
```

   g. Define a static void method that returns the area and the circumference of a
   circle given the argument is radius. Area = πr2
   and Circumference = 2 πr.
``` 

public static void calculateCircle(double radius) {

    double area = Math.PI * radius * radius;

    double circumference = 2 * Math.PI * radius;

    System.out.println("Area: " + area);

    System.out.println("Circumference: " + circumference);
}

void main() {
    calculateCircle(5);
}
```

   h. Define a static method that generate random number within 0 – 10. The
 method will return the first random number that generate twice.

``` 
import java.util.Random;

public static int firstRepeatedNumber() {

    Random random = new Random();

    boolean[] appeared = new boolean[11];

    while (true) {

        int num = random.nextInt(11);

        if (appeared[num]) {
            return num;
        }

        appeared[num] = true;
    }
}

void main() {
    System.out.println(firstRepeatedNumber());
}
```

### Question 2
Write a program that consists of a method that can display three numbers in
   decreasing order
``` 
public static void displayDescending(int a, int b, int c) {

    int temp;

    if (a < b) {
        temp = a;
        a = b;
        b = temp;
    }

    if (a < c) {
        temp = a;
        a = c;
        c = temp;
    }

    if (b < c) {
        temp = b;
        b = c;
        c = temp;
    }

    System.out.println(a + " " + b + " " + c);
}

void main() {

    displayDescending(10, 30, 20);

}
```