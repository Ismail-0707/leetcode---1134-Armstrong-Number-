# Armstrong Number

## Problem Statement

Given an integer `n`, determine whether it is an Armstrong Number.

An Armstrong Number is a number that is equal to the sum of its digits raised to the power of the total number of digits.

## Example

Input:
```text
153
```

Output:
```text
Armstrong
```

Explanation:

For 153, the number of digits is 3.

1³ + 5³ + 3³ = 1 + 125 + 27 = 153

Since the sum equals the original number, 153 is an Armstrong Number.

## Approach

1. Store the original number.
2. Count the number of digits.
3. Extract each digit using `% 10`.
4. Raise each digit to the power of the digit count.
5. Add the results.
6. Compare the sum with the original number.
7. If both are equal, the number is an Armstrong Number.

## Java Solution

```java
import java.util.*;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        int original = n;

        int digits = String.valueOf(n).length();
        int sum = 0;

        while (n > 0) {
            int digit = n % 10;
            sum += (int)Math.pow(digit, digits);
            n /= 10;
        }

        if (sum == original) {
            System.out.println("Armstrong");
        } else {
            System.out.println("Not an Armstrong");
        }
    }
}
```

## Complexity Analysis

- **Time Complexity:** O(d)
- **Space Complexity:** O(1)

Where `d` is the number of digits in the given number.

## Tags

`Math` `Number Theory` `Basic Programming`
