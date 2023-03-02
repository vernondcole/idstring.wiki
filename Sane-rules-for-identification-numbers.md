### Warning: Embedded information adds size without adding utility.

Ever wonder why the Vehicle Identification Number on your car is seventeen digits long?  Does General Motors actually expect to manufacture one car for every water molecule in the Pacific Ocean? No.  Only the last seven digits actually identify your car.  The other ten carry other information: like what continent your car was manufactured upon, and in what country, and in which factory of which manufacturer ... none of which you care about.  You already know who the manufacturer was because it is printed in plain text on your registration.  Digit 10 tells what model year your car is, provided you have a chart to look on, and after you check digit 7 to see which of two charts to use.  Or, you can look on your registration.  

Actually, there is some useful information buried in there.  Somewhere in digits 4 to 8 (it varies, depending on the manufacturer) there will be the "engine code" which will help your mechanic to buy the correct parts.

Digit 9 is also useful.  It is the check digit, and the value of it is determined by a mathematical formula which allows the D.M.V. to determine whether you copied the other sixteen digits correctly when you went to register your new car.  [see researchmaniacs.com](http://researchmaniacs.com/VIN/VIN-Decoder.html)

But, when I call the International Harvester dealer to order parts, what do you suppose the man asks for?  The first question he asks is "what are the last seven digits of your VIN?"  Why seven?  Because the guys who designed the parts inventory system knew that was all they needed.  He punches in those seven digits, and his computer can identify every part on the chassis, and all of the other extra information which was so cunningly encoded in the other ten digits -- and displays them in a reader-friendly format. They were completely unnecessary for the data processing system.  The other data belongs in nice, readable, searchable columns in your database -- not crunched into what ought to be a simple identification number.

### People are dynamic, numbers are static.

Even more dangerous than embedding meaning into serial numbers for objects, is attempting to do that with humans.  Roles in an organization change rapidly (in terms of data storage) and should never be considered in assigning ID numbers. People change their names when they change marital status or religion or gender or whim.  In order for data storage to be consistent, a human must be assigned a private, unalterable code id.  All other information concerning that person may change, including name, date of birth (it may have been incorrect), and national social registration number.

### Computers are better at counting than humans are.

Can computers make mistakes?  Sure they can.  Power spikes and cosmic rays happen. There will be occurrences where a computer attempts to add two plus two, and gets five as the answer.  How frequently can this be expected to happen?  The usual error rate (and these things are studied) is once in several trillion operations.  Don't hold your breath and count on your fingers trying to see one.

How about people: do we make mistakes?  Let me mention the time when I was at the 7-11 convenience store, and had to write out a check for eleven dollars and seven cents.  On the first try, I got the name of the store right, but wrote the check for seven dollars and eleven cents.  Second try, I got the amount right, but wrote the name of the store as 11-7.  The third try I actually got it right -- by writing very slowly and carefully.  Digit transpositions are the most common data entry error.

Is your check register correct every month?  Really??

Let the computer generate your numeric series.

### But, Identification numbers which are issued by separate agencies may be structured.

To be fair, I must admit that I oversimplified my argument about only needing seven digits for a VIN.  That is true only if you already know the identity of the manufacturer.  In the example I gave, the parts department already knew who manufactured their vehicles -- they did.  Otherwise we would have had to use some method to identify the manufacturer, such as the first two digits of the VIN.  Ford and G.M. are both allowed to issue their seven-digit serial number freely, and they might very likely issue identical values. The serial number region, alone, is not unique. 

So it is with most identification numbers. A central authority issues blocks of numbers to subordinates, who can then issue any number in their assigned block without fear of duplication, or cross checking with others.

For an idstring, the subordinate entity is defined by the "host" parameter. The "host" string will be embedded into the resulting idstring.
There is a restriction that "host" strings must always be the same length. The central authority must be aware of that fact.

### UUIDs are great -- if you are a computer.

One special case of generated identification numbers is the UUID or GUID.  The two are different, but almost identical. "Universally unique identifier"s and "Globally unique identifier"s are both 128 bit binary numbers usually displayed as 32 hexadecimal digits in pattern with four dashes. They are generated by computers and are designed to be nearly always unique.  The odds of two different computers producing the same UUID are astronomical. They make a nearly perfect identification number to use in a distributed database -- as long as no human has to read or write them.  [Wikipedia "GUID"](http://en.wikipedia.org/wiki/GUID)  

### Larger alphabets make shorter id numbers. (But don't confuse O with 0)

If I restrict my id numbers to Arabic digits, I can identify 100 things (ten times ten) with a two digit number: 00 through 99.  If I expand my alphabet to hexadecimal digits, I can identify 254 (sixteen times sixteen) things: 00 through FF.  If I use the A to Z alphabet, AA to ZZ can identify 676 things (26 times 26). 

If I were to add the Chinese characters, I could identify thousands of things, but only Chinese readers could tell them apart, so (outside of China) that would be a bad design. Similarly, by using both upper and lower case alphabetic and Arabic numerals, I would have (26 plus 26 plus 10 = 62.  62 times 62) 3844 combinations between 00 and zz.  But again, we have problems with reading, especially reading the numbers aloud.  Most people pronounce the Arabic digit "0" as "oh" rather than "zero".  But "oh" is actually a letter -- one that looks a great deal like zero.  It is easy to confuse lower-case "L" and upper case "I" with Arabic one. "Z" looks like "2" and "Q" like "oh" and "zero".  

A reasonable compromise is:  The Arabic digits "0" to "9", and the upper-case alphabet "A" to "Y" but leaving out "I", "O", and "Q". The resulting 32 character alphabet gives (32 times 32) 1024 combinations for a two-digit number "00" to "YY". Seven digits can give 34,359,738,368 combinations: four times world population. Idstring uses that alphabet by default, and also converts lower-case letters to upper-case.

When initializing an idstring, a user-chosen alphabet can be substituted using the "alphabet" parameter. If the chosen alphabet contains lower-case letters, the "case_shift" parameter must also be specified, since, for historical reasons, a forced upper-case shift is default.

### Check digits are your friend

Even identification numbers which (usually) never leave the computer, such as the UPC numbers on retail goods and the "routing codes" for bank accounts can become garbled. For that reason, those numbers are given a "check digit" as a quick check that they were transmitted correctly. The chance of confusion grows rapidly if a human becomes part of the transmission link -- such as writing or typing a number.  The existence of a check digit helps ensure against common errors, since it can be verified immediately at data entry time.  If the check digit does not match, re-enter the data.

By altering the formula which generates the check digit, it is also possible to determine that your input is not only correct, but of an appropriate family.  Different "families" would produce a different check digit for the same base string. So, for example, a six digit patient number would never match with a six digit supply code. This is most easily accomplished by prepending a known string (hash code) to the calculation of the check digit.

A wiki table for registration of IdString hash codes will be found adjacent to this wiki page.

Passing "hash=None" will disable generation and testing of check digits.

