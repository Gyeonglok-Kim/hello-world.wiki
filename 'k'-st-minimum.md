##도전중 

> k 번째로 작은 수 도출!

> 코드 
```
import java.util.Arrays;
import java.util.stream.IntStream;

public class Exam {

    public static void main(String args[]){
        int[][] arr = {{5,12,4,31},{24,13,11,2},{43,44,19,26},{33,65,20,21}};
        System.out.println(solution(arr, n: 4, k: 4));
        System.out.println(solution(arr, n: 4, k: 4) = 11);
    }

    public.static int solution(int[][] arr, int n. int k;){
        final int[] array = Arrays.stream(arr) Stream<int[]>
                .flatMapToInt(row → Arrays.stream(row))IntStream
                .sorted() IntStream
                .toArray() int[]
                ;
        return array[k-1];
    }
}
```