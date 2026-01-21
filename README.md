# Find-smallest-letter-greater-than-target
import java.util.*;
public class ques2 {
    public static void main(String[] args){
        Scanner sc=new Scanner(System.in);
        int n=sc.nextInt();
        char[] let=new char[n];
        for(int i=0;i<n;i++){
            let[i]=sc.next().charAt(0);
        }
        char target=sc.next().charAt(0);
        char result=smallestLetter(let,target);
        System.out.println(result);
    }
        static char smallestLetter(char[] let,char target){
            int start=0;
            int end=let.length-1;
            while(start<=end){
                int mid=start+(end-start)/2;
                if(target<let[mid]){
                    end=mid-1;
                }else{
                    start=mid+1;
                }
            }
            return let[start%let.length];


    }
    
}
