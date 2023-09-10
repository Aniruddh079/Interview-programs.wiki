# 1. NTH FIBONACCI NUMBER

## Using recursion

int nthFibonacci(int n){
        
        if (n==1 || n==2)
        return 1;
        else return (nthFibonacci(n-1)+nthFibonacci(n-2));
    }