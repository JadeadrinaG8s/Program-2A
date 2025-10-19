# Program-2A
C module 2
EX NO-2)a)a C Program to print 1 to n odd numbers.
DATE:19/10/25
NAME:JADE ADRINA J
REF NO:25017000
AIM:TO Write a C Program to print 1 to n odd numbers.
ALGORITHM:1)to take n as a input from the user.2)to run the loop n times.3) check if the number is a odd number 4)print the odd numbers using printf() function.
PROGRAM:
```
#include<stdio.h>
int main()
{
    int i,n;
    scanf("%i",&n);
    for(i=1;i<=n;i++)
    {
        if(i%2!=0)
        {
            printf("%d ",i);
        }
    }
    return 0;
}
```
OUTPUT:
<img width="609" height="182" alt="Screenshot 2025-10-19 200314" src="https://github.com/user-attachments/assets/d4f54160-6031-4b1a-9fe4-58ac01994309" />
RESULT:
thus,a C Program to print 1 to n odd numbers has been executed successfully.
