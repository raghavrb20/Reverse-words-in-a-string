# Reverse-words-in-a-string
Given an input string s, reverse the order of the words.  A word is defined as a sequence of non-space characters. The words in s will be separated by at least one space.  Return a string of the words in reverse order concatenated by a single space.  Note that s may contain leading or trailing spaces or multiple spaces between two words..
Given an input string s, reverse the order of the words.

A word is defined as a sequence of non-space characters. The words in s will be separated by at least one space.

Return a string of the words in reverse order concatenated by a single space.

Note that s may contain leading or trailing spaces or multiple spaces between two words. The returned string should only have a single space separating the words. Do not include any extra spaces.

 

Example 1:

Input: s = "the sky is blue"
Output: "blue is sky the"
Example 2:

Input: s = "  hello world  "
Output: "world hello"
Explanation: Your reversed string should not contain leading or trailing spaces.
Example 3:

Input: s = "a good   example"
Output: "example good a"
Explanation: You need to reduce multiple spaces between two words to a single space in the reversed string.
 

Constraints:

1 <= s.length <= 104
s contains English letters (upper-case and lower-case), digits, and spaces ' '.
There is at least one word in s.



code:
class Solution {
    // Recursive helper
    private String reverse(String[] words, int index) {
        if (index >= words.length) return "";
        if (index == words.length - 1) {
            return words[index];
        }
        String rest = reverse(words, index + 1);
        return rest + " " + words[index];
    }

    public String reverseWords(String s) {
        if (s == null) return "";
        s = s.trim();
        if (s.isEmpty()) return "";

        String[] words = s.split("\\s+");
        return reverse(words, 0);
    }
}


