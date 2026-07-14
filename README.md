# Missing-In-Array

package arrays;

public class MissinginArray {
    int missingNum(int arr[]){
        long n = arr.length + 1;
        long sum = n * (n + 1) / 2;
        long arraySum = 0;
        for(long ele : arr){
            arraySum += ele;
        }
        return (int)(sum - arraySum);
    }
}
