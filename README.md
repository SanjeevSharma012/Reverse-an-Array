🔁 Reverse Array in Java
📌 Problem Statement

Given an array of integers, reverse the array in-place without using extra space.

💡 Approach

We use the Two Pointer Technique:

Initialize two pointers:
lp (left pointer) at the beginning (0)
rp (right pointer) at the end (n - 1)
Swap elements at lp and rp
Move:
lp forward (lp++)
rp backward (rp--)
Continue until lp < rp
🧠 Algorithm Steps
Start with two pointers at both ends of the array
Swap elements at both pointers
Move pointers toward the center
Repeat until pointers meet
💻 Code Implementation
class Solution {
    public void reverseArray(int arr[]) {
        int n = arr.length;
        int lp = 0, rp = n - 1;

        while (lp < rp) {
            int temp = arr[lp];
            arr[lp] = arr[rp];
            arr[rp] = temp;
            lp++;
            rp--;
        }
    }
}
⏱️ Time & Space Complexity
Complexity Type	Value
Time Complexity	O(n)
Space Complexity	O(1)
📊 Example

Input:

arr = [1, 2, 3, 4, 5]

Output:

[5, 4, 3, 2, 1]

Author
Sanjeev Sharma
