# aadarsh
#include <stdio.h>
#include <stdlib.h>

/*
 * Iterative Fibonacci
 * Prints the first N Fibonacci numbers and computes the Nth Fibonacci (0-based).
 * Uses unsigned long long (safe up to F(93)).
 */

unsigned long long fib_iter(unsigned int n) {
    if (n == 0) return 0;
    if (n == 1) return 1;
    unsigned long long a = 0, b = 1, c;
    for (unsigned int i = 2; i <= n; ++i) {
        c = a + b;
        a = b;
        b = c;
    }
    return b;
}

int main(void) {
    unsigned int N;
    printf("Enter number of Fibonacci terms to print (N): ");
    if (scanf("%u", &N) != 1) {
        fprintf(stderr, "Invalid input\n");
        return 1;
    }

    if (N == 0) {
        printf("No terms to print.\n");
        return 0;
    }

    printf("Fibonacci series (first %u terms):\n", N);
    for (unsigned int i = 0; i < N; ++i) {
        printf("%llu", fib_iter(i));
        if (i + 1 < N) printf(" ");
    }
    printf("\n");

    // Example: print the N-th term (0-based)
    printf("The %uth Fibonacci number (0-based index) is: %llu\n", N - 1, fib_iter(N - 1));

    return 0;
}
