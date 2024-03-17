Welcome to the MySeleniumProject wiki!
### <b>Programs</b>: (See  Time complexity and include all positive ,negative and edge case inputs)

*  Anagram

* Longest Palindrome  Lkusmadamhj

* Group anagrams -[rat,nab,bat,tab,art,ban] ->[rat,art,bat,tab,nab,ban] 

`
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

* Consecutive substring repeative - aabbbccccdd ->cccc
` `
* String compression -> aabcccaaa - a2b1c3a3
` public static void StringCompress(string sampleString)
        {
            char[] charArray = sampleString.ToCharArray();
            int i = 0;
            while ( i < charArray.Length-1)
            {
                int j = i + 1;
                int count = 1;
                while (charArray[i] == charArray[j] )
                {
                    count = count + 1;
                    if (j < charArray.Length-1)
                    {
                        j++;
                    }
                    else { break; }
                }
                Console.WriteLine(charArray[i].ToString());
                Console.WriteLine(count);
                i = j;

            }
        }`
* Toggle string - aBcDe -> AbCde
`public static void ToggleCase(string sampleString)
        {
            char[] str = sampleString.ToCharArray();
            for (int i = 0; i < str.Length; i++)
            {
                if (str[i] >= 'A' && str[i] <= 'Z')
                    str[i] = (char)(str[i] + 'a' - 'A');
                else if (str[i] >= 'a' && str[i] <= 'z')
                    str[i] = (char)(str[i] + 'A' - 'a');
            }
        }`
* Rotate array - left,right,based on index

* Second largest of array

* abcde->12345
* Consecutive substring non repeative ->abcbcaaa->abc
* Common prefix ->fry,friend,frisk ->fr
* Find duplicates -< abc,fdg,Abc:,mnb ->abc and Abc: are duplicates
* cyclic linkedlist
* reverse words in string 
`static void Main(string[] args)
    {
  string str = "apple coconut";
 var strArr =  str.Split(' ');

 for(int i=0; i<strArr.Length; i++)
 {
    strArr[i] = ReverseString(strArr[i]);
 }
 string finalString = String.Join(' ',strArr);
Console.WriteLine(  finalString);
   

    }
    public static string ReverseString(string sampleString)
    {
        char[] strArr = sampleString.ToCharArray();
         char temp;
        for(int i=0,j=strArr.Length-1 ;i<strArr.Length/2;i++,j--)
        {
           temp=  strArr[i];
          strArr[i]=strArr[j];
          strArr[j]=temp;
        }
return new string(strArr);
    }`
* Sort 0s and 1s ->01100100->00000111
`static void segregate0and1(int []arr, int n) 
    {    
        // counts the no of zeros in arr 
        int count = 0;  
      
        for (int i = 0; i < n; i++) { 
            if (arr[i] == 0) 
                count++; 
        } 
  
        // loop fills the arr with 0 until count 
        for (int i = 0; i < count; i++) 
            arr[i] = 0; 
  
        // loop fills remaining arr space with 1 
        for (int i = count; i < n; i++) 
            arr[i] = 1; 
    } `
* LRU


