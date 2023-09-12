# 1. NTH FIBONACCI NUMBER

## Using for loop

int nthFibonacci(int n){

        int arr[n+1];
        arr[0]=0;
        arr[1]=1;
        if (n==1 || n==2)
        return 1;
        
        for(int i=2;i<=n;i++)
        {
            arr[i]=(arr[i-1]+arr[i-2])%1000000007;
        }
        return arr[n];
    }

## Using recursion

int nthFibonacci(int n){
        
        if (n==1 || n==2)
        return 1;
        else return (nthFibonacci(n-1)+nthFibonacci(n-2));
    }

# 8. REVERSE A STRING

    string reverseWord(string str)
    {
         int start=0, end=str.length()-1;
         char temp;
         while(start<=end)
         {
             temp=str[start];
             str[start]=str[end];
             str[end]=temp;
             
             start++;
             end--;
         }
         return str;
    }
