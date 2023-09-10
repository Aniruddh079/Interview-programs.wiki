_**# NTH FIBONACCI NUMBER**_

##Using recursion

int nthFibonacci(int n){
        
        if (n==1 || n==2)
        return 1;
        else return (nthFibonacci(n-1)+nthFibonacci(n-2))%1000000007;
    }