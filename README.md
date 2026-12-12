# C-PROGRAMMING-PRACTICE2

#include <stdio.h>
int main ()
{

int i,n,arr[n];
printf("Enter the no.of inputs : ");
scanf("%d",&n);
int largest,smallest;

for(i=0;i<n;i++)
  {
    printf("Enter %d input : ",i+1);
    scanf("%d",&arr[i]);
  
    largest=arr[0];
    if(arr[i]>largest)
    {
       largest=arr[i]; 
      
    }

    smallest=arr[0];
    if(arr[i]<smallest)
    {
        smallest = arr[i];
       
    }
 
  }
   printf("Largest value : %d\n",largest);
    printf("Smallest value : %d",smallest);
  return 0 ;
}
