## swapping of two nos without using 3rd variable

//program to swap two nos without using 3rd variable
#include<stdio.h>
void swap(int a,int b);
int main()
{
    int a,b;
    printf("Enter the values of a and b: ");
    scanf("%d%d",&a,&b);
    swap(a,b);
}
void swap(int a, int b)
{
    //int a,b; //a=3 b=2
    a=a-b;    //a=1
    b=a+b ;    //b=3
    a=b-a;    //a=2
    printf("swapped nos are: %d%d",a , b);
}
## 