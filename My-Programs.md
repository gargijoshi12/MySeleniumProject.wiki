Welcome to the MySeleniumProject wiki!
<b>Programs</b>: (See  Time complexity and include all positive ,negative and edge case inputs)

Anagram

Longest Palindrome  Lkusmadamhj

Group anagrams -[rat,nab,bat,tab,art,ban] ->[rat,art,bat,tab,nab,ban] 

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


Api :
All reponse code
Header - how do you set rule only xml/json body is being passed - look for accept and content-type
Schema level validation
Code snippet for GET/POST/PUT
Diff b/w PUT and post,patch
Pojo classes
How to validate response having array of json objects
Authentications - Basic,OAuth
How to pass the Oauth token to all other methods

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

Microsevices :
D/f monolythic vs microsevices
Contract testing
mock data - tools

Java:
Fastest collection to search element
Fastest collection to insert/delete
Static
Constructor chaining
Copy constructor
Even after having garbage collector any instance of getting memory full ? - yes lot of static variable/singleton class used
Abstraction vs Encapsulation
OOPs in you framework
Design Pattern user
POM vs Page Factory
maven modules
Singleton pattern- Private Constructor
SOLID princilples
Array vs Arraylist
why string immutable
DB connection code
Excel read,write code
Java 8 features


TestNG:
Data Provider
Priority
Invocation count
Include,exclude
TestNG xmls
parallel execution


Testing:
Estimation tool/techniques
Test Data techniques
Priority,seveirity
Apple.com -Landing page test cases - What are the requirements you will get
Browser testing (200 browser ceriticate in 1 days)
Prodution issue RCA
You are lead you hae 2 UI Tester,2 API tester ,2 funtioncal - release planning - all testing
Testing techniques - Equivalence partition ,Boundary value analysis
Release process,resouce planning -resouce allocation



Jenkins
CRON job
Pipeline vs job
Groovy script
how do you link code with jenkins ->Jenkins file
Bitbucket updated code to trigger job on CI - Poll SCM

Maven
maven modules - to handle web mobile api
auto update
maven lifecycle


DB Query:
Join,groupby aggregation,orderby
sql queery 3rd max salary


GIT:
Git rebase vs merge
Git fetch
Git cherrypick
Git tags
Git commit vs push
Git actions


Misc
Accessbility Testing
Performance testing
KPI Metrices



STAR Questions
https://www.youtube.com/watch?v=v8M7bebCa_8


