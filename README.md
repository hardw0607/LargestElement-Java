# LargestElement-Java
LargestElement Java
public class LargestElement {
    public static void main(String[] args) {
        int[] arr = {10, 25, 3, 99, 45};  // sample array

        int max = arr[0]; // assume first element is largest

        for (int i = 1; i < arr.length; i++) {
            if (arr[i] > max) {
                max = arr[i]; // update max if bigger element found
            }
        }

        System.out.println("Largest element = " + max);
    }
}
#output
#Largest element = 99
