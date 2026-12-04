#include <stdio.h>

int main()
{
    int Ram,Shyam,Ajay;
    
    printf("enter the age of Ram, Shyam, Ajay: ");
    scanf("%d%d%d",&Ram,&Shyam,&Ajay);
    
    if(Ram<Shyam&&Ram<Ajay){
    printf("Ram is youngest");
    }
    else if(Shyam<Ram&&Shyam<Ajay){
    printf("Shyam is youngest");
    }
    else if(Ajay<Ram&&Ram<Shyam){
    printf("Ajay is youngest");
    }
    else{
    printf("Two or more are having same age");
    }

    return 0;
}
