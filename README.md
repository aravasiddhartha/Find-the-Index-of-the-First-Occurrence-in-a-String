class Solution(object):
    def strStr(self, haystack, needle):
        """
        :type haystack: str
        :type needle: str
        :rtype: int
        """
        # If needle is an empty string, convention says return 0
        if needle == "":
            return 0
        
        h_len = len(haystack)
        n_len = len(needle)
        
        # We only need to iterate until the start index where needle could fully fit
        for i in range(h_len - n_len + 1):
            # Check substring from i of length n_len
            if haystack[i : i + n_len] == needle:
                return i
        
        # If we never found it
        return -1
        
