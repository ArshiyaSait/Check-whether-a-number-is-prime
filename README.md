# Check-whether-a-number-is-prime
num = int(input("Enter an integer: "))
if num > 1:
    isprime = True  # assume number is prime
    for i in range(2, int(num ** 0.5) + 1):
        if num % i == 0:
            isprime = False
            break
    if isprime:
        print(num, "is a prime number")
    else:
        print(num, "is not a prime number")
else:
    print(num, "is not a prime number")

OUTPUT:
Enter an integer: 17
17 is a prime number
