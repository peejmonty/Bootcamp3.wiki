1.
public static int Sum(int n) {
    if(n < 0)
        return 0;
    else
        return n + sum(n-1); 

2.
public static int findMin(int[] a) {
    int max = a.length - 1;
    int min = a[max];
    min = findMin(a, min, max);
}
public static int findMin(int[] a, int min, max) {
    if(max == 0) 
        return min;
    else if(min > a[max]) {
        min = a[max];
        return findMin(a, min, max - 1);
    }
    else
        return findMin(a, min, max -1);
}

3.
public static int findSum(int[] a) {
    int sum;
    sum = findSum(a, 0, a.length-1) {
}
public static int findSum(int[] a, int min, int max) {
    if (min > max) 
        return 0;
    else
        return a[min] + findSum(a, min+1, max);