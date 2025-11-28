# Valid-Parenthesis
class Solution:
    def isValid(self, s):
        st = []
        mapping = {')': '(', ']': '[', '}': '{'}
        for char in s:
            if char in mapping:
                if st:
                    top=st.pop()
                else:
                    top='#'
                if mapping[char] != top:
                    return False
            else:
                st.append(char)
        return not st
