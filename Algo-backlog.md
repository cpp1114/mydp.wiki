### REV TILL 11 JAN
>> https://www.geeksforgeeks.org/find-all-possible-trees-with-given-inorder-traversal/
>> https://www.geeksforgeeks.org/inorder-tree-traversal-without-recursion/
>> stack, state related traversal of a binary tree.
void traverse(node *tree)
{
	if (tree == nullptr)
		return;

	stnode nd(tree, 1);
	stack<stnode> st;
	st.push(nd);

	while (st.empty() == false)
	{
		stnode cur = st.top();
		st.pop();
		if (cur.cur == nullptr)
			continue;
		
		switch (cur.state)
		{
		case 1:
			st.push(stnode(cur.cur, 2));
			st.push(stnode(cur.cur->l, 1));
			break;
		case 2:
			st.push(stnode(cur.cur, 3));
			cout<<cur.cur->d <<" ";
			break;
		case 3:
			st.push(stnode(cur.cur->r, 1));
			break;
		}
	}
}

>> https://www.geeksforgeeks.org/construct-a-special-tree-from-given-preorder-traversal/
>> https://www.geeksforgeeks.org/maximum-sum-nodes-binary-tree-no-two-adjacent/
>> https://www.geeksforgeeks.org/diameter-of-a-binary-tree/

DYNAMIC PROG:

https://www.geeksforgeeks.org/friends-pairing-problem/



### DP Rev 06 APR
* https://www.geeksforgeeks.org/dynamic-programming/
* ??? https://www.geeksforgeeks.org/maximum-sum-pairs-specific-difference/
* https://www.geeksforgeeks.org/maximum-subsequence-sum-such-that-no-three-are-consecutive/
* https://www.geeksforgeeks.org/friends-pairing-problem/
* https://www.geeksforgeeks.org/dynamic-programming-set-11-egg-dropping-puzzle/

### DP REV 5 APR

* https://www.geeksforgeeks.org/ugly-numbers/
* https://www.geeksforgeeks.org/dynamic-programming-set-13-cutting-a-rod/


* LONGEST COMMON SUBSTRING DP -- learn it using dp table
* LOGEST COMMON SUBSEQUENCE DP -- learn it using dp table

### STRING REV 04-APR
* https://www.geeksforgeeks.org/find-the-smallest-window-in-a-string-containing-all-characters-of-another-string/
* https://www.geeksforgeeks.org/count-number-of-substrings-with-exactly-k-distinct-characters/
* https://www.geeksforgeeks.org/count-words-whose-th-letter-either-1-th-th-i1-th-letter-given-word/
* https://www.geeksforgeeks.org/count-strings-can-formed-using-b-c-given-constraints/
* https://www.geeksforgeeks.org/count-palindromic-subsequence-given-string/

* https://www.geeksforgeeks.org/number-subsequences-form-ai-bj-ck/
* https://www.geeksforgeeks.org/count-distinct-subsequences/

* Longest common subsequence : printing
* Shortest common supersequence and printing
* Longest palindromic substring : Manacher's algorithm

* Pattern matching using KMP, Robin Karp.

* https://www.geeksforgeeks.org/count-palindromic-subsequence-given-string/


* VIMP
* https://www.geeksforgeeks.org/find-excel-column-name-given-number/