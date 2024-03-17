Welcome to the MySeleniumProject wiki!
# <b>Programs</b>: (See  Time complexity and include all positive ,negative and edge case inputs)

## * Anagram

## Longest Palindrome  Lkusmadamhj

## Group anagrams -[rat,nab,bat,tab,art,ban] ->[rat,art,bat,tab,nab,ban] 

` static void Main(string[] args)
    {
   List<string> anaList = new List<string>(){"cat","tac","act","hello","ohell"};
    GroupAnagram(anaList);
   

    }
    public static void GroupAnagram(List<string> listana)
    {
         Dictionary<string, List<string>> dictionaryAna = new Dictionary<string, List<string>>() { };
            foreach (string val in listana)
            {
                char[] characterArray = val.ToCharArray();
                Array.Sort(characterArray);
                string sortedString = new string (characterArray);
                if (!dictionaryAna.ContainsKey(sortedString))
                {
                    dictionaryAna.Add(sortedString, new List<string>() { val });

                }
                else
                {
                    dictionaryAna[sortedString].Add(val);
                }
            }
            foreach (var item in dictionaryAna)
            {
                foreach(var value in item.Value)
                {
                    Console.Write(value);
                    Console.Write(",");
                }
                Console.WriteLine();
            }
    }`

``
Map anagrams -[rat,nab,tar,bat,tab,art,ban,bun] ->[rat->tar,art,art->rat,tar,bat->tab,tab->bat,nab->ban,ban->nab,bun->{}] 

Consecutive substring repeative - aabbbccccdd ->cccc
String compression -> aabcccaaa - a2b1c3a3
Toggle string - aBcDe -> AbCde
Rotate array - left,right,based on index
Second largest of array
abcde->12345
Consecutive substring non repeative ->abcbcaaa->abc
Common prefix ->fry,friend,frisk ->fr
Find duplicates -< abc,fdg,Abc:,mnb ->abc and Abc: are duplicates
cyclic linkedlist
reverse words in string 
Sort 0s and 1s ->01100100->00000111
LRU


