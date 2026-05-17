#include<stdio.h>
int main()

{
  int a,b,c;

  printf("Enter your 1st number: ");
  scanf("%d",&a);
  printf("Enter your 2nd number: ");
  scanf("%d",&b);
  printf("Enter your 3rd number: ");
  scanf("%d",&c);

  if(a>b)
  {
      if(a>c)
      {
          printf("%d is largest. \n",a);
      }
       else if (c>a)
      {
          printf("%d is largest. \n",c);
      }
  }
    else if (b>a)
  {
      if(b>c)
       {
          printf("%d is largest. \n",b);
      }
      else if(c>b)
         {
          printf("%d is largest. \n",c);
      }
  }

return 0;
}

