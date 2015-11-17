The Python programming for the Prisoners Dilemma- 





import random
person=random.randint(1, 2) 
tellingnumber=random.randint(1, 4) 
brother=1;sister=2;
tellingone=1;tellingtwo=2;tellingthree=3;tellingfour=4;
tellingphrase = 'hello';
whoquiet='nobody';
whospeaking='nobody';
nottalking='nah';

# the tattle(s) from the brother
if person == brother and tellingnumber == tellingone:
    tellingphrase='"Fine, My Brother From Another Mother, She is an Illegal Ailen"';

elif person == brother and tellingnumber == tellingtwo:
    tellingphrase='"Fine, She took the Icecream from that little midget!"';

elif person == brother and tellingnumber == tellingthree:
    tellingphrase='"She took that leaf from the park when she wasnt suppose to!"';

elif person == brother and tellingnumber == tellingfour:
    tellingphrase='"Yes she was texting on her phone in a school zone when the lights were flashing!"';

# the tattle(s) from the sister
if person == sister and tellingnumber == tellingone:
    tellingphrase='"Fine, My brother robbed the bank."';

elif person == sister and tellingnumber == tellingtwo:
    tellingphrase='"Fine, He stole the twenty from the money tree!"';

elif person == sister and tellingnumber == tellingthree:
    tellingphrase='"He got the chocolate icecream instead of the vanilla."';

elif person == sister and tellingnumber == tellingfour:
    tellingphrase='"Yes, he did vote for obama, but not for ONE term, but for BOTH terms!"';

# the excuse(s) from the brother
if person != brother and tellingnumber == tellingone:
    nottalking='"Ailens? They exisits? I thought obama was just making that up to get more money!"';

elif person != brother and tellingnumber == tellingtwo:
    nottalking='"Midgets, you just called them a midget! LOL!"';

elif person != brother and tellingnumber == tellingthree:
    nottalking='"Can you please spell the word leaf for me again?"';

elif person != brother and tellingnumber == tellingfour:
    nottalking='"A school zone?? They still have those?"';

# the excuse(s) from the sister
if person != sister and tellingnumber == tellingone:
    nottalking='"A bank, they still use those, dont they have like creit cards and samsung pay like now?"';

elif person != sister and tellingnumber == tellingtwo:
    nottalking='"Dont be ricisculous the money tree is only at grandma\'s house and she lives in Mexican land."';

elif person != sister and tellingnumber == tellingthree:
    nottalking='"Huh I can\'t decide what icream I like just like Hillary!"';

elif person != sister and tellingnumber == tellingfour:
    nottalking='"Like the Obamacare plan that won\'t work after their is a new President cause he wont be called Obama mabye Obama #2 but, Not Obama"';

# who speaking and who is not.
if person == brother: 
    whoquiet= 'sister';
    whospeaking='brother';
else:
    whoquiet='brother';
    whospeaking='sister';
    
#the results
print "The person who is speaking is: " + whospeaking
print "The person who is not talking is: " + whoquiet
print "The tattle from the " +whospeaking + " is: " +tellingphrase
print "The comment from the not talking " + whoquiet+ " is: " + nottalking
