### Embedded information adds size without utility.

Ever wonder why the Vehicle Identification Number on your car is seventeen digits long?  Does General Motors actually expect to manufacture one car for every water molecule in the Pacific Ocean? No.  Only the last seven digits actually identify your car.  The other ten carry other information: like what continent your car was manufactured upon, and in what country, and in which factory of which manufacturer ... none of which you care about.  You already know who the manufacturer was because it is printed in plain text on your registration.  Digit 10 tells what model year your car is, provided you have a chart to look on, and after you check digit 7 to see which of two charts to use.  Or, you can look on your registration.  

Actually, there is some useful information buried in there.  Somewhere in digits 4 to 8 (it varies, depending on the manufacturer) there will be the "engine code" which will help your mechanic to buy the correct parts.

Digit 9 is also useful.  It is the check digit, and the value of it is determined my a mathematical formula. That allows the D.M.V. to determine whether you copied the other sixteen digits correctly when you went to register your new car.  [see researchmaniacs.com](http://researchmaniacs.com/VIN/VIN-Decoder.html)

But, when I call the International Harvester dealer to order parts, what do you suppose the man asks for?  The first question he asks is "what are the last seven digits of your VIN?"  Why seven?  Because the guys who designed the parts inventory system knew that was all they needed.  He punches in those seven digits, and his computer can identify every part on the chassis, and all of the other extra information which was so cunningly encoded in the other ten digits -- and displays them in a reader-friendly format. They were completely unnecessary for the data processing system.  The other data belongs in nice, readable, searchable columns in your database -- not crunched into what ought to be a simple identification number.

### Computers are better at counting than humans are.

Can computers make mistakes?  Sure they can.  Power spikes and cosmic rays happen. There will be occurrences where a computer attempts to add two plus two, and gets five as the answer.  How frequently can this be expected to happen?  The usual error rate (and these things are studied) is once in several trillion operations.  Don't hold your breath and count on your fingers trying to see one.

How about people: do we make mistakes?  Let me mention the time when I was at the 7-11 convenience store, and had to write out a check for eleven dollars and seven cents.  On the first try, I got the name of the store right, but wrote the check for seven dollars and eleven cents.  Second try, I got the amount right, but wrote the name of the store as 11-7.  The third try I actually got it right -- by writing very slowly and carefully.  Digit transpositions are the most common data entry error.

Then there was the time I introduced my daughter, Rebekah, to a new group of people.  She said: "Dad, my name is Deborah.  Rebekah is my sister."  I am not absent minded.  Its just that sometimes my mind is present elsewhere.  

Is your check register correct every month?  Really??

Let the computer generate your numeric series.

### Identification numbers which are issued by separate agencies are structured.

To be fair, I must admit that I oversimplified my argument about only needing seven digit for a VIN.  That is true only if you already know the identity of the manufacturer.  In the example I gave, the parts department already knew who manufactured their vehicles -- they did.  Otherwise we would have had to use some method to identify the manufacturer, such as the first two digits of the VIN.  Ford and G.M. are both allowed to issue their seven-digit serial number freely, and they might very likely issue identical values. The serial number region, alone, is not unique. 

So it is with most identification numbers. A central authority issues blocks of numbers to subordinates, who can then issue any number in their assigned block without fear of duplication, or cross checking with others.  
