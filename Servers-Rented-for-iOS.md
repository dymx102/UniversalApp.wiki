------------------------------------------------------------------------------------------
Servers Rented for iOS
------------------------------------------------------------------------------------------
Apple Account:
dionysoo@gmail.com   2016/1/15 
tianyiworks@gmail.com   2015/5/1

Domain:
MuuMuuDomain (ID: dionysoo)
www.iyworks.com		2016/01/07
www.mumubook.net	2016/02/24
Xserver (ID: pha77560)
www.iiread.net		(same as the server contract below)

Server:
A. www.iyworks.com (in use, homepage CN)
lolipop: http://www.iyworks.com LAA0167577 2016/01/29
DB: LAA0375921 YLxxxxxTT2008

B. www.mumubook.net (in use, homepage JP & android legacy)
lolipop: http://mumubook.net/ LAA0375921 2016/07/14
DB: LAA0375921 YLxxxxxTT2008

C. puffworks (in use, DB search function both JP and CN)
lolipop: http://puffworks.lolipop.jp LAA0444894 2016/01/30

D. www.iiread.net (in use, getTOC & addnovel)
xserver: http://www.iiread.net starworks 2016/02/29

E. mumuworks (in use, getpage & legacy request)
lolipop: http://mumuworks.lolipop.jp LAA0324783 2016/03/12

F. iosworks (in use, getpage)
lolipop: http://iosworks.lolipop.jp LAA0328051 2016/03/19

XXXXXXX
To be discontinued (from Dec 11 2014)
4. macworks
lolipop: http://macworks.lolipop.jp LAA0341240 2015/04/20
5. ipadworks
lolipop: http://ipadworks.lolipop.jp LAA0352149 2015/05/18
9. goatworks
lolipop: http://goatworks.lolipop.jp LAA0465042 2015/03/20
10.beeworks
lolipop: http://beeworks.lolipop.jp LAA0478356 2015/04/20
XXXXXX

-------

SSH to Lolipop server:
ssh lolipop.jp-3624f1930bc85fbe@ssh025.lolipop.jp -p 2222
pw: OIlH3dhHVTSbPiE4zjYcgqQWl9yj2OYn

-------

Andriod Eclipse KeyStore
mumubook02.keystore
PW:ExxxXxxxMMM

-------

[[iOS iTune Test accounts:]]
dionysoojp@gmail.com
Gmail:wywywy1980
iTune: Ab123456

dionysooen@gmail.com
Gmail:wywywy1980
iTune: Ab123456

-------

Novel List:
iOS:
0. Apr 2014: unified to one 
	CN:
	http://www.iyworks.com/iyolbook_cn_prod/ OK  (NOT USED Feb 2015)
	
	http://www.iyworks.com/iyolbook_cn_review/
	
	http://www.iyworks.com/iyolbook_cn_test/
	
	JP: 
	http://www.iyworks.com/iyolbook_jp_prod/  OK  (NOT USED Feb 2015)
	
	http://www.iyworks.com/iyolbook_jp_prod_8/  OK  (NOT USED Feb 2015)
	
	http://www.iyworks.com/iyolbook_jp_review/  
	
	http://www.iyworks.com/iyolbook_jp_test/
	

1. 	书虫 iycnnovelreader
	http://www.iyworks.com/cnnovelsrclist01/  (~20131206) OK  (NOT USED Feb 2015)
		
2. http://www.iyworks.com/bookcollection02/ (iybookbaiduranking) OK  (NOT USED Feb 2015)

3. http://www.iyworks.com/fanrennsrclist01/ OK  (NOT USED Feb 2015)
4. http://www.iyworks.com/iybookchinamingjianread/ OK  (NOT USED Feb 2015)
5. http://www.iyworks.com/iybook60mustread0/ OK  (NOT USED Feb 2015)
6. http://www.iyworks.com/iyrdjp/addnovel01_iOS.html (iybookbaidurankingjp iOS Japanese)

Android:
1. http://www.mumubook.net/iyrd/addnovel01.html	(mncreader CN Android)
2. http://www.mumubook.net/iyrdjp/addnovel01.html (mncreader JP Android)

IyFeedback:
1. http://www.iyworks.com/iyfeedbackcn/  (IOS_CN)
2. http://www.iyworks.com/iyfeedbackcn_android/ (ANDROID_CN)
3. http://www.iyworks.com/iyfeedbackjp/ (IOS_JP incl. ANDROID_JP)

------------------------------------------------------------------------------------------
Android AdMob Settings
------------------------------------------------------------------------------------------
Android01: a151d19df88386a (for andriod app)
Android01: a152120809d5343 (for iOS app: iybookbaidurankingjp as it is used the latest Admob SDK 6.5)

-------

SQL:

Dec 08 2014 - server reordering
UPDATE iy_admob SET  
`GETTOC` = 'http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php', 
`GETCACHEDTOC` = 'http://www.iiread.net/iybk/iyGetCachedToc.php||http://www.iiread.net/iybk/iyGetCachedToc.php',
`GETPAGE` = 'http://mumuworks.lolipop.jp/iybk/iyGetPage.php||http://iosworks.lolipop.jp/iybk/iyGetPage.php' 
WHERE `GETPAGE` = 'http://www.iyworks.com/iybk/iyGetPage.php||http://mumuworks.lolipop.jp/iybk/iyGetPage.php||http://iosworks.lolipop.jp/iybk/iyGetPage.php||http://macworks.lolipop.jp/iybk/iyGetPage.php||http://ipadworks.lolipop.jp/iybk/iyGetPage.php||http://puffworks.lolipop.jp/iybk/iyGetPage.php||http://goatworks.lolipop.jp/iybk/iyGetPage.php||http://www.mumubook.net/iybk/iyGetPage.php||http://beeworks.lolipop.jp/iybk/iyGetPage.php'

UPDATE iy_admob SET  
`GETTOC` = 'http://www.iiread.net/iybkjp/iyGetToc.php||http://www.iiread.net/iybkjp/iyGetToc.php', 
`GETCACHEDTOC` = 'http://www.iiread.net/iybkjp/iyGetCachedToc.php||http://www.iiread.net/iybkjp/iyGetCachedToc.php',
`GETPAGE` = 'http://mumuworks.lolipop.jp/iybkjp/iyGetPage.php||http://iosworks.lolipop.jp/iybkjp/iyGetPage.php' 
WHERE `GETPAGE` = 'http://mumuworks.lolipop.jp/iybkjp/iyGetPage.php||http://iosworks.lolipop.jp/iybkjp/iyGetPage.php||http://macworks.lolipop.jp/iybkjp/iyGetPage.php||http://ipadworks.lolipop.jp/iybkjp/iyGetPage.php||http://puffworks.lolipop.jp/iybkjp/iyGetPage.php||http://goatworks.lolipop.jp/iybkjp/iyGetPage.php||http://www.mumubook.net/iybkjp/iyGetPage.php||http://beeworks.lolipop.jp/iybkjp/iyGetPage.php'

old: "http://mumuworks.lolipop.jp/iybkjp/iyGetPage.php||http://iosworks.lolipop.jp/iybkjp/iyGetPage.php||http://macworks.lolipop.jp/iybkjp/iyGetPage.php||http://ipadworks.lolipop.jp/iybkjp/iyGetPage.php||http://puffworks.lolipop.jp/iybkjp/iyGetPage.php||http://goatworks.lolipop.jp/iybkjp/iyGetPage.php||http://www.mumubook.net/iybkjp/iyGetPage.php||http://beeworks.lolipop.jp/iybkjp/iyGetPage.php"
--
Jul 6 2013
UPDATE iy_android SET  
`GETTOC` = 'http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php', 
`GETCACHEDTOC` = 'http://www.iiread.net/iybk/iyGetCachedToc.php||http://www.iiread.net/iybk/iyGetCachedToc.php||http://www.iiread.net/iybk/iyGetCachedToc.php||http://www.iiread.net/iybk/iyGetCachedToc.php||http://www.iiread.net/iybk/iyGetCachedToc.php',
`GETPAGE` = 'http://www.iyworks.com/iybk/iyGetPage.php||http://mumuworks.lolipop.jp/iybk/iyGetPage.php||http://iosworks.lolipop.jp/iybk/iyGetPage.php||http://macworks.lolipop.jp/iybk/iyGetPage.php||http://ipadworks.lolipop.jp/iybk/iyGetPage.php' 
WHERE `CACHELIMIT` = '20-23'


------------------------------------------------------------------------------------------
StartApp Settings
------------------------------------------------------------------------------------------
dionysoo@gmail.com
wyxxxXXXX
http://developers.startapp.com/Dashboard/ApplicationWizard/ApplicationWizardFinish2.aspx?ApplicationID=277124
Dev ID: 108050430
App ID: 208170886 
------------------------------------------------------------------------------------------
AdMob Settings
------------------------------------------------------------------------------------------
https://www.admob.com/login/
OLD ADMOB Account:
[01] iyworks2011@gmail.com (1st Account, not used since Nov 11 2012)
PW - ExxxxXxxxx
[02] dionysoo@gmail.com (2nd Account, start use from Nov 11 2012)
Gmail's PW - HARD1+2T
[03] iymenu2011@gmail.com (3rd Account, start use from Nov 11 2012)
PW - ExxxxXxxxx
[04] plutoworks@gmail.com (4th Account, start use from Nov 22 2012)
PW - ExxxxXxxxx
[05] seiyuworks@gmail.com (Nov 24 2012)
PW - ExxxxXxxxx
[06] puffworks@gmail.com (Nov 24 2012)
PW - ExxxxxXxxxx
[07] bigantworks@gmail.com (Dec 14 2012)
PW - ExxxxxXxxxx
[08] pigheadworks@gmail.com (Dec 14 2012)
PW - ExxxxxXxxxx
[09] goatyangworks@gmail.com (Dec 25 2012)
PW - ExxxxxXxxxx
[10] littleantworks@gmail.com (Feb 22 2013)
PW - ExxxxxXxxxx
[11] mousieworks@gmail.com (Feb 22 2013)
PW - ExxxxxXxxxx
[12] tianyiworks@gmail.com (Feb 22 2013)
PW - ExxxxxXxxxx

NEW ADMOB ACCOUNT:
workspuff@gmail.com : CNAPP, in JPY (July 22 2014)
seiyuworks@gmail.com: JPAPP, in CNY (July 22 2014)

Andriod:
[01] workspuff@gmail.com (Jul 1 2013)
PW - XxxxxExxxx

Admob01: a14fcc6696514ba (NOT USED AS IT IS LEGACY iyworks2011@gmail.com) 
	  	 a1531dde32d2e17  removed Jul 2014
Admob02: a14f1ac6c08060b (NOT USED AS IT IS LEGACY dionysoo@gmail.com)
Admob03: a1509ce4d8ae359
Admob04: a150ae36fc2978d
Admob05: a150b02d79e26b3
Admob06: a150b0343872866
Admob07: a150cb3015a4248
Admob08: a150cb32d9d655f
Admob09: a150d9b604b0136
Admob10-a: a151261dd35b5b6
Admob11: a1512617ce2adff
Admob12: a151261f96605b3




SQL:
Feb 13 2013
UPDATE iy_admob SET `ADID` = 'a150cb32d9d655f', `GROUP` = '08' WHERE `GROUP` = '06'
UPDATE iy_admob SET `ADID` = 'a150d9b604b0136', `GROUP` = '09' WHERE `GROUP` = '07'

Feb 22 2013
UPDATE iy_admob SET `ADID` = 'a151261dd35b5b6', `GROUP` = '10' WHERE `GROUP` = '08'
UPDATE iy_admob SET `ADID` = 'a1512617ce2adff', `GROUP` = '11' WHERE `GROUP` = '09'

Mar 2 2013
UPDATE iy_admob SET `ADID` = 'a151261f96605b3', `GROUP` = '12' WHERE `GROUP` = '10'

Mar 16 2013
UPDATE iy_admob SET `ADID` = 'a14fcc6696514ba', `GROUP` = '1' WHERE `GROUP` = '11'
UPDATE iy_admob SET `ADID` = 'a14f1ac6c08060b', `GROUP` = '2' WHERE `GROUP` = '12'

Mar 25 2013
UPDATE iy_admob SET `ADID` = 'a1509ce4d8ae359', `GROUP` = '3' WHERE `GROUP` = '2'

Apr 01 2013
UPDATE iy_admob SET `ADID` = 'a150ae36fc2978d', `GROUP` = '4' WHERE `GROUP` = '1'
UPDATE iy_admob SET `ADID` = 'a150b02d79e26b3', `GROUP` = '5' WHERE `GROUP` = '3'

Apr 12 2013
UPDATE iy_admob SET `ADID` = 'a150b0343872866', `GROUP` = '6' WHERE `GROUP` = '5'

Apr 23 2013
UPDATE iy_admob SET `ADID` = 'a150cb3015a4248', `GROUP` = '7' WHERE `GROUP` = '4'
UPDATE iy_admob SET `ADID` = 'a150cb32d9d655f', `GROUP` = '8' WHERE `GROUP` = '6'

Mar 8 2013
UPDATE iy_admob SET `ADID` = 'a150d9b604b0136', `GROUP` = '9' WHERE `GROUP` = '7'
UPDATE iy_admob SET `ADID` = 'a151261dd35b5b6', `GROUP` = '10' WHERE `GROUP` = '8'

May 15 2013
UPDATE iy_admob SET `ADID` = 'a1512617ce2adff', `GROUP` = '11' WHERE `GROUP` = '10'

May 25 2013
UPDATE iy_admob SET `ADID` = 'a151261f96605b3', `GROUP` = '12' WHERE `GROUP` = '11'

Jun 1 2013
UPDATE iy_admob SET `ADID` = 'a151261f96605b3', `GROUP` = '12' WHERE `GROUP` = '9' 
UPDATE iy_admob SET `ADID` = 'a14fcc6696514ba', `GROUP` = '1' WHERE `GROUP` = '12'

Jun 6 2013
UPDATE iy_admob SET `ADID` = 'a1509ce4d8ae359', `GROUP` = '3' WHERE `GROUP` = '1' 

Jun 7 2013
UPDATE iy_admob SET `ADID` = 'a150ae36fc2978d', `GROUP` = '4' WHERE `GROUP` = '4'

Jun 7 2013
UPDATE iy_admob SET `ADID` = 'a150ae36fc2978d', `GROUP` = '4' WHERE `GROUP` = '4'

Jun 30 2013
UPDATE iy_admob SET `ADID` = 'a150b02d79e26b3', `GROUP` = '5' WHERE `GROUP` = '3'
UPDATE iy_admob SET `ADID` = 'a150b0343872866', `GROUP` = '6' WHERE `GROUP` = '4'

Jul 20 2013
UPDATE iy_admob SET `ADID` = 'a150cb3015a4248', `GROUP` = '7' WHERE `GROUP` = '5'
UPDATE iy_admob SET `ADID` = 'a150cb32d9d655f', `GROUP` = '8' WHERE `GROUP` = '6'

Aug 07 2013
UPDATE iy_admob SET `ADID` = 'a150d9b604b0136', `GROUP` = '9' WHERE `GROUP` = '7'
UPDATE iy_admob SET `ADID` = 'a151261dd35b5b6', `GROUP` = '10' WHERE `GROUP` = '8'

Aug 07 2013
UPDATE iy_admob SET `ADID` = 'a150d9b604b0136', `GROUP` = '9' WHERE `GROUP` = '7'
UPDATE iy_admob SET `ADID` = 'a151261dd35b5b6', `GROUP` = '10' WHERE `GROUP` = '8'

Aug 27 2013
UPDATE iy_admob SET `ADID` = 'a1512617ce2adff', `GROUP` = '11' WHERE `GROUP` = '9'
UPDATE iy_admob SET `ADID` = 'a151261f96605b3', `GROUP` = '12' WHERE `GROUP` = '10'

Sep 19 2013
UPDATE iy_admob SET `ADID` = 'a1509ce4d8ae359', `GROUP` = '3' WHERE `GROUP` = '11'
UPDATE iy_admob SET `ADID` = 'a150ae36fc2978d', `GROUP` = '4' WHERE `GROUP` = '12'

Oct 06 2013
UPDATE iy_admob SET `ADID` = 'a150b02d79e26b3', `GROUP` = '5' WHERE `GROUP` = '3'

Oct 19 2013
UPDATE iy_admob SET `ADID` = 'a150b0343872866', `GROUP` = '6' WHERE `GROUP` = '4'

Oct 28 2013
UPDATE iy_admob SET `ADID` = 'a150cb3015a4248', `GROUP` = '7' WHERE `GROUP` = '5'

Nov 13 2013
UPDATE iy_admob SET `ADID` = 'a150cb32d9d655f', `GROUP` = '8' WHERE `GROUP` = '6'

Nov 16 2013
UPDATE iy_admob SET `ADID` = 'a150d9b604b0136', `GROUP` = '9' WHERE `GROUP` = '7'

Dec 08 2013
UPDATE iy_admob SET `ADID` = 'a151261dd35b5b6', `GROUP` = '10' WHERE `GROUP` = '8'
UPDATE iy_admob SET `ADID` = 'a1512617ce2adff', `GROUP` = '11' WHERE `GROUP` = '9'

Jan 02 2014
UPDATE iy_admob SET `ADID` = 'a151261f96605b3', `GROUP` = '12' WHERE `GROUP` = '10'
UPDATE iy_admob SET `ADID` = 'a1509ce4d8ae359', `GROUP` = '03' WHERE `GROUP` = '11'

Jan 24 2014
UPDATE iy_admob SET `ADID` = 'a150ae36fc2978d', `GROUP` = '04' WHERE `GROUP` = '03'

Feb 02 2014
UPDATE iy_admob SET `ADID` = 'a150b02d79e26b3', `GROUP` = '05' WHERE `GROUP` = '12'

Feb 21 2014
UPDATE iy_admob SET `ADID` = 'a150b0343872866', `GROUP` = '06' WHERE `GROUP` = '04'

Mar 16 2014
UPDATE iy_admob SET `ADID` = 'a150cb3015a4248', `GROUP` = '07' WHERE `GROUP` = '05'
UPDATE iy_admob SET `ADID` = 'a150cb32d9d655f', `GROUP` = '08' WHERE `GROUP` = '06'


Update iybk php reference:
http://www.iyworks.com/iybk/        //get admob setting, legacy, etc
http://mumuworks.lolipop.jp/iybk/   //get toc all
http://iosworks.lolipop.jp/iybk/    //get page
http://www.iiread.net/iybk/         //get JP novel page, get page

Mar 16 2013
UPDATE iy_admob SET `GETPAGE` = 'http://iosworks.lolipop.jp/iybk/iyGetPage.php' WHERE `GETPAGE` = 'http://mumuworks.lolipop.jp/iybk/iyGetPage.php'
UPDATE iy_admob SET `CACHELIMIT` = '20-23' WHERE `CACHELIMIT` = '19-23'

Mar 23 2013 - iosworks slow response
UPDATE iy_admob SET `GETPAGE` = 'http://www.iyworks.com/iybk/iyGetPage.php' WHERE `GETPAGE` = 'http://iosworks.lolipop.jp/iybk/iyGetPage.php'

Mar 23 2013 - iyGetPage load balance switch on
UPDATE iy_admob SET 
`GETPAGE` = 'http://www.iiread.net/iybk/iyGetPage.php||http://www.iyworks.com/iybk/iyGetPage.php||http://iosworks.lolipop.jp/iybk/iyGetPage.php',  
`GETTOC` = 'http://mumuworks.lolipop.jp/iybk/iyGetToc.php||http://mumuworks.lolipop.jp/iybk/iyGetToc.php||http://mumuworks.lolipop.jp/iybk/iyGetToc.php', 
`GETCACHEDTOC` = 'http://mumuworks.lolipop.jp/iybk/iyGetCachedToc.php||http://mumuworks.lolipop.jp/iybk/iyGetCachedToc.php||http://mumuworks.lolipop.jp/iybk/iyGetCachedToc.php' 
WHERE `GETPAGE` = 'http://www.iyworks.com/iybk/iyGetPage.php'

Mar 25 2013 - iyGetPage load balance, remove iyworks, add mumuworks as iyworks is kept for legacy access
UPDATE iy_admob SET 
`GETPAGE` = 'http://www.iiread.net/iybk/iyGetPage.php||http://mumuworks.lolipop.jp/iybk/iyGetPage.php||http://iosworks.lolipop.jp/iybk/iyGetPage.php',  
`GETTOC` = 'http://mumuworks.lolipop.jp/iybk/iyGetToc.php||http://mumuworks.lolipop.jp/iybk/iyGetToc.php||http://mumuworks.lolipop.jp/iybk/iyGetToc.php', 
`GETCACHEDTOC` = 'http://mumuworks.lolipop.jp/iybk/iyGetCachedToc.php||http://mumuworks.lolipop.jp/iybk/iyGetCachedToc.php||http://mumuworks.lolipop.jp/iybk/iyGetCachedToc.php' 
WHERE `GETPAGE` = 'http://www.iiread.net/iybk/iyGetPage.php||http://www.iyworks.com/iybk/iyGetPage.php||http://iosworks.lolipop.jp/iybk/iyGetPage.php'

Apr 7 2013 - Mumuworks 503 Too many access error
UPDATE iy_admob SET  
`GETTOC` = 'http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php', 
`GETCACHEDTOC` = 'http://www.iiread.net/iybk/iyGetCachedToc.php||http://www.iiread.net/iybk/iyGetCachedToc.php||http://www.iiread.net/iybk/iyGetCachedToc.php',
`GETPAGE` = 'http://www.iiread.net/iybk/iyGetPage.php||http://www.iiread.net/iybk/iyGetPage.php||http://iosworks.lolipop.jp/iybk/iyGetPage.php' 
WHERE `GETTOC` = 'http://mumuworks.lolipop.jp/iybk/iyGetToc.php||http://mumuworks.lolipop.jp/iybk/iyGetToc.php||http://mumuworks.lolipop.jp/iybk/iyGetToc.php'


Apr 10 2013 - www.iiread.net does not response in night peak time, not sure why, switch to lolipop!!!
UPDATE iy_admob SET  
`GETTOC` = 'http://mumuworks.lolipop.jp/iybk/iyGetToc.php||http://mumuworks.lolipop.jp/iybk/iyGetToc.php||http://mumuworks.lolipop.jp/iybk/iyGetToc.php', 
`GETCACHEDTOC` = 'http://mumuworks.lolipop.jp/iybk/iyGetCachedToc.php||http://mumuworks.lolipop.jp/iybk/iyGetCachedToc.php||http://mumuworks.lolipop.jp/iybk/iyGetCachedToc.php',
`GETPAGE` = 'http://mumuworks.lolipop.jp/iybk/iyGetPage.php||http://macworks.lolipop.jp/iybk/iyGetPage.php||http://www.iyworks.com/iybk/iyGetPage.php' 
WHERE `GETTOC` = 'http://mumuworks.lolipop.jp/iybk/iyGetToc.php||http://mumuworks.lolipop.jp/iybk/iyGetToc.php||http://mumuworks.lolipop.jp/iybk/iyGetToc.php'


Apr 11 2013 - mumuworks does not work again
UPDATE iy_admob SET  
`GETTOC` = 'http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php', 
`GETCACHEDTOC` = 'http://www.iiread.net/iybk/iyGetCachedToc.php||http://www.iiread.net/iybk/iyGetCachedToc.php||http://www.iiread.net/iybk/iyGetCachedToc.php',
`GETPAGE` = 'http://macworks.lolipop.jp/iybk/iyGetPage.php||http://macworks.lolipop.jp/iybk/iyGetPage.php||http://www.iyworks.com/iybk/iyGetPage.php' 
WHERE `GETTOC` = 'http://mumuworks.lolipop.jp/iybk/iyGetToc.php||http://mumuworks.lolipop.jp/iybk/iyGetToc.php||http://mumuworks.lolipop.jp/iybk/iyGetToc.php'


May 09 2013 - added ipadworks
UPDATE iy_admob SET  
`GETTOC` = 'http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php', 
`GETCACHEDTOC` = 'http://www.iiread.net/iybk/iyGetCachedToc.php||http://www.iiread.net/iybk/iyGetCachedToc.php||http://www.iiread.net/iybk/iyGetCachedToc.php',
`GETPAGE` = 'http://macworks.lolipop.jp/iybk/iyGetPage.php||http://ipadworks.lolipop.jp/iybk/iyGetPage.php||http://www.iyworks.com/iybk/iyGetPage.php' 
WHERE `GETPAGE` = 'http://macworks.lolipop.jp/iybk/iyGetPage.php||http://macworks.lolipop.jp/iybk/iyGetPage.php||http://www.iyworks.com/iybk/iyGetPage.php'


Jun 11 2013 - Distribute among all servers
iyjpnovelreader:
http://iosworks.lolipop.jp/iyjpnovelreader/getToc.php||http://iosworks.lolipop.jp/iyjpnovelreader/getToc.php||http://iosworks.lolipop.jp/iyjpnovelreader/getToc.php||http://iosworks.lolipop.jp/iyjpnovelreader/getToc.php
http://mumuworks.lolipop.jp/iyjpnovelreader/getPage.php||http://iosworks.lolipop.jp/iyjpnovelreader/getPage.php||http://macworks.lolipop.jp/iyjpnovelreader/getPage.php||http://ipadworks.lolipop.jp/iyjpnovelreader/getPage.php

All CN Readers:
UPDATE iy_admob SET  
`GETTOC` = 'http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php', 
`GETCACHEDTOC` = 'http://www.iiread.net/iybk/iyGetCachedToc.php||http://www.iiread.net/iybk/iyGetCachedToc.php||http://www.iiread.net/iybk/iyGetCachedToc.php||http://www.iiread.net/iybk/iyGetCachedToc.php||http://www.iiread.net/iybk/iyGetCachedToc.php',
`GETPAGE` = 'http://www.iyworks.com/iybk/iyGetPage.php||http://mumuworks.lolipop.jp/iybk/iyGetPage.php||http://iosworks.lolipop.jp/iybk/iyGetPage.php||http://macworks.lolipop.jp/iybk/iyGetPage.php||http://ipadworks.lolipop.jp/iybk/iyGetPage.php' 
WHERE `CACHELIMIT` = '20-23'

Jul 08 2013 - added mumubook.net
UPDATE iy_admob SET  
`GETTOC` = 'http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php', 
`GETCACHEDTOC` = 'http://www.iiread.net/iybk/iyGetCachedToc.php||http://www.iiread.net/iybk/iyGetCachedToc.php||http://www.iiread.net/iybk/iyGetCachedToc.php||http://www.iiread.net/iybk/iyGetCachedToc.php||http://www.iiread.net/iybk/iyGetCachedToc.php||http://www.iiread.net/iybk/iyGetCachedToc.php',
`GETPAGE` = 'http://www.iyworks.com/iybk/iyGetPage.php||http://mumuworks.lolipop.jp/iybk/iyGetPage.php||http://iosworks.lolipop.jp/iybk/iyGetPage.php||http://macworks.lolipop.jp/iybk/iyGetPage.php||http://ipadworks.lolipop.jp/iybk/iyGetPage.php||http://www.mumubook.net/iybk/iyGetPage.php' 
WHERE `CACHELIMIT` = '20-23'

UPDATE iy_android SET  
`GETTOC` = 'http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php', 
`GETCACHEDTOC` = 'http://www.iiread.net/iybk/iyGetCachedToc.php||http://www.iiread.net/iybk/iyGetCachedToc.php||http://www.iiread.net/iybk/iyGetCachedToc.php||http://www.iiread.net/iybk/iyGetCachedToc.php||http://www.iiread.net/iybk/iyGetCachedToc.php||http://www.iiread.net/iybk/iyGetCachedToc.php',
`GETPAGE` = 'http://www.iyworks.com/iybk/iyGetPage.php||http://mumuworks.lolipop.jp/iybk/iyGetPage.php||http://iosworks.lolipop.jp/iybk/iyGetPage.php||http://macworks.lolipop.jp/iybk/iyGetPage.php||http://ipadworks.lolipop.jp/iybk/iyGetPage.php||http://www.mumubook.net/iybk/iyGetPage.php' 
WHERE `CACHELIMIT` = '20-23'


Aug 18 2013 - added iybookbaidurankingjp (share with android "iybkjp")
com.iyworks.iybookbaidurankingjp:
GETOC:
http://www.iiread.net/iybkjp/iyGetToc.php||http://www.iiread.net/iybkjp/iyGetToc.php||http://www.iiread.net/iybkjp/iyGetToc.php||http://www.iiread.net/iybkjp/iyGetToc.php||http://www.iiread.net/iybkjp/iyGetToc.php||http://www.iiread.net/iybkjp/iyGetToc.php
GETCACHEDTOC:
http://www.iiread.net/iybkjp/iyGetCachedToc.php||http://www.iiread.net/iybkjp/iyGetCachedToc.php||http://www.iiread.net/iybkjp/iyGetCachedToc.php||http://www.iiread.net/iybkjp/iyGetCachedToc.php||http://www.iiread.net/iybkjp/iyGetCachedToc.php||http://www.iiread.net/iybkjp/iyGetCachedToc.php
GETPAGE:
http://www.iyworks.com/iybkjp/iyGetPage.php||http://mumuworks.lolipop.jp/iybkjp/iyGetPage.php||http://iosworks.lolipop.jp/iybkjp/iyGetPage.php||http://macworks.lolipop.jp/iybkjp/iyGetPage.php||http://ipadworks.lolipop.jp/iybkjp/iyGetPage.php||http://www.mumubook.net/iybkjp/iyGetPage.php

Aug 25 2013 - added iybookbaidurankingjp (share with android "iybkjp")
com.iyworks.iybookbaidurankingjp:
UPDATE iy_admob SET  
`GETTOC` = 'http://www.mumubook.net/iybkjp/iyGetToc.php||http://www.mumubook.net/iybkjp/iyGetToc.php||http://www.mumubook.net/iybkjp/iyGetToc.php||http://www.mumubook.net/iybkjp/iyGetToc.php||http://www.mumubook.net/iybkjp/iyGetToc.php||http://www.mumubook.net/iybkjp/iyGetToc.php', 
`GETCACHEDTOC` = 'http://www.mumubook.net/iybkjp/iyGetCachedToc.php||http://www.mumubook.net/iybkjp/iyGetCachedToc.php||http://www.mumubook.net/iybkjp/iyGetCachedToc.php||http://www.mumubook.net/iybkjp/iyGetCachedToc.php||http://www.mumubook.net/iybkjp/iyGetCachedToc.php||http://www.mumubook.net/iybkjp/iyGetCachedToc.php',
`GETPAGE` = 'http://www.iyworks.com/iybkjp/iyGetPage.php||http://mumuworks.lolipop.jp/iybkjp/iyGetPage.php||http://iosworks.lolipop.jp/iybkjp/iyGetPage.php||http://macworks.lolipop.jp/iybkjp/iyGetPage.php||http://ipadworks.lolipop.jp/iybkjp/iyGetPage.php||http://www.mumubook.net/iybkjp/iyGetPage.php' 
WHERE `BUNDLEID` = 'com.iyworks.iybookbaidurankingjp'


Dec 15 2013 - Add mumubook.net to JPNovelReader8
`GETTOC` = 'http://iosworks.lolipop.jp/iyjpnovelreader/getToc.php||http://iosworks.lolipop.jp/iyjpnovelreader/getToc.php||http://iosworks.lolipop.jp/iyjpnovelreader/getToc.php||http://iosworks.lolipop.jp/iyjpnovelreader/getToc.php||http://iosworks.lolipop.jp/iyjpnovelreader/getToc.php'

`GETPAGE` = 'http://mumuworks.lolipop.jp/iyjpnovelreader/getPage.php||http://iosworks.lolipop.jp/iyjpnovelreader/getPage.php||http://macworks.lolipop.jp/iyjpnovelreader/getPage.php||http://ipadworks.lolipop.jp/iyjpnovelreader/getPage.php||http://www.mumubook.net/iyjpnovelreader/getPage.php' 


Jan 21 2014 - Add puffworks.lolippop.jp to diversify the traffic
UPDATE iy_admob SET  
`GETPAGE` = 'http://www.iyworks.com/iybk/iyGetPage.php||http://iosworks.lolipop.jp/iybk/iyGetPage.php||http://macworks.lolipop.jp/iybk/iyGetPage.php||http://ipadworks.lolipop.jp/iybk/iyGetPage.php||http://www.mumubook.net/iybk/iyGetPage.php||http://puffworks.lolipop.jp/iybk/iyGetPage.php' 
WHERE `GETTOC` = 'http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php'


Change
"http://iosworks.lolipop.jp/iyjpnovelreader/getToc.php||http://iosworks.lolipop.jp/iyjpnovelreader/getToc.php||http://iosworks.lolipop.jp/iyjpnovelreader/getToc.php||http://iosworks.lolipop.jp/iyjpnovelreader/getToc.php||http://iosworks.lolipop.jp/iyjpnovelreader/getToc.php" "http://mumuworks.lolipop.jp/iyjpnovelreader/getPage.php||http://iosworks.lolipop.jp/iyjpnovelreader/getPage.php||http://macworks.lolipop.jp/iyjpnovelreader/getPage.php||http://ipadworks.lolipop.jp/iyjpnovelreader/getPage.php||http://www.mumubook.net/iyjpnovelreader/getPage.php"
to
"http://iosworks.lolipop.jp/iyjpnovelreader/getToc.php||http://iosworks.lolipop.jp/iyjpnovelreader/getToc.php||http://iosworks.lolipop.jp/iyjpnovelreader/getToc.php||http://iosworks.lolipop.jp/iyjpnovelreader/getToc.php||http://iosworks.lolipop.jp/iyjpnovelreader/getToc.php||http://iosworks.lolipop.jp/iyjpnovelreader/getToc.php" 
"http://mumuworks.lolipop.jp/iyjpnovelreader/getPage.php||http://iosworks.lolipop.jp/iyjpnovelreader/getPage.php||http://macworks.lolipop.jp/iyjpnovelreader/getPage.php||http://ipadworks.lolipop.jp/iyjpnovelreader/getPage.php||http://www.mumubook.net/iyjpnovelreader/getPage.php||http://puffworks.lolipop.jp/iyjpnovelreader/getPage.php"

Change 
"http://www.mumubook.net/iybkjp/iyGetToc.php||http://www.mumubook.net/iybkjp/iyGetToc.php||http://www.mumubook.net/iybkjp/iyGetToc.php||http://www.mumubook.net/iybkjp/iyGetToc.php||http://www.mumubook.net/iybkjp/iyGetToc.php||http://www.mumubook.net/iybkjp/iyGetToc.php"
"http://www.mumubook.net/iybkjp/iyGetCachedToc.php||http://www.mumubook.net/iybkjp/iyGetCachedToc.php||http://www.mumubook.net/iybkjp/iyGetCachedToc.php||http://www.mumubook.net/iybkjp/iyGetCachedToc.php||http://www.mumubook.net/iybkjp/iyGetCachedToc.php||http://www.mumubook.net/iybkjp/iyGetCachedToc.php"
"http://www.iyworks.com/iybkjp/iyGetPage.php||http://mumuworks.lolipop.jp/iybkjp/iyGetPage.php||http://iosworks.lolipop.jp/iybkjp/iyGetPage.php||http://macworks.lolipop.jp/iybkjp/iyGetPage.php||http://ipadworks.lolipop.jp/iybkjp/iyGetPage.php||http://www.mumubook.net/iybkjp/iyGetPage.php"
to
"http://www.mumubook.net/iybkjp/iyGetToc.php||http://www.mumubook.net/iybkjp/iyGetToc.php||http://www.mumubook.net/iybkjp/iyGetToc.php||http://www.mumubook.net/iybkjp/iyGetToc.php||http://www.mumubook.net/iybkjp/iyGetToc.php||http://www.mumubook.net/iybkjp/iyGetToc.php||http://www.mumubook.net/iybkjp/iyGetToc.php"
"http://www.mumubook.net/iybkjp/iyGetCachedToc.php||http://www.mumubook.net/iybkjp/iyGetCachedToc.php||http://www.mumubook.net/iybkjp/iyGetCachedToc.php||http://www.mumubook.net/iybkjp/iyGetCachedToc.php||http://www.mumubook.net/iybkjp/iyGetCachedToc.php||http://www.mumubook.net/iybkjp/iyGetCachedToc.php||http://www.mumubook.net/iybkjp/iyGetCachedToc.php"
"http://www.iyworks.com/iybkjp/iyGetPage.php||http://mumuworks.lolipop.jp/iybkjp/iyGetPage.php||http://iosworks.lolipop.jp/iybkjp/iyGetPage.php||http://macworks.lolipop.jp/iybkjp/iyGetPage.php||http://ipadworks.lolipop.jp/iybkjp/iyGetPage.php||http://www.mumubook.net/iybkjp/iyGetPage.php||http://puffworks.lolipop.jp/iybkjp/iyGetPage.php"


Mar 11 2014 - change www.mumubook.net to goatworks
http://iosworks.lolipop.jp/iyjpnovelreader/getToc.php||http://iosworks.lolipop.jp/iyjpnovelreader/getToc.php||http://iosworks.lolipop.jp/iyjpnovelreader/getToc.php||http://iosworks.lolipop.jp/iyjpnovelreader/getToc.php||http://iosworks.lolipop.jp/iyjpnovelreader/getToc.php||http://iosworks.lolipop.jp/iyjpnovelreader/getToc.php
http://mumuworks.lolipop.jp/iyjpnovelreader/getPage.php||http://iosworks.lolipop.jp/iyjpnovelreader/getPage.php||http://macworks.lolipop.jp/iyjpnovelreader/getPage.php||http://ipadworks.lolipop.jp/iyjpnovelreader/getPage.php||http://puffworks.lolipop.jp/iyjpnovelreader/getPage.php||http://goatworks.lolipop.jp/iyjpnovelreader/getPage.php

http://www.iyworks.com/iybkjp/iyGetPage.php||http://mumuworks.lolipop.jp/iybkjp/iyGetPage.php||http://iosworks.lolipop.jp/iybkjp/iyGetPage.php||http://macworks.lolipop.jp/iybkjp/iyGetPage.php||http://ipadworks.lolipop.jp/iybkjp/iyGetPage.php||http://puffworks.lolipop.jp/iybkjp/iyGetPage.php||http://goatworks.lolipop.jp/iybkjp/iyGetPage.php


Apr 09 2014 - add to all servers
jpnovelreader 8 old DONE
http://iosworks.lolipop.jp/iyjpnovelreader/getToc.php||http://iosworks.lolipop.jp/iyjpnovelreader/getToc.php||http://iosworks.lolipop.jp/iyjpnovelreader/getToc.php||http://iosworks.lolipop.jp/iyjpnovelreader/getToc.php||http://iosworks.lolipop.jp/iyjpnovelreader/getToc.php||http://iosworks.lolipop.jp/iyjpnovelreader/getToc.php||http://iosworks.lolipop.jp/iyjpnovelreader/getToc.php

http://mumuworks.lolipop.jp/iyjpnovelreader/getPage.php||http://iosworks.lolipop.jp/iyjpnovelreader/getPage.php||http://macworks.lolipop.jp/iyjpnovelreader/getPage.php||http://ipadworks.lolipop.jp/iyjpnovelreader/getPage.php||http://puffworks.lolipop.jp/iyjpnovelreader/getPage.php||http://goatworks.lolipop.jp/iyjpnovelreader/getPage.php||http://www.mumubook.net/iyjpnovelreader/getPage.php

jpnovelreader new DONE

http://www.iiread.net/iybkjp/iyGetToc.php||http://www.iiread.net/iybkjp/iyGetToc.php||http://www.iiread.net/iybkjp/iyGetToc.php||http://www.iiread.net/iybkjp/iyGetToc.php||http://www.iiread.net/iybkjp/iyGetToc.php||http://www.iiread.net/iybkjp/iyGetToc.php||http://www.iiread.net/iybkjp/iyGetToc.php||http://www.iiread.net/iybkjp/iyGetToc.php

http://www.iiread.net/iybkjp/iyGetCachedToc.php||http://www.iiread.net/iybkjp/iyGetCachedToc.php||http://www.iiread.net/iybkjp/iyGetCachedToc.php||http://www.iiread.net/iybkjp/iyGetCachedToc.php||http://www.iiread.net/iybkjp/iyGetCachedToc.php||http://www.iiread.net/iybkjp/iyGetCachedToc.php||http://www.iiread.net/iybkjp/iyGetCachedToc.php||http://www.iiread.net/iybkjp/iyGetCachedToc.php

http://www.iyworks.com/iybkjp/iyGetPage.php||http://mumuworks.lolipop.jp/iybkjp/iyGetPage.php||http://iosworks.lolipop.jp/iybkjp/iyGetPage.php||http://macworks.lolipop.jp/iybkjp/iyGetPage.php||http://ipadworks.lolipop.jp/iybkjp/iyGetPage.php||http://puffworks.lolipop.jp/iybkjp/iyGetPage.php||http://goatworks.lolipop.jp/iybkjp/iyGetPage.php||http://www.mumubook.net/iybkjp/iyGetPage.php

UPDATE iy_admob SET  
`GETTOC` = 'http://www.iiread.net/iybkjp/iyGetToc.php||http://www.iiread.net/iybkjp/iyGetToc.php||http://www.iiread.net/iybkjp/iyGetToc.php||http://www.iiread.net/iybkjp/iyGetToc.php||http://www.iiread.net/iybkjp/iyGetToc.php||http://www.iiread.net/iybkjp/iyGetToc.php||http://www.iiread.net/iybkjp/iyGetToc.php||http://www.iiread.net/iybkjp/iyGetToc.php', 
`GETCACHEDTOC` = 'http://www.iiread.net/iybkjp/iyGetCachedToc.php||http://www.iiread.net/iybkjp/iyGetCachedToc.php||http://www.iiread.net/iybkjp/iyGetCachedToc.php||http://www.iiread.net/iybkjp/iyGetCachedToc.php||http://www.iiread.net/iybkjp/iyGetCachedToc.php||http://www.iiread.net/iybkjp/iyGetCachedToc.php||http://www.iiread.net/iybkjp/iyGetCachedToc.php||http://www.iiread.net/iybkjp/iyGetCachedToc.php',
`GETPAGE` = 'http://www.iyworks.com/iybkjp/iyGetPage.php||http://mumuworks.lolipop.jp/iybkjp/iyGetPage.php||http://iosworks.lolipop.jp/iybkjp/iyGetPage.php||http://macworks.lolipop.jp/iybkjp/iyGetPage.php||http://ipadworks.lolipop.jp/iybkjp/iyGetPage.php||http://puffworks.lolipop.jp/iybkjp/iyGetPage.php||http://goatworks.lolipop.jp/iybkjp/iyGetPage.php||http://www.mumubook.net/iybkjp/iyGetPage.php' 
WHERE `CACHELIMIT` = '19-23'


cnnovelreader All DONE

http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php

http://www.iiread.net/iybk/iyGetCachedToc.php||http://www.iiread.net/iybk/iyGetCachedToc.php||http://www.iiread.net/iybk/iyGetCachedToc.php||http://www.iiread.net/iybk/iyGetCachedToc.php||http://www.iiread.net/iybk/iyGetCachedToc.php||http://www.iiread.net/iybk/iyGetCachedToc.php||http://www.iiread.net/iybk/iyGetCachedToc.php||http://www.iiread.net/iybk/iyGetCachedToc.php

http://www.iyworks.com/iybk/iyGetPage.php||http://mumuworks.lolipop.jp/iybk/iyGetPage.php||http://iosworks.lolipop.jp/iybk/iyGetPage.php||http://macworks.lolipop.jp/iybk/iyGetPage.php||http://ipadworks.lolipop.jp/iybk/iyGetPage.php||http://puffworks.lolipop.jp/iybk/iyGetPage.php||http://goatworks.lolipop.jp/iybk/iyGetPage.php||http://www.mumubook.net/iybk/iyGetPage.php

UPDATE iy_admob SET  
`GETTOC` = 'http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php', 
`GETCACHEDTOC` = 'http://www.iiread.net/iybk/iyGetCachedToc.php||http://www.iiread.net/iybk/iyGetCachedToc.php||http://www.iiread.net/iybk/iyGetCachedToc.php||http://www.iiread.net/iybk/iyGetCachedToc.php||http://www.iiread.net/iybk/iyGetCachedToc.php||http://www.iiread.net/iybk/iyGetCachedToc.php||http://www.iiread.net/iybk/iyGetCachedToc.php||http://www.iiread.net/iybk/iyGetCachedToc.php',
`GETPAGE` = 'http://www.iyworks.com/iybk/iyGetPage.php||http://mumuworks.lolipop.jp/iybk/iyGetPage.php||http://iosworks.lolipop.jp/iybk/iyGetPage.php||http://macworks.lolipop.jp/iybk/iyGetPage.php||http://ipadworks.lolipop.jp/iybk/iyGetPage.php||http://puffworks.lolipop.jp/iybk/iyGetPage.php||http://goatworks.lolipop.jp/iybk/iyGetPage.php||http://www.mumubook.net/iybk/iyGetPage.php' 
WHERE `CACHELIMIT` = '20-23'


[Apr 13 2014] - add beeworks to all script
UPDATE iy_admob SET  
`GETTOC` = 'http://www.iiread.net/iybkjp/iyGetToc.php||http://www.iiread.net/iybkjp/iyGetToc.php||http://www.iiread.net/iybkjp/iyGetToc.php||http://www.iiread.net/iybkjp/iyGetToc.php||http://www.iiread.net/iybkjp/iyGetToc.php||http://www.iiread.net/iybkjp/iyGetToc.php||http://www.iiread.net/iybkjp/iyGetToc.php||http://www.iiread.net/iybkjp/iyGetToc.php||http://www.iiread.net/iybkjp/iyGetToc.php', 
`GETCACHEDTOC` = 'http://www.iiread.net/iybkjp/iyGetCachedToc.php||http://www.iiread.net/iybkjp/iyGetCachedToc.php||http://www.iiread.net/iybkjp/iyGetCachedToc.php||http://www.iiread.net/iybkjp/iyGetCachedToc.php||http://www.iiread.net/iybkjp/iyGetCachedToc.php||http://www.iiread.net/iybkjp/iyGetCachedToc.php||http://www.iiread.net/iybkjp/iyGetCachedToc.php||http://www.iiread.net/iybkjp/iyGetCachedToc.php||http://www.iiread.net/iybkjp/iyGetCachedToc.php',
`GETPAGE` = 'http://www.iyworks.com/iybkjp/iyGetPage.php||http://mumuworks.lolipop.jp/iybkjp/iyGetPage.php||http://iosworks.lolipop.jp/iybkjp/iyGetPage.php||http://macworks.lolipop.jp/iybkjp/iyGetPage.php||http://ipadworks.lolipop.jp/iybkjp/iyGetPage.php||http://puffworks.lolipop.jp/iybkjp/iyGetPage.php||http://goatworks.lolipop.jp/iybkjp/iyGetPage.php||http://www.mumubook.net/iybkjp/iyGetPage.php||http://beeworks.lolipop.jp/iybkjp/iyGetPage.php' 
WHERE `CACHELIMIT` = '19-23'


UPDATE iy_admob SET  
`GETTOC` = 'http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php||http://www.iiread.net/iybk/iyGetToc.php', 
`GETCACHEDTOC` = 'http://www.iiread.net/iybk/iyGetCachedToc.php||http://www.iiread.net/iybk/iyGetCachedToc.php||http://www.iiread.net/iybk/iyGetCachedToc.php||http://www.iiread.net/iybk/iyGetCachedToc.php||http://www.iiread.net/iybk/iyGetCachedToc.php||http://www.iiread.net/iybk/iyGetCachedToc.php||http://www.iiread.net/iybk/iyGetCachedToc.php||http://www.iiread.net/iybk/iyGetCachedToc.php||http://www.iiread.net/iybk/iyGetCachedToc.php',
`GETPAGE` = 'http://www.iyworks.com/iybk/iyGetPage.php||http://mumuworks.lolipop.jp/iybk/iyGetPage.php||http://iosworks.lolipop.jp/iybk/iyGetPage.php||http://macworks.lolipop.jp/iybk/iyGetPage.php||http://ipadworks.lolipop.jp/iybk/iyGetPage.php||http://puffworks.lolipop.jp/iybk/iyGetPage.php||http://goatworks.lolipop.jp/iybk/iyGetPage.php||http://www.mumubook.net/iybk/iyGetPage.php||http://beeworks.lolipop.jp/iybk/iyGetPage.php' 
WHERE `CACHELIMIT` = '20-23'


Apr 17 2014 - reduce burden to iyworks
UPDATE iy_admob SET  
`GETTOC` = 'http://www.iiread.net/iybkjp/iyGetToc.php||http://www.iiread.net/iybkjp/iyGetToc.php||http://www.iiread.net/iybkjp/iyGetToc.php||http://www.iiread.net/iybkjp/iyGetToc.php||http://www.iiread.net/iybkjp/iyGetToc.php||http://www.iiread.net/iybkjp/iyGetToc.php||http://www.iiread.net/iybkjp/iyGetToc.php||http://www.iiread.net/iybkjp/iyGetToc.php', 
`GETCACHEDTOC` = 'http://www.iiread.net/iybkjp/iyGetCachedToc.php||http://www.iiread.net/iybkjp/iyGetCachedToc.php||http://www.iiread.net/iybkjp/iyGetCachedToc.php||http://www.iiread.net/iybkjp/iyGetCachedToc.php||http://www.iiread.net/iybkjp/iyGetCachedToc.php||http://www.iiread.net/iybkjp/iyGetCachedToc.php||http://www.iiread.net/iybkjp/iyGetCachedToc.php||http://www.iiread.net/iybkjp/iyGetCachedToc.php',
`GETPAGE` = 'http://mumuworks.lolipop.jp/iybkjp/iyGetPage.php||http://iosworks.lolipop.jp/iybkjp/iyGetPage.php||http://macworks.lolipop.jp/iybkjp/iyGetPage.php||http://ipadworks.lolipop.jp/iybkjp/iyGetPage.php||http://puffworks.lolipop.jp/iybkjp/iyGetPage.php||http://goatworks.lolipop.jp/iybkjp/iyGetPage.php||http://www.mumubook.net/iybkjp/iyGetPage.php||http://beeworks.lolipop.jp/iybkjp/iyGetPage.php' 
WHERE `CACHELIMIT` = '19-23'

May 5 2014 - Optimize Reading List
UPDATE `iy_readinglist` SET `SCORE`=`SCORE`/100, `CNT`=`CNT`/50 WHERE `URLRAW` LIKE '%www.59to.com%' 

------------------------------------------------------------------------------------------
<cnnovelsrclist01/bookcollection02>
------------------------------------------------------------------------------------------

<strong><a href="http://www.ttdu.net/|-|site01"> ［x］天天读书</a></strong><sub><small> - 速度快，藏书偏重最新热门小说</small></sub>
<strong><a href="http://www.kkkxs.com/|-|site02"> ［x］3k小说网</a></strong><sub><small> - 速度较快，藏书全，质量好</small></sub>
<strong><a href="http://book.mihua.net/book/top.php|-|site03"> ［+］米花书库</a></strong><sub><small> - 各类图书齐全，质量较好 </small></sub>
<strong><a href="http://www.59to.com/|-|site04"> ［+］伍九文学</a></strong><sub><small> - 更新即时，适合每日连载小说阅读</small></sub>
------------------------------------------------------------------------------------------
<Risk Control>
------------------------------------------------------------------------------------------
总结：
1. Risk: if the novel source site (e.g. www.ttdu.com) were not available anymore
Works for iybaiduranking, iybookolfanrenxiuxian, iyjpnovelreader, iycnnovelreader
 on server side, config.txt->version=1, 2, 3,...
If the source is changed, change the config will cause all the installed client to "Clear Cache" only once. It will avoid any issue in case of the difference in TOC.
(tested Dec 2 2012)

2. Risk: if the novel source site blocks the access from www.iywork.com
 a. it is not very likely to happen as the page is requested from client iOS, not from server, only the TOC is requested from Server, but should not be extensive!
 b. if it happens, we can consider to migrate to a new server in relative short time.


------------------------------------------------------------------------------------------
<Keywords>
------------------------------------------------------------------------------------------

经验总结：
1. English的Keyword 所有语言AppStore都能搜到，其他语言，只对应其本国的Store，其他语言Store设置时无法搜到。－》英文Keyword最重要，需要认真考虑
2. 不管Default Language，英文关键词一定会搜到，英语以外各语言（中文，日文）关键词只在相应AppStore中搜索才会出现。
3. 用户ID只能属于一个语言／国家的App Store
4. 英文Title为主，其他语言为辅！！！！
＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋
［MUST INCLUDE］
*** 网络,小说,文库,读书,阅读,排行,必读,连载,经典,下载,名著,最新,章节,文学,电子书,故事,有声,评书,畅销,精选, ***
［GOOD TO INCLUDE］
*** 武侠,玄幻,都市,言情,历史,宫斗,网游,科幻,恐怖,收藏,军事,穿越,情色,禁书,古典,四大,笑话,动漫,txt,rss,rank,reader,免费,人气,书库, ***

［CLASSIC KEYWORDS］
*** 金庸,古龙,百家,起点,诛仙,盗墓,明朝,三国,西游,水浒,金瓶梅,明朝,  ***

［NET NOVEL］
*** 武动,乾坤,遮天,凡人,修仙,甄嬛,傲世,将夜,圣王,杀神,校花,校园,修真,神印,斗破,美女,总裁,家丁,百炼,极品,笔记,黑道,特种,后宫,空姐,同居,  ***

［HOT BOOK］
*** 小时代,那些年,悟空,鬼吹,活着,藏地,丰乳,莫言,天龙,,  ***

＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋
V2.5 July 1 2014
CN: 小说连载阅读 - 追书利器 书迷必备 海量图书 每日更新
金庸,古龙,百家,悬疑,完本,成人,世界,仙侠,三国,西游,水浒,金瓶,明朝,清朝,极品,神仙,事件,时代,大话,官场,后宫,高手,性爱,校花,黑道,修真,人物,青春,暴走,美女,总裁,空姐,完结
EN: 小说最新章节阅读器 - 百度排行热评小说 最火最热门网络图书
文库,读书,阅读,必读,连载,经典,下载,好看,转码,离线,电子书,书库,四大,畅销,精选,武侠,玄幻,都市,言情,历史,宫斗,网游,科幻,恐怖,收藏,军事,穿越,侦探,情色,禁书,评书,快眼,看书

----
V1.9 Apr 20 2014
CN：玄幻修仙小说 - 网络精品 热门合集 追书利器 书迷必读
金庸,家丁,极品,异界,诛仙,番茄,射雕,三国,西游,水浒,金瓶梅,明朝,魔法,天下,黑道,高手,唐门,皇帝,快眼,英雄,人生,校园,重生,爱情,莽荒,美女,总裁,凡人,空姐,主宰,风暴,神仙
EN：玄幻修真小说 – 海量精选网络连载小说 免费阅读 每日更新
在线,书库,读书,看书,排行,火爆,完结,推荐,奇幻,天翼,下载,爆走,限免,文学,电子,四大,武侠,魔幻,武林,仙侠,仙剑,江湖,网恋,网游,神话,穿越,升级,最新,章节,皇帝,都市,伙伴,幻想

----
v1.9 Dec 8 2014
JP (only Japan App Store):
面白すぎる/一気読み注意！ケータイ小説⑧
ノベル, 実話, 愛情, まとめ, 好評, 文学, 社会, 青空, 文庫, 女子, 男子, 高生, 笑い, 名作, 少年, 女優, 少女, モテ, 恋愛, 歴史, ホラー, マンガ, コミック, オトナ, 占い, 暴走, 魔法, アニメ, 漫画, 事件

EN (Searchable Worldwide):
スマホ小説リーダー⑧ - 完全無料！恋愛、冒険、ミステリ〜
図書, 投稿, しおり, プロ, 彼女, 彼氏, 大人, 新作, 雑談, 怪談, 伝説, 完結, 連載, 話題, 物語, 妖怪, 電子書籍, 純愛, 読書, 体験, 上司, 冒険, ラブ, 青春, 学園, 推理

What's new:
• 大画面iPhone6対応：縦/横向き表示
• しおりを複数のデバイスで同期可能
• 新機能：スマート検索、関連、投票
• 電子書籍（EPUB形式）対応可能
• 小説追加は新しいデザインへ移行
• 安定性向上、微細な問題の修正
---

V1.8 Dec 12 2014
NEW:
JP:
携帯小説⑨ - 人気作品 イッキ読み！
小説,スマホ,ノベル,ラノベ,連載,読書,本棚,日記,物語,電子,書籍,文庫,図書,作家,青空,文学,名作,新作,記事,まとめ,リーダー,書店,伝説,マンガ,動画,ダウンロード,ネット,無料,ブック

EN:
ケータイ小説リーダー 毎日更新 魔法 冒険 SF ホラー ミステリ~
推理,歴史,現代,恋愛,文字,笑い,少女,女子,彼氏,高生,アニメ,大好き,おとな,大人,ラブ,雑誌,ドラマ,怪談,診断,暇つぶし,社会,学園,コミック,ニュース,不良,事件,放題,ヒマ,新刊,文芸

OLD:
JP:
携帯小説⑨ - 人気作品イッキ読み！
携帯,小説,スマホ,ノベル,ラノベ,読書,文学,人気,名作,青空,新作,図書,日記,作家,特集,大賞,まとめ,マンガ,書店,推理,歴史,現代,恋愛,友情,ラジオ,文字,伝説,動画,しおり,ダウンロード

EN:
ケータイ小説リーダー⑨ - 読み放題!魔法,SF,ホラー,ミステリ~
連載,受賞,電子,書籍,少女,女子,高生,愛情,アニメ,美女,彼氏,冒険,純愛,文庫,おとな,大人,読本,ラブ,浮気,雑談,怪談,18禁,社会,先生,新人,投稿,学園,不良,事件,記事,物語,会話,無料

V1.9 Nov 2014
面白すぎる/一気読み注意！ケータイ小説⑧
スマホ小説リーダー⑧ - 完全無料！恋愛、冒険、ミステリ〜
EN:図書,投稿,しおり,プロ,アダルト,彼女,彼氏,大人,新作,雑談,怪談,伝説,完結,連載,話題,エッチ,物語,妖怪,エロ,電子書籍,純愛,浮気,読書,体験,上司,冒険,ラブ,セックス,青春,学園,推理
JP:ノベル,実話,愛情,まとめ,好評,文学,社会,青空,文庫,女子,男子,高生,笑い,名作,少年,女性,少女,モテ,官能,恋愛,歴史,ホラー,マンガ,コミック,オトナ,占い,暴走,魔法,アニメ,漫画,事件

V1.8 July 2014
EN:図書, 急上昇, 投稿, しおり, プロ, アダルト, 彼女, 彼氏, 大人, 新作, 雑談, 怪談, 伝説, 完結, 連載, 話題, 新着, 殿堂, 受賞, 書籍, 電子, 純愛, 浮気, 逆ハ, 体験, 上司, 激甘, 冒険, ラブ, 青春, 学園, 主人
JP:ノベル, ラノベ, 大賞, 実話, 愛情, 好評, 文学, 社会, 青空, 文庫, 女子, 男子, 中高生, 実話, 名作, 少年, 女性, 少女, モテ, 官能, 恋愛, 歴史, 現代, ホラー, ミステリ, SF, 占い, 魔術, 若者, 勇者, 成長

V1.5 Apr 1 2014
EN: ケータイ小説無料で読む⑧ - 人気作品、全てただ、読み放題！

EN OLD: 図書,怪談,読み放題,彼女,彼氏,漫画,マンガ,コミック,アダルト,純愛,浮気,幸せ,経済,女医,大人,会話,雑誌,伝説,エロ,受賞,冒険,青春,学園,書籍,電子,ラブ,完結,連載,話題,新着,殿堂
EN: 図書,急上昇,投稿,しおり,プロ,アダルト,彼女,彼氏,大人,新作,雑談,怪談,伝説,完結,連載,話題,新着,殿堂,受賞,書籍,電子,純愛,浮気,逆ハ,体験,上司,激甘,冒険,ラブ,青春,学園,主人

Keywords for reader function, book type, book category: 
EN: 図書,急上昇,投稿,しおり,プロ,アダルト,彼女,彼氏,大人,新作,雑談,怪談,伝説,完結,連載,話題,新着,殿堂,受賞,書籍,電子,
JP: ノベル,ラノベ,大賞,実話,愛情,好評,文学,社会,青空,文庫,女子,男子,中高生,実話,名作,少年,女性,少女

Keywords for the related keywords of the books available: 
EN: 純愛,浮気,逆ハ,体験,上司,激甘,冒険,ラブ,青春,学園,主人
JP: モテ,官能,恋愛,歴史,現代,ホラー,ミステリ,SF,占い,学校,魔術,若者,勇者,成長

JP: 携帯小説リーダー⑧ - 読者人気作品 毎日更新

JP: ノベル,ラノベ,大賞,実話,愛情,好評,文学,社会,青空,文庫,女子,男子,中高生,実話,名作,少年,女性,少女,モテ,官能,恋愛,歴史,現代,ホラー,ミステリ,SF,占い,魔術,若者,勇者,成長


V1.8 Nov 2014
ケータイ小説リーダー⑨ - 話題の連載新着ノベル、毎日更新
EN:図書,作家,読書,怪談,大賞,特集,彼女,彼氏,短編,長編,日記,モデル,純愛,浮気,文庫,読破,人妻,おとな,大人,18禁,読本,エロ,雑談,エッチ,官能,青春,先生,学園,電子,書籍,ラブ,完結
携帯小説リーダー⑨ - 人気作品イッキ読み！
JP:スマホ,ラノベ,事件,文学,名作,青空,Hな,禁断,学校,高生,体験,不良,少年,少女,女子,愛情,アニメ,まんが,社会,歴史,現代,恋愛,友情,異世界,魔法,冒険,学園,ホラー,ミステリ,SF,新作

v1.7 Sep 2014
携帯小説リーダー⑨ - 人気作品、全て無料、読み放題！
EN:図書,作家,読書,怪談,大賞,特集,彼女,彼氏,短編,長編,日記,モデル,純愛,浮気,文庫,経済,人妻,女医,大人,18禁,読本,エロ,雑談,受賞,官能,青春,先生,学園,書籍,電子,ラブ,完結,伝説
JP:しおり,スマホ,ラノベ,事件,文学,名作,青空,Hな,禁断,学校,高生,体験,不良,少年,少女,女子,愛情,好評,社会,歴史,現代,恋愛,友情,異世界,魔法,冒険,学園,ホラー,ミステリ,SF,新作

v1.3 Mar 11 2014
EN: ケータイ小説を読む⑨ - 話題の連載新着ノベル、毎日更新

EN: 図書,作家,読書,怪談,大賞,特集,彼女,彼氏,短編,長編,日記,モデル,純愛,浮気,文庫,経済,人妻,女医,大人,18禁,読本,エロ,雑談,受賞,官能,青春,先生,学園,書籍,電子,ラブ,完結,伝説

JP: 携帯小説リーダー⑨ - 人気作品、全て無料、読み放題！

JP: しおり,スマホ,ラノベ,ネット,Hな,文学,名作,青空,禁断,学校,高生,体験,不良,少年,少女,女子,愛情,好評,社会,歴史,現代,恋愛,友情,異世界,魔法,冒険,学園,ホラー,ミステリ,SF

• スマホ最適化したケータイ・ネット小説無料リーダーです。胸キュン、トキメキ、憧れ恋愛モノや、切なくて涙する感動青春モノなど無料作品多数！
• iBook風 → 自然な本を読む感覚で小説を閲覧する。
• 目に優しい背景色とフォントサイズを選択できる。

特徴：
- 読者人気ランキング毎日更新！ 
読者人気順でおすすめの小説を簡単に入手できる！ 
- 便利さとスピードの工夫 
リアルタイムプリロード機能により、電波が届かない場所でも小説（一部）を閲覧できる一方、時間かかる全データのプリロードしないので、アプリの起動時間を短縮できる。 
- スマホサイズに最適化機能 
小説の内容をスマホ上に見やすくするように最適化した（iBookリーダー風）。ページ毎に画面の拡大、縮小操作必要なく、自然な本を読む感覚で記事を閲覧する。すべての機種対応。 
- 目に優しいデザイン 
目に優しい背景色とフォントサイズを選択できる 
- Line, Facebook、Twitterにシャア機能 

* 小説削除 - 本棚画面に指で左スワイプすると「削除」 が表示されます。

本アプリはSafariリーダーと同じ、ウェブ上で公開されている小説ページをより快適に読むためのリーダー（専用ブラウザ/ビュー）です。ユーザは小説ウェブページをアクセスする際、直にグーグルか各サイトへ接続することになります。各サイトのデータを自設サーバに蓄積し、再配布の行為は一切行っておりません。 
ウェブページをリクエスト、解析する際、インターネット接続速度により、数秒から数十秒まで時間がかかることがあります。


--------
v1.1 May 2 2013
EN: 民间那些书－童年的回忆 必读的经典
网络,小说,文库,读书,阅读,排行,必读,连载,经典,下载,名著,热门,文学,电子书,书库,成语,畅销,精选,禁书,侦探,都市,言情,修仙,现代,近代,收藏,军事,悬疑,神秘,爱情,青春,传说

CN:民间那些书－童年的回忆 必读的经典
民俗,老百姓,西游,四大,读者,华夏,古代,童话,文化,人在,传统,人物,年代,怪谈,那些事,传记,教育,皇帝,聊斋,神话,故事会,大王,知识,青年,红楼,佛经,民族,孩子,禁忌,美食,历史


v1.0 Mar 25 2013 
EN:
中国民间那些书 - Mobile Book Reader
[MUST INCLUDE] ＋ [GOOD TO INCLUDE]
网络,小说,文库,读书,阅读,排行,必读,连载,经典,下载,名著,热门,文学,电子书,书库,故事,畅销,精选,禁书,侦探,都市,言情,历史,现代,近代,收藏,军事,悬疑,神秘,爱情,青春,全集,传说

CN:
中国民间那些书－在线图书阅读器
民俗,老百姓,人民,民族,故事,华夏,古代,中文,文化,时代,古人,诗词,人物,年代,怪谈,那些事,传记,佛经,皇帝,聊斋,神话,纪实,散文,知识,青年,战争,姑娘,社会,习惯,禁忌,饮食,皇帝

----
v1.3 Mar 24 2013 Updated
EN:図書,読む,言葉,怪談,読み放題,彼女,彼氏,稼ぐ,金,習慣,学ぶ,純愛,浮気,幸せ,経済,女医,大人,会話,読本,伝説,作品,受賞,冒険,青春,学園,書籍,電子,ラブ,完結,連載,話題,新着,殿堂

JP:人気,ノベル,ラノベ,若者,男子,芸能,文芸,愛情,好評,更新,文学,社会,青空,文庫,女性,モテ,恋愛,歴史,現代,ホラー,ミステリ,SF,雑学,占い,学校,女子,中高生,実話,名作,少年,少女

v1.2 Mar 14 2013 Updated
EN:net,rss,akb,読む,彼女,彼氏,稼ぐ,金,習慣,学ぶ,英語,浮気,幸せ,経済,言葉,女医,大人,会話,読本,伝説,名作,読み放題,受賞,冒険,青春,学園,書籍,電子,ラブ

JP:ノベル,無料,男性,芸能,図書,野,いちご,おすすめ,ネット,文学,社会,青空,文庫,完結,FC,殿堂,女性,モテ,恋愛,歴史,現代,ホラー,ミステリ,SF,雑学,成功,占い



v1.1 Dec 24 2012 Updated
EN:net,rss,rank,読む,彼女,彼氏,稼ぐ,金,習慣,学ぶ,英語,浮気,幸せ,経済,言葉,女医,大人,会話,読本,伝説,名作,読み放題,受賞,冒険,青春,学園,書籍,電子,ラブ

JP:ノベル,無料,魔法,iらんど,図書館,野,いちご,おすすめ,ネット,文学,社会,青空,文庫,完結,FC,殿堂,女性向け,モテ,恋愛,歴史,現代,ホラー,ミステリ,SF,雑学,成功


----
v1.0 Feb 24 2013 Updated
EN:
知青读过的那些书 - 激情燃烧的岁月 网络小说易读器
[MUST INCLUDE] ＋ [GOOD TO INCLUDE]
网络,小说,文库,读书,阅读,排行,必读,连载,经典,下载,名著,热门,文学,电子书,书库,故事,畅销,精选,禁书,侦探,都市,言情,历史,现代,近代,收藏,军事,悬疑,神秘,爱情,青春,全集,手抄本

CN:
知青读过的那些书 - 时代阵痛下的蹉跎岁月 网络小说易读器
毛泽东,文革,解放,十二,明国,革命,逝去,文化,时代,琼瑶,伟人,人物,年代,革命,校花,中华,传记,激情,动乱,农村,十年,那些,红色,知识,青年,战争,无知,社会,主义,上海,莫言,末代,皇帝

Replaced irrelevant Keywords including 网游,科幻,金庸,明朝,西游,水浒,校花,成人,激情,情色,禁书,金瓶 and others.


----
v1.0 Jan 26 2013 Updated
EN:
80后读过的那些书 - 幼年青年时代的回忆 网络电子书易读器
[MUST INCLUDE] ＋ [GOOD TO INCLUDE]
网络,小说,文库,读书,阅读,排行,必读,连载,经典,下载,名著,热门,文学,电子书,书库,故事,畅销,精选,武侠,玄幻,都市,言情,历史,宫斗,网游,科幻,恐怖,收藏,军事,穿越,情色,禁书,评书

CN:
80后读过的那些书 - 一代人的共同回忆 网络电子书易读器
八零,金庸,古龙,百家,十二,成人,盗墓,明朝,西游,水浒,金瓶,爱情,清朝,大话,侦探,读者,模拟,时代,琼瑶,同居,后宫,年代,街机,校花,黑道,修真,童话,性爱,哈尔,总裁,围城,那些,莫言,囧

----
v1.4 Feb 12 2013 Updated
EN:
i书虫'e'读器 - 在线网络小说可读化 轻松同步最新章节
[MUST INCLUDE] ＋ [GOOD TO INCLUDE]
小说,文库,读书,阅读,排行,必读,连载,经典,下载,名著,热门,文学,电子书,书库,故事,畅销,精选,武侠,玄幻,都市,言情,历史,悬疑,网游,科幻,恐怖,军事,穿越,情色,禁书,儿童,read

CN:
i书虫'e'读器 - 在线网络小说可读化 轻松同步最新章节
金庸,古龙,百家,春晚,诛仙,盗墓,明朝,三国,西游,水浒,金瓶,明朝,清朝,推理,评书,鬼吹,时代,性爱,同居,后宫,汉,秦,战国,校花,黑道,修真,聊斋,四大,美女,总裁,天才,空姐,那些,莫言,囧,

v1.3 Jan 22 2013 Updated
EN:
i书虫'e'读器 - 在线网络小说可读化 轻松同步最新章节
[MUST INCLUDE] ＋ [GOOD TO INCLUDE]
网络,小说,文库,读书,阅读,排行,必读,连载,经典,下载,名著,热门,文学,电子书,书库,故事,畅销,精选,武侠,玄幻,都市,言情,历史,宫斗,网游,科幻,恐怖,收藏,军事,穿越,情色,禁书,评书

CN:
i书虫'e'读器 - 在线网络小说可读化 轻松同步最新章节
金庸,古龙,百家,起点,诛仙,盗墓,明朝,三国,西游,水浒,金瓶梅,明朝,清朝,坏蛋,丰乳,鬼吹,时代,甄嬛,同居,后宫,高手,老公,校花,黑道,修真,家丁,天龙,美女,总裁,天才,空姐,那些,莫言

v1.1 Jan 10 2013 Updated
EN:
i书虫'e'读器 - 在线网络小说可读化 轻松同步最新章节
[MUST INCLUDE] ＋ [GOOD TO INCLUDE]
网络,小说,文库,读书,阅读,排行,必读,连载,经典,下载,名著,热门,文学,电子书,书库,故事,畅销,精选,武侠,玄幻,都市,言情,历史,宫斗,网游,科幻,恐怖,收藏,军事,穿越,情色,禁书,评书

CN:
i书虫'e'读器 - 在线网络小说可读化 轻松同步最新章节
金庸,古龙,百家,起点,诛仙,盗墓,明朝,三国,西游,水浒,金瓶梅,明朝,清朝,坏蛋,丰乳,鬼吹,时代,甄嬛,同居,后宫,高手,老公,校花,黑道,修真,家丁,天龙,美女,总裁,天才,空姐,那些,莫言


v1.0 Nov 25 2012 Updated
EN:
i书虫'e'读器 - 在线网络小说可读化 轻松同步最新章节
[MUST INCLUDE] ＋ [GOOD TO INCLUDE]
网络,小说,文库,读书,阅读,排行,必读,连载,经典,下载,名著,热门,文学,电子书,书库,故事,畅销,精选,武侠,玄幻,都市,言情,历史,宫斗,网游,科幻,恐怖,收藏,军事,穿越,情色,禁书,评书

CN:
i书虫'e'读器 - 在线网络小说可读化 轻松同步最新章节
金庸,古龙,百家,起点,诛仙,盗墓,明朝,三国,西游,水浒,金瓶梅,明朝,武动,乾坤,遮天,凡人,修仙,甄嬛,傲世,将夜,圣王,杀神,校花,校园,修真,神印,斗破,美女,总裁,百炼,空姐,那些,莫言

--------
－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－
v2.3 Feb 2014 Updated
CN:
小说连载阅读 - 追书利器 书迷必备 海量图书 每日更新
--
• 每日追网络小说更新的理想工具 → 一键转码加同步，脱离阅读满是广告小说网页的痛苦！
• 海量免费热门小说各类图书 ＋ 手机优化阅读 ＋ 最新章节同步更新 ＋ 支持离线阅读 ＋ Epub完本下载 ＋ 本地Wifi传书
• 默认大字体 ＋ 柔和背景颜色 → 保护您的视力 
• “Featured in App Store” 苹果商店热门推荐 － 中国大陆, 台湾, 新加坡 (2012年10月－现在)  

－－ 九成以上用户5星好评！ －－
“书全，更新快”，“好，用这个已经看完几本书了“，“挺好的一个看小说利器”，“在网站下的小说。品种齐全啊！支持了！希望以后能越做越好！”，“软件挺给力的！翻页也很方便！就是能改页面设置就好了！”，“真心不错，用起来方便，又没有网页弹屏广告” ...

－－ 倾听用户心声的应用才是好应用 －－
“希望支持本地阅读” － OK, 已支持
“图标太丑，界面不统一” － OK, 新版已重新设计
“增强离线阅读功能，但不能烧流量” － OK, 新版支持自动离线缓存后续章节，并提供省流量模式
“能改页面设置就好了” － OK, 提供4种阅读背景色 ＋ 字体／行间距调节
“希望能繁体阅读” － OK, 已支持
“有些小说搜不到” － 我们正在努力增加更多的小说资源
“有些图片章节无法阅读” － 我们正在努力
“亮度调节也要有” － iOS7以后请用系统弹出的菜单
“广告条很烦人” － 比起大部分阅读站点无数的弹屏广告，我们只能做到让数小时显示一次的广告条尽量不干扰您的阅读。

－－ 注意事项 －－
• 由于使用海外服务器，为避免出现国内用户访问速度过慢，推荐使用Wifi或者LTE阅读。 
• 源网站最新章节有时会以图片的方式提供，由于图片文字的优化自动分页目前技术上难以实现，请点击"网页模式"切换到普通网络浏览器模式进行阅读。我们将努力在未来的版本中改进。 
• 受源小说网站小说文本质量限制，阅读时有时会出现少量乱码，敬请谅解。 

本阅读器(专用网络浏览器)提供类似Safari阅读器的优雅读书体验。通过将互联网或搜索引擎上收集整理而来的在线的免费图书链接，以非传统浏览器的简单而自然的"翻页"阅读方式展现给诸位读者用户。支持内容的实时更新以及网页和阅读器模式一键切换，是每天定时阅读连载小说更新的朋友的理想工具。本服务不涉及数据的复制或者上传。由于数据直接来自互联网，根据网速的不同，内容显示的等待时间约为几秒到数十秒不等。 

＊如果您遇到问题，请直接联系我们(support@iyworks.com)，我们会在2个工作日内尽快回复。考虑到我们无法回复您的评论，请尽量不要在苹果商店评价区提问。非常感谢您的支持！
--
温馨提醒：新版全面支持iOS7 ＋ 新增全本下载阅读功能 ＋ 服务器均衡提速 ＋ 界面优化更多贴心用户选项。为了使您能更舒适的阅读，请尽快升级!
--
金庸,古龙,百家,悬疑,完本,成人,世界,仙侠,三国,西游,水浒,金瓶,明朝,清朝,极品,神仙,事件,时代,大话,官场,后宫,高手,性爱,校花,黑道,修真,人物,青春,暴走,美女,总裁,空姐,完结
Deleted: 鬼吹,诛仙,盗墓,那些

EN:
小说最新章节阅读器 - 百度排行热评小说 最火最热门网络文学
--
Same as CN
--
Same as CN
--
文库,读书,阅读,必读,连载,经典,下载,好看,转码,离线,电子书,书库,四大,畅销,精选,武侠,玄幻,都市,言情,历史,宫斗,网游,科幻,恐怖,收藏,军事,穿越,侦探,情色,禁书,评书,快眼,看书
Deleted：网络,小说,最新,文学,名著
－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－


v2.2 May 13 2013 Updated
CN:
小说最新章节阅读器 - 最新最热门网络图书 每日更新
--
🌟 每天定时阅读连载小说更新的朋友的理想工具 → 一键轻松阅读最新章节〔每小时更新〕，脱离浏览充满广告的网页的痛苦❗ 
🌟 2013蛇年元旦新版：网络图书易读器 - 海量网页图书任您挑选 + 易读化 + 轻松同步最新章节！ 
🌟 默认大字体 ＋ 柔和背景颜色 → 保护您的视力 
🌟 Featured in iTunes: China, Taiwan, Singapore - 2013年2月 

★ 由于使用海外服务器，为避免出现国内用户访问速度过慢，推荐使用wifi或者LTE阅读。 
★ 源网站最新章节有时会以图片的方式提供，由于图片文字的优化自动分页目前技术上难以实现，请点击"网页模式"切换到普通网络浏览器模式进行阅读。我们将努力在未来的版本中改进。 
★ 受源小说网站小说文本质量限制，阅读时有时会出现少量乱码，敬请谅解。 

本阅读器(专用网络浏览器)提供类似Safari阅读器的优雅读书体验。通过将互联网或搜索引擎上收集整理而来的在线的免费图书链接，以非传统浏览器的简单而自然的"翻页"阅读方式展现给诸位读者用户。支持内容的实时更新以及网页和阅读器模式一键切换，是每天定时阅读连载小说更新的朋友的理想工具。本服务不涉及数据的复制或者上传。由于数据直接来自互联网，根据网速的不同，内容显示的等待时间约为几秒到数十秒不等。 

＊如果您遇到问题，请直接联系我们(support@iyworks.com)，我们会在2个工作日内尽快回复。考虑到我们无法回复您的评论，请尽量不要在苹果商店评价区提问。非常感谢您的支持！
--
温馨提醒：3月最新版增加多服务器动态均衡，有效缓解由于近期人气急上升造成网络堵塞的问题。为了使您能更舒适的阅读，请尽快升级!
--
金庸,古龙,百家,悬疑,诛仙,盗墓,明朝,仙侠,西游,水浒,金瓶,明朝,清朝,极品,神仙,鬼吹,女性,时代,大话,官场,后宫,高手,性爱,校花,黑道,修真,人物,青春,美女,总裁,空姐,那些,莫言,囧

EN:
小说每日连载阅读器 - 百度排行热评小说 书迷必备工具
--
Same as CN
--
Same as CN
--
网络,小说,文库,读书,阅读,必读,连载,经典,下载,名著,最新,文学,电子书,书库,四大,畅销,精选,武侠,玄幻,都市,言情,历史,宫斗,网游,科幻,恐怖,收藏,军事,穿越,侦探,情色,禁书,评书

v2.0 Feb 5 2013 Updated
EN:
小说每日连载阅读器 - 百度排行热评小说 书迷必备工具
[MUST INCLUDE] ＋ [GOOD TO INCLUDE]
网络,小说,文库,读书,阅读,必读,连载,经典,下载,名著,最新,文学,电子书,书库,四大,畅销,精选,武侠,玄幻,都市,言情,历史,宫斗,网游,科幻,恐怖,收藏,军事,穿越,侦探,情色,禁书,评书

CN:
小说最新章节阅读器 - 最新最热门网络图书 每日更新
[CLASSIC KEYWORDS] ＋ [BAIDU RANKING]
金庸,古龙,百家,悬疑,诛仙,盗墓,明朝,仙侠,西游,水浒,金瓶,明朝,清朝,极品,神仙,鬼吹,女性,时代,大话,官场,后宫,高手,性爱,校花,黑道,修真,人物,青春,美女,总裁,空姐,那些,莫言,囧


v1.8 Jan 25 2013 Updated
EN:
小说每日连载阅读器 - 百度排行热评小说 书迷必备工具
[MUST INCLUDE] ＋ [GOOD TO INCLUDE]
网络,小说,文库,读书,阅读,必读,连载,经典,下载,名著,最新,文学,电子书,书库,四大,畅销,精选,武侠,玄幻,都市,言情,历史,宫斗,网游,科幻,恐怖,收藏,军事,穿越,侦探,情色,禁书,评书

CN:
小说最新章节阅读器 - 最新最热门网络图书 每日更新
[CLASSIC KEYWORDS] ＋ [BAIDU RANKING]
金庸,古龙,百家,起点,诛仙,盗墓,明朝,三国,西游,水浒,金瓶梅,明朝,清朝,极品,神仙,鬼吹,时代,甄嬛,同居,后宫,高手,老公,校花,黑道,修真,家丁,天龙,美女,总裁,天才,空姐,那些,莫言


v1.5 Dec 14 2012 Updated
EN:
小说每日连载阅读器 - 百度排行必读小说 书迷必备工具
[MUST INCLUDE] ＋ [GOOD TO INCLUDE]
网络,小说,文库,读书,阅读,排行,必读,连载,经典,下载,名著,最新,文学,电子书,书库,四大,畅销,精选,武侠,玄幻,都市,言情,历史,宫斗,网游,科幻,恐怖,收藏,军事,穿越,情色,禁书,评书

CN:
小说最新章节阅读器 - 精选最热门网络小说 每日更新
[CLASSIC KEYWORDS] ＋ [BAIDU RANKING]
金庸,古龙,百家,起点,诛仙,盗墓,明朝,三国,西游,水浒,金瓶梅,明朝,武动,乾坤,遮天,凡人,修仙,甄嬛,傲世,将夜,圣王,杀神,校花,校园,修真,神印,斗破,美女,总裁,百炼,空姐,那些,莫言

v1.3 Nov 24 2012 Updated
EN:
小说每日连载阅读器 - 百度排行必读小说 书迷必备工具
[MUST INCLUDE] ＋ [GOOD TO INCLUDE]
网络,小说,文库,读书,阅读,排行,必读,连载,经典,下载,名著,最新,文学,电子书,书库,四大,畅销,精选,武侠,玄幻,都市,言情,历史,宫斗,网游,科幻,恐怖,收藏,军事,穿越,情色,禁书,评书

CN:
小说最新章节阅读器 - 精选最热门网络小说 每日更新
[CLASSIC KEYWORDS] ＋ [BAIDU RANKING]
金庸,古龙,百家,起点,诛仙,盗墓,明朝,三国,西游,水浒,金瓶梅,明朝,武动,乾坤,遮天,凡人,修仙,甄嬛,傲世,将夜,圣王,杀神,校花,校园,修真,神印,斗破,美女,总裁,百炼,空姐,那些,莫言

v1.2
排行, 人气, 武侠, 玄幻, 都市, 言情, 历史, 军事, 笑话, 科幻, 诛仙, 盗墓, 古龙, 起点, 金瓶梅, 空姐, 官场, 穿越, 微博, 明朝, 高手, 修真, 后宫, 全本, 四大, 书库, 三国, 红楼, 热门, 校花, 百家, 海外, 鬼吹灯,


txt, top, rank, wuxia, weibo, navi, 论坛, san, 读书, 经典, 文库, 书库, 官场, 清, 百度, 文学, 世界, 推荐, 电子书, 免费, 精选, 中文, 遮天, 天下, 神话, 皇帝, 情色, 禁书,

v1.3
排行,人气,武侠,玄幻,都市,言情,历史,军事,笑话,科幻,诛仙,盗墓,古龙,起点,金瓶梅,空姐,官场,穿越,微博,明朝,高手,修仙,后宫,全本,四大,书库,三国,红楼,热门,校花,百家,特种,鬼吹灯

家丁,笔记,rank,黑道,傲世,甄嬛,武动,乾坤,读书,经典,文库,太监,官场,凡人,百度,文学,世界,推荐,电子书,免费,精选,中文,遮天,天下,神话,皇帝,情色,禁书,将夜,圣王,官术,神,武林

--------
v1.8 Mar 24 2013 renewed 

魔幻修仙小说-连载阅读 每日更新
EN:
网络,书库,读书,看书,排行,热门,精选,推荐,必读,成人,下载,名著,限免,文学,电子,四大,武侠,玄幻,武林,仙侠,仙剑,江湖,修真,网游,神话,穿越,禁书,最新,章节,情色,都市,书迷,幻想

CN:
金庸,古龙,百家,讲坛,诛仙,盗墓,明朝,三国,西游,水浒,金瓶梅,明朝,清朝,宋朝,黑道,高手,在线,皇帝,快眼,英雄,校花,校园,古代,青春,风云,美女,总裁,故事,空姐,那些,剑侠,神仙

v1.5 Nov 23 2012 Updated
EN:
凡人修仙传 - 精选最热门网络小说 每日更新
网络,书库,读书,看书,排行,精选,必读,成人,下载,名著,限免,文学,电子,四大,武侠,玄幻,忘语,qq,san,仙侠,仙剑,江湖,修真,网游,fan,ren,穿越,情色,禁书,评书,鹿鼎,全本
CN:
凡人修仙传 - 小说连载阅读 最新章节每日更新
金庸,古龙,百家,起点,诛仙,盗墓,明朝,三国,西游,水浒,金瓶梅,明朝,武动,乾坤,遮天,高手,在线,甄嬛,傲世,将夜,圣王,杀神,校花,校园,猫扑,神印,斗破,美女,总裁,百炼,空姐,那些,书迷
－－－－－－
v1.2 (Oct 8 2012 done)
主：
排行,人气,武侠,玄幻,都市,言情,历史,军事,笑话,科幻,诛仙,盗墓,古龙,金庸,起点,金瓶梅,空姐,仙侠,穿越,微博,明朝,高手,修真,后宫,全本,论坛,网游,三国,红楼,美女,热门,校花,百家

En:
fan,ren,xian,wuxia,sina,weibo,qq,pps,读书,经典,文库,书库,官场,艳遇,情,色,清,百度,文学,禁书,世界,推荐,电子书,免费,精选,舞动,遮天,四大,天下,神

v1.1
排行, 人气, 武侠, 玄幻, 都市, 言情, 历史, 军事, 笑话, 科幻, 诛仙, 盗墓, 古龙, 金庸, 起点, 榕树, 猫扑, 文学, 留园, 新浪, 微博, 百度, 搜狐, 电子书, 限免, 全本, 论坛, 在线, 三国, 红楼, 书库, 阅读
wuxia, mop, sina, weibo, san, qing, qidian, baidu, joke, map, martial, mao, 6park, qq, tengxun, thunder, mule, love,

------
v2.0 Nov 19 2014

CN:
三国演义 三国志 - 书迷必备 阅读利器 海量图书 每日更新
KEYWORD: 
金庸,古龙,百家,仙侠,读者,明朝,红楼,西游,水浒,金瓶,明朝,聊斋,黑道,赵云,英雄,修仙,成人,大话,连环,隋唐,易中,赤壁,曹操,诸葛,孔明,战国,天下,全集,风流,光荣,汉,吴,魏,蜀,皇帝

EN:
三国演义 三国志 - 经典必读 网络文学 热门小说阅读
KEYWORD:
文库,完结,排行,精选,追书,关羽,暴走,听书,连载,古典,离线,名著,最新,文学,san,guo,四大,话说,武侠,玄幻,都市,言情,历史,宫斗,网游,科幻,恐怖,收藏,军事,穿越,情色,禁书,评书

v1.7 Feb 24 2014

EN：
三国演义 三国志 - 经典必读 海量书库 下载阅读
网络,小说,文库,关羽,完结,排行,精选,追书,连载,古典,离线,名著,最新,文学,san,手机,四大,话说,武侠,玄幻,都市,言情,历史,宫斗,网游,科幻,恐怖,收藏,军事,穿越,情色,禁书,评书

CN：
三国演义 三国志 - 在线书库 海量图书 读书利器
金庸,古龙,百家,仙侠,读者,明朝,红楼,西游,水浒,金瓶,明朝,聊斋,黑道,赵云,英雄,修仙,成人,大话,连环,隋唐,易中,赤壁,曹操,诸葛,孔明,战国,天下,全集,风流,光荣,汉,吴,魏,蜀,杀

v1.5 Feb 5 2013
EN:
三国演义 三国志 - 网络电子图书易读器
网络,小说,文库,读书,阅读,排行,精选,必读,连载,经典,下载,名著,最新,文学,san,书库,四大,话说,武侠,玄幻,都市,言情,历史,宫斗,网游,科幻,恐怖,收藏,军事,穿越,情色,禁书,评书

CN:
三国演义 三国志 - 网络电子图书易读器
金庸,古龙,百家,仙侠,读者,明朝,红楼,西游,水浒,金瓶,明朝,聊斋,黑道,赵云,英雄,修仙,成人,大话,连环,隋唐,易中,古典,曹操,诸葛,孔明,战国,天下,全集,风流,光荣,汉,吴,魏,蜀,杀

v1.4
EN:
三国演义 三国志 三国地图 - 免费电子图书'e'读器
网络,小说,文库,读书,阅读,排行,精选,必读,连载,经典,下载,名著,最新,文学,电子书,书库,四大,话说,武侠,玄幻,都市,言情,历史,宫斗,网游,科幻,恐怖,收藏,军事,穿越,情色,禁书,评书

CN:
三国演义 三国志 三国地图 - 免费电子图书'e'读器
金庸,古龙,百家,起点,繁体,盗墓,明朝,三国,西游,水浒,金瓶,明朝,武动,唐门,赵云,凡人,修仙,甄嬛,大话,连环,风云,大秦,古典,曹操,诸葛,孔明,天龙,天下,san,全本,聊斋,光荣,帝国

v1.3
EN:
三国演义 三国志 三国地图 - 天一精品图书, 在线连载小说阅读
网络,小说,文库,读书,阅读,排行,精选,必读,连载,经典,下载,名著,最新,文学,电子书,书库,四大,话说,武侠,玄幻,都市,言情,历史,宫斗,网游,科幻,恐怖,收藏,军事,穿越,情色,禁书,评书

CN:
三国演义 三国志 三国地图 - 天一精品图书, 在线连载小说阅读
金庸,古龙,百家,起点,诛仙,盗墓,明朝,三国,西游,水浒,金瓶,明朝,武动,乾坤,遮天,凡人,修仙,甄嬛,傲世,将夜,圣王,热门,古典,曹操,诸葛,孔明,攻略,san,全本,全集,光荣,koei

v1.2
EN:
Romance of the Three Kingdoms - Sanguo Book Collections

empire,sanguo,king,war,話說,天下,san,cao,china,history,read,txt,free,book,master,koei,map,romance,novel

CN:
三国演义 三国志 三国地图 - 天一精品图书, 在线连载小说阅读

三国,san,名著,西游,水浒,红楼梦,光荣,koei,四大,电子书,小说,攻略,天一,书库,曹操,诸葛,孔明,免费,古典,文学,热门,云端,历史,传,原版,完整版,全本,全集,大全,读书,有声,

------
红楼梦
V1.8 Mar 19 2014
EN:
红楼梦脂批本 - 古本珍藏版 书迷必备 海量书库 下载阅读
网络,小说,文库,读书,追书,排行,离线,连载,经典,更新,名著,最新,文学,epub,全本,四大,性爱,凡人,武侠,玄幻,都市,言情,历史,宫斗,宝典,科幻,恐怖,修仙,军事,穿越,情色,禁书,评书

CN:
古本红楼梦 - 古典文学必读 免费在线图书阅读
金陵,十二,国学,红学,诗词,清朝,皇帝,疯狂,曹雪,百家,金瓶,三国,西游,水浒,校花,石头,成人,有声,莽荒,西门,明朝,完本,后宫,美女,聊斋,肉蒲,莫言,小姐,演义,风流,百度,黑道,传说


V1.5 Feb 6 2013
EN:
网络,小说,文库,读书,阅读,排行,必读,连载,经典,下载,名著,最新,文学,电子书,书库,四大,畅销,精选,武侠,玄幻,都市,言情,历史,宫斗,网游,科幻,恐怖,收藏,军事,穿越,情色,禁书,评书

CN:
金陵,十二,皇帝,性爱,西厢,三国,西游,水浒,脂批,曹雪,百家,校花,石头,成人,刘心,清朝,隋唐,国学,红学,西门,明朝,完整,后宫,美女,古典,聊斋,肉蒲,莫言,女性,演义,风流,诗词,康熙,辞

V1.4 Jan 25 2013

EN:
网络,小说,文库,读书,阅读,排行,必读,连载,经典,下载,名著,最新,文学,电子书,书库,四大,畅销,精选,武侠,玄幻,都市,言情,历史,宫斗,网游,科幻,恐怖,收藏,军事,穿越,情色,禁书,评书

CN:
红楼,金陵,十二钗,皇帝,性爱,西厢,三国,西游,水浒,脂批,曹雪芹,百家,校花,石头,情色,刘心武,清朝,房中术,周汝昌,红学,西门,明朝,完整版,后宫,美女,武侠,古本,聊斋,肉蒲团,莫言,演义


v1.3 Nov 18 2012
红楼梦 金瓶梅 珍藏版 古典必读
红楼,金陵,十二钗,皇帝,四大,名著,禁书,西游,水浒,脂批,曹雪芹,百家,校花,小说,石头,情色,书库,清朝,免费,历史,穿越,热门,明朝,西门,后宫,美女,全本,武侠,古本,读书,三国,凡人,言情,黑道

红楼梦 金瓶梅 - Comparative Reader for Chinese Literature
hong,jinp,redo,甄嬛,诛仙,鹿鼎,金庸,房中,御女,特种,黑道,武动,天下,宝玉,黛玉,官场,百度,舞动,空姐,刘心武,评书,遮天,修仙,肉蒲,奇书,修真,起点,华人,皇帝,电子书,经典

v1.0
红楼梦比较阅读 - 中国古典文学红学研究
红楼,金陵,十二钗,脂砚,四大,名著,禁书,西游,水浒,脂批,曹雪芹,百家,校花,小说,石头记,情色,书库,清朝,免费,历史,穿越,热门,明朝,西门,成人,美女,全本,讲坛,古本,读书,三国,凡人

红楼,金陵,十二,钗,脂砚斋,四大,名著,金瓶,西游,水浒,脂批,曹雪芹,百家,电子,小说,石头记,情色,书库,清朝,免费,历史,穿越,热门,明朝,爱,成人,美女,全本,讲坛,古本,读书,三国

redology,chamber,novel,qing,宝玉,黛玉,hong,lou,txt,stone,dream,空姐,禁书,经典,评书,凡人,修仙,肉蒲团,武侠,盗墓,悟空,华人,后宫,言情

----
v1.1 Nov 24 2012
EN:
财经博客阅读器 - 资深专家名星博客 即时更新
网络,博客,文库,读书,阅读,排行,精选,必读,连载,经典,下载,名著,最新,凡人,三国,文学,rank,武侠,玄幻,都市,言情,历史,宫斗,reader,blog,博彩,rss,情色,禁书,小说
CN:
财经微博阅读器 - 专家博客评论 即时更新
和讯,微博,博文,经济,投资,评论,股市,外汇,房产,金融,时报,谢国忠,何志成,郎咸平,叶檀,银行,在线,新闻,热点,论坛,专栏,阅读,新浪,人人,大众,点评,赚钱,秘诀,图片,那些,时代,百家,

----
v1.4
EN: (CN news)
News⑤ - 海外热点，时政要闻，休闲娱乐一目了然
网络,小说,文库,读书,阅读,排行,连载,经典,下载,最新,文学,留园,书库,四大,精选,武侠,玄幻,都市,新闻,图片,情色,禁书,携帯,投資,天気,総合,価格,転職,楽天,株価,掲示,マーケット

JP: (JP news)
ニュース⑤ - 忙しい朝の情報ツール
ニューズ,新聞,記事,報道,無料,人気,事件,為替,FX,株,経済,ビジネス,速報,毎日,海外,国際,最新,話題,証券,不動,NHK,注目,マネー,まとめ,日本,電子,市場,放送,新着,リーダ,金融

CN: (CN news)
新闻⑤ - 轻松知晓热点新闻
国际,实时,话题,焦点,热门,百家,人物,市场,阅读,财经,股票,金融,外汇,华人,微博,求职,经济,排名,百度,代理,博客,娱乐,明星,美女,生活,军事,八卦,金瓶,股票,行情,淘宝,隋唐,十二



v1.4
EN:
News⑤ - World Top News All in One
rss,hot,rank,feed,bloom,econ,朝日,日経,WSJ,ロイター,情報,ツール,メディア,まとめ,市況,総合,青空文庫,掲示,ブログ,写真,主要,転職,為替,FX,株,金融,ft

JP:
ニュース⑤ - 忙しい朝の情報ツール
ニューズ,新聞,記事,報道,無料,人気,フログ,読売,経済,ランキング,速報,毎日,海外,国際,最新,話題,トピックス,NHK,最新,注目,マネー,まとめ,日本,電子版,ネタ,放送,新着,リーダー,2

CN:
新闻⑤ - 海外热点，时政要闻，休闲娱乐等一目了然
国际,实时,话题,焦点,热搜,关键,人物,市场,阅读,财经,股票,金融,排行,华人,微博,凡人,经济,下载,最新,排名,百度,代理,博客,娱乐,明星,美女,留园,小说,生活,军事,八卦,三国,新浪


V1.3
EN:
News⑤ - All you need in just 5 mins!
rss, hot, ranking, feed, blog, weibo, maga, sina, time, ft, bbc, paper, navi, ナビ, cctv, akb, 嵐, マガジン, smap, 资讯, 天下, 美女, 48,

JP:
ニュース⑤ - ロイター、BBG、WSJ、日経、朝日など
ニューズ, 新聞, 記事, 報道, 無料, 人気, フログ, 読売, 経済, ランキング, 速報, 毎日, 海外, 国際, 最新, 話題, トピックス, NHK, 最新, 注目, マネー, まとめ, 日本, 電子版, ネタ, 放送, 新着, リーダー, 2,
CN:
新闻⑤ - 海外热点，国内综合，FT中文等各类新闻一目了然！
国际, 实时, 话题, 焦点, 热搜, 关键, 人物, 读者, 市场, 阅读, 财经, 股票, 金融, 排行, 华人, 微博, 世界, 经济, 关注, 最新, 排名, 百度, 代理, 博客, 娱乐, 明星, 美女, 三级, 门, 生活, 军事, 八卦, 房产, 新浪,

V1.2

JP:
ニューズ,新聞,記事,報道,無料,人気,フログ,読売,経済,ランキング,速報,毎日,海外,国際,最新,話題,トピックス,NHK,最新,注目,マネー,まとめ,日本,電子版,ネタ,放送,新着,リーダー,2

EN:
rss,hot,ranking,feed,blog,weibo,maga,sina,time,ft,bbc,paper,xinwen,cctv,akb,嵐,マガジン,smap,资讯,天下,美女,48

CN:
国际,实时,话题,焦点,热搜,关键,人物,读者,市场,阅读,财经,股票,金融,排行,华人,微博,世界,经济,关注,最新,排名,百度,代理,博客,娱乐,游戏,美女,三级,门,生活,军事,八卦,房产,新浪

----
v1.1
EN:
Improve Your Reading Skill with Latest News
read,ETS,MBA,CFA,rss,hot,wiki,feed,ft,bbc,reuter,NHK,bloom,対策,実践,トーイック,トフル,理解,速度,注目,テスト,800,感覚,無料,単語

JP:
ニュースで磨く英文読解力！
TOEIC,TOEFL,英語,上達,最新,ニューズ,新聞,記事,報道,経済,政治,速報,海外,国際,話題,留学,マネー,専門用語,電子版,リーダー,翻訳,付き,訳文,勉強,試験,おすすめ,英会話,英検

----

v2.0
EN:
Ape II Man - Hardest Space Shooting Game
monkey,speed,plane,jet,ship,war,fight,metal,crazy,tank,men,gun,storm,super,mario,bomb,bug,san,disney

CN:
是男人,坚持,系列,变态,大战,太空,经典,免费,猿人,动作,女人,30秒,星球,好玩,休闲,超级,疯狂,空战,暴雪,射击,网游,成人,凡人,模拟,金刚,热门,笑话,大学,苹果,游戏,三国,玛丽,飞车

JP：
男,女,人,さる,戦争,goo,bio,速度,極,難,忍者,シューティング,進化,飛行機,bullet,free,fighter,fun,game,geek,gorilla,King,Kong

v1.8
EN:
Ape II Man - Hardest Space Shooting Game
monkey,speed,plane,jet,ship,war,fight,metal,crazy,tank,men,gun,app,storm,super,mario,bomb,bug,flight

CN:
是男人,坚持,系列,变态,大战,太空,经典,免费,猿人,动作,女人,30秒,星球,好玩,推荐,超级,疯狂,空战,风暴,射击,网游,成人,超强,模拟,金刚,热门,最酷

JP：
男,女,人,さる,戦争,goo,bio,速度,極,難,忍者,シューティング,進化,飛行機,bullet,free,fighter,fun,game,geek,gorilla,King,Kong

v1.7
boy, boyz, men, metal, crazy, angry, rage, speed, what, bird, run, temp, storm, go, ninja, fruit, where, what, water,


APP Rater
------------------------------------------------------------------------------------------
// from stupidness:
Rate 5* for us?
Great! You have cleared 25 stages. You seems to like this app. Would you like to rate 5* for us?

------------------------------------------------------------------------------------------
<Codes Reusable>
------------------------------------------------------------------------------------------
[[[NSNotificationCenter]]]
Set notice { //normall in the ViewDidLoad Method
    [[NSNotificationCenter defaultCenter] postNotificationName:[NSString stringWithFormat:@"%d",kGetAllFromServerStepFinal] object:self];
}

/// delegate method
- (void) receiveServerRequestCompleteNotification:(NSNotification *) notification
{
    if ([[notification name] isEqualToString:[NSString stringWithFormat:@"%d",kGetAllFromServerStepFinal]]) {
        [self.tableView reloadData];
    } 
    else {
        NSLog(@"unknown type of notification!");
    }
}

Unload View{
    [[NSNotificationCenter defaultCenter] removeObserver:self name:[NSString stringWithFormat:@"%d",kGetAllFromServerStepFinal] object:nil];
}


[[[Activity Indicator View]]]   
if (self.activityIndicator)
            [self.activityIndicator stopAnimating];
self.activityIndicator = [[UIActivityIndicatorView alloc] initWithActivityIndicatorStyle:UIActivityIndicatorViewStyleGray];

self.activityIndicator.hidesWhenStopped = YES;

self.activityIndicator.autoresizingMask = (UIViewAutoresizingFlexibleLeftMargin | UIViewAutoresizingFlexibleRightMargin | UIViewAutoresizingFlexibleTopMargin | UIViewAutoresizingFlexibleBottomMargin);

//self.activityIndicator.center = self.view.center;
self.activityIndicator.center = CGPointMake(self.view.bounds.size.width / 2.0f, self.view.bounds.size.height / 2.0f);

[self.view addSubview:self.activityIndicator];
[self.activityIndicator startAnimating];


[[[Get Time String]]]
NSDateFormatter *format = [[NSDateFormatter alloc] init];
[format setDateFormat:@"HH:mm:ss"];
NSDate *now = [[NSDate alloc] init];
NSString *dateString = [format stringFromDate:now];

[[Time Interval]]
NSTimeInterval lastTime;

if(CFAbsoluteTimeGetCurrent() > lastTime + kMinEraseInterval) {
    [erasingSound play];
    lastTime = CFAbsoluteTimeGetCurrent();
}


[[[BackGround Thread]]]
@property (nonatomic, strong) UIBackgroundTaskIdentifier bgTask;
Method Start {

UIApplication *app = [UIApplication sharedApplication];
    
    bgTask = [app beginBackgroundTaskWithExpirationHandler:^{ 
        [app endBackgroundTask:bgTask]; 
        bgTask = UIBackgroundTaskInvalid;
    }];
/// your action here, e.g. save, upload, possible to call timer to repeat (with Required background modes->App registers for location updates" added in the p-list)

/// process will finish in 600 sec (10 mins)
}

Other method {
//end background thread
    UIApplication *app = [UIApplication sharedApplication];
    if (bgTask != UIBackgroundTaskInvalid) {
        [app endBackgroundTask:bgTask];
        bgTask = UIBackgroundTaskInvalid;
    }
}

[[[NSTimer]]]
// start
self.repeatingTimerBackground = [NSTimer scheduledTimerWithTimeInterval:kMaxBackGroundThreadRunningPeriod target:self selector:@selector(timerFireMethod:)  userInfo:nil repeats:NO];

// callback method
- (void)timerFireMethod:(NSTimer*)theTimer {
// do sth here
}

// stop
[self.repeatingTimerBackground invalidate];
self.repeatingTimerBackground = nil;


[[[UIAlertView]]]
UIAlertView *alert = [[UIAlertView alloc] initWithTitle: @"エラー" message: @"更新できません。後ほどもう一度お試しください。" 
                                                       delegate: nil cancelButtonTitle:@"OK" otherButtonTitles:nil];
[alert show];                               

[[segue]]
//The prepareForSegue method is invoked whenever a segue is about to take place. 
//If you were to make a segue back from the Cancel button to the Players screen, for example, 
//then that wouldn’t close the Add Player screen and return to Players, but it creates 
//a new instance of the Players screen. You’ve started an infinite cycle that only ends when the app runs out of memory.
// delegate is a better method
- (void)prepareForSegue:(UIStoryboardSegue *)segue sender:(id)sender
{
	if ([segue.identifier isEqualToString:@"AddConnect"])
	{
		UINavigationController *navigationController = segue.destinationViewController;
		ConnectDetailViewController *connectDetailViewController = [[navigationController viewControllers] 
         objectAtIndex:0];
		connectDetailViewController.delegate = self; //set delegate
        
	}
}

[[SuperView]]
//You can iterate through the button's superview hierarchy until you find a UITableViewCell,
//then call - (NSIndexPath *)indexPathForCell:(UITableViewCell *)cell on the UITableView.
for (UIView *parent = [button superview]; parent != nil; parent = [parent superview]) {
        if ([parent isKindOfClass: [UITableViewCell class]]) {
            UITableViewCell *cell = (UITableViewCell *) parent;               
            NSIndexPath *indexPath = [self.tableView indexPathForCell: cell];
            
            // now use the index path
            NSLog(@"indexPath: %d", indexPath.row);
            break; // for
        }
    }
	

[[UIImageView+WebCache]]
Just #import the UIImageView+WebCache.h header, and call the setImageWithURL:placeholderImage:
method from the tableView:cellForRowAtIndexPath: UITableViewDataSource method. Everything will be
handled for you, from async downloads to caching management.

// Here we use the new provided setImageWithURL: method to load the web image
        [cell.imageView setImageWithURL:[NSURL URLWithString:@"http://www.domain.com/path/to/image.jpg"]
                       placeholderImage:[UIImage imageNamed:@"placeholder.png"]];

[[RoundCorner ImageView]]
#import <QuartzCore/QuartzCore.h>
appIconImage.image = [UIImage imageWithContentsOfFile:@"image.png"]; 
appIconImage.layer.masksToBounds = YES;
appIconImage.layer.cornerRadius = 10.0;
appIconImage.layer.borderWidth = 1.0;
appIconImage.layer.borderColor = [[UIColor grayColor] CGColor];

[[ImageView Resize]]
CGRect cropRect = CGRectMake(0.0, 0.0, 90, 90.0);
CGImageRef croppedImage = CGImageCreateWithImageInRect([resizedImage CGImage], cropRect);
UIImageView *myImageView = [[UIImageView alloc] initWithFrame:cropRect];
[myImageView setImage:[UIImage imageWithCGImage:croppedImage]]; 

-(UIImage *)resizeImage:(UIImage *)image toSize:(CGSize)size 
{
    float width = size.width;
    float height = size.height;
    
    UIGraphicsBeginImageContext(size);
    CGRect rect = CGRectMake(0, 0, width, height);
    float widthRatio = image.size.width / width;
    float heightRatio = image.size.height / height; 
    //keep the aspect ratio
    float divisor = widthRatio > heightRatio ? widthRatio : heightRatio;
    
    width = image.size.width / divisor; 
    height = image.size.height / divisor;
    rect.size.width  = width;
    rect.size.height = height;
    if(height < width) rect.origin.y = height / 3;
    [image drawInRect: rect];
    UIImage *smallImage = UIGraphicsGetImageFromCurrentImageContext();
    UIGraphicsEndImageContext();   
    return smallImage;
}


[[shared Record]]
in .h file
#import "AppDelegateProtocol.h"
#import "IYRecord.h"
@property (strong, nonatomic) IYRecord *sharedRecord;
in .m file
- (IYRecord*) mIYRecord;
{
	id<AppDelegateProtocol> theDelegate = (id<AppDelegateProtocol>) [UIApplication sharedApplication].delegate;
	IYRecord* mIYRecord;
	mIYRecord = (IYRecord*) theDelegate.mIYRecord;
	return mIYRecord;
}

//use in code
self.sharedRecord = [self mIYRecord];
[self.sharedRecord <Func>];

[[GeoRecorder]]
in .h
#import <CoreLocation/CoreLocation.h>
Add <CLLocationManagerDelegate>

@property (nonatomic, strong) CLLocationManager *locationManager;
@property (nonatomic) CLLocationCoordinate2D currentUserCoordinate;
@property (nonatomic, strong) CLGeocoder *reverseGeo;
@property (nonatomic, strong) NSDictionary *area_dic;
@property (nonatomic, strong) NSString *locationString;

- (void)startUpdatingCurrentLocation;
- (void)stopUpdatingCurrentLocation;
-(void)performCoordinateGeocode: (CLLocation *)location;

in .m
#pragma mark - CLLocationManagerDelegate
- (void)startUpdatingCurrentLocation
{
    // if location services are restricted do nothing
    if ([CLLocationManager authorizationStatus] == kCLAuthorizationStatusDenied || 
        [CLLocationManager authorizationStatus] == kCLAuthorizationStatusRestricted )
    {
        return;
    }
    
    // if locationManager does not currently exist, create it
    if (!locationManager)
    {
        locationManager = [[CLLocationManager alloc] init];
        [locationManager setDelegate:self];
        locationManager.distanceFilter = 10.0f; // we don't need to be any more accurate than 10m
        locationManager.purpose = @"This may be used to obtain your reverse geocoded address";
    }
    
    [locationManager startUpdatingLocation];
}

- (void)stopUpdatingCurrentLocation
{
    [locationManager stopUpdatingLocation];
}


- (void)locationManager:(CLLocationManager *)manager didUpdateToLocation:(CLLocation *)newLocation  fromLocation:(CLLocation *)oldLocation
{
    NSLog(@"locaiton updated");
    // Work around a bug in MapKit where user location is not initially zoomed to.
	if (fabs([newLocation.timestamp timeIntervalSinceDate:[NSDate date]]) > 30)
    {
        return;
    }
    self.currentUserCoordinate = [newLocation coordinate];
    NSLog(@"location: %f, %f", currentUserCoordinate.longitude, currentUserCoordinate.latitude);
    
    //self.locationString = [NSString stringWithFormat:@"location: %f, %f", newLocation.coordinate.latitude, newLocation.coordinate.longitude];
    [self performCoordinateGeocode:newLocation];
    [self stopUpdatingCurrentLocation];
}

- (void)locationManager:(CLLocationManager *)manager didFailWithError:(NSError *)error
{
    // stop updating
    [self stopUpdatingCurrentLocation];
    // since we got an error, set selected location to invalid location
    currentUserCoordinate = kCLLocationCoordinate2DInvalid;
    
    // show the error alert
    UIAlertView *alert = [[UIAlertView alloc] init];
    alert.title = @"現在地情報更新できませんでした。";
    alert.message = [error localizedDescription];
    [alert addButtonWithTitle:@"OK"];
    [alert show];
}

-(void)performCoordinateGeocode: (CLLocation *)location
{
    CLGeocoder *geocoder = [[CLGeocoder alloc] init];
    //CLLocationCoordinate2D coord = currentUserCoordinate;
    
    [geocoder reverseGeocodeLocation:location completionHandler:^(NSArray *placemarks, NSError *error) {
        NSLog(@"reverseGeocodeLocation:completionHandler: Completion Handler called!");
        if (error){
            NSLog(@"Geocode failed with error: %@", error);
            //[self displayError:error];
            return;
        }
        NSLog(@"Received placemarks: %@", placemarks);
        for (CLPlacemark *placemark in placemarks) {
            self.area_dic = [placemark addressDictionary];
            NSArray *array = [area_dic objectForKey:@"FormattedAddressLines"];
            locationString = [array objectAtIndex:0];
        }
        //[self displayPlacemarks:placemarks];
        [[NSNotificationCenter defaultCenter] postNotificationName:[NSString stringWithFormat:@"%d",kLocationUpdateCompletd] object:self];
        
        NSLog(@"Location String: %@", locationString);
        return;
    }];
}


[[localize string]]
NSLocalizedString(@"UpdateQuestionTitleKey", nil) 

[[Progress Bar]]
.h
#import "MBProgressHUD.h"
@property (strong, nonatomic) MBProgressHUD *hud;

.m
in some method (e.g. Viewdidload)
self.hud = [MBProgressHUD showHUDAddedTo:self.navigationController.view animated:YES];
self.hud.labelText = @"読み込み中...";
[self performSelector:@selector(timeout:) withObject:nil afterDelay:10.0];


in some method when loading is done, call dismissHuD
some method {
    [NSObject cancelPreviousPerformRequestsWithTarget:self];
    [MBProgressHUD hideHUDForView:self.navigationController.view animated:YES];
}
- (void)dismissHUD:(id)arg {
    
    [MBProgressHUD hideHUDForView:self.navigationController.view animated:YES];
    self.hud = nil;
    
}

- (void)timeout:(id)arg {
    
    self.hud.labelText = @"Timeout!";
    self.hud.detailsLabelText = @"Please try again later.";
    self.hud.customView = [[UIImageView alloc] initWithImage:[UIImage imageNamed:@"default_90.png"]];
	self.hud.mode = MBProgressHUDModeCustomView;
    [self performSelector:@selector(dismissHUD:) withObject:nil afterDelay:3.0];
    
}

[[KeyBoard Type]]
typedef enum {
    UIKeyboardTypeDefault,                // Default type for the current input method.
    UIKeyboardTypeASCIICapable,           // Displays a keyboard which can enter ASCII characters, non-ASCII keyboards remain active
    UIKeyboardTypeNumbersAndPunctuation,  // Numbers and assorted punctuation.
    UIKeyboardTypeURL,                    // A type optimized for URL entry (shows . / .com prominently).
    UIKeyboardTypeNumberPad,              // A number pad (0-9). Suitable for PIN entry.
    UIKeyboardTypePhonePad,               // A phone pad (1-9, *, 0, #, with letters under the numbers).
    UIKeyboardTypeNamePhonePad,           // A type optimized for entering a person's name or phone number.
    UIKeyboardTypeEmailAddress,           // A type optimized for multiple email address entry (shows space @ . prominently).

    UIKeyboardTypeAlphabet = UIKeyboardTypeASCIICapable, // Deprecated

} UIKeyboardType;
if(user is prompted for numeric input only)
    [textField setKeyboardType:UIKeyboardTypeNumberPad];

if(user is prompted for alphanumeric input)
[textField setKeyboardType:UIKeyboardTypeDefault];

[[Scroll TextFiled to avoid keyboard]]
-(void) textFieldDidBeginEditing:(UITextField *)textField {
    // resize the UITableView to fit above the keyboard
    
    self.tableView.frame = CGRectMake(0.0,0,320.0,200); //half of the height is enough
    //scroll to the row you want to input text
    [self.tableView scrollToRowAtIndexPath:[NSIndexPath indexPathForRow:1 inSection:0] atScrollPosition:UITableViewScrollPositionMiddle animated:YES];
}    
    
[[Icon Setting]]
In the support file plist, add: 
Icon already includes gloss effects=YES


[[Add margin at the bottom of the UITextField]]
//textview will move when there is a \n newline
- (BOOL)textView:(UITextView *)textView shouldChangeTextInRange:(NSRange)range 
 replacementText:(NSString *)text
{
    // Any new character added is passed in as the "text" parameter
    if ([text isEqualToString:@"\n"]) {
        // Be sure to test for equality using the "isEqualToString" message
        // Return FALSE so that the final '\n' character doesn't get added
        
        thisTextView.contentInset = UIEdgeInsetsMake(0, 0, 20, 0);
        return TRUE;
    }
    // For any other character return TRUE so that the text gets added to the view
    return TRUE;
}

[[Internet Connection Check]]
Reachability *reach = [Reachability reachabilityForInternetConnection];	
NetworkStatus netStatus = [reach currentReachabilityStatus];    
if (netStatus == NotReachable) {        
    UIAlertView *alert = [[UIAlertView alloc] initWithTitle: nil message:NSLocalizedString(@"NoInternetConnectionKey", nil) delegate: nil cancelButtonTitle:NSLocalizedString(@"OK", nil) otherButtonTitles:nil];
    [alert show];
    return;     
}


[[check if it is iphone]]
#define IS_IPHONE   ([[UIDevice currentDevice] userInterfaceIdiom] == UIUserInterfaceIdiomPhone)
    
[[delegate for callback in one vc from the other vc]]
in 1st vc:
.h
@class NameViewController;

@protocol NameViewControllerDelegate <NSObject>
- (void)nameViewControllerDidBack:(NameViewController *)controller;
//- (void)nameViewControllerDidNext:(NameViewController *)controller;
@end


@interface NameViewController : UITableViewController 
...
@property (nonatomic, weak) id <NameViewControllerDelegate> delegate;

.m    
@synthesize delegate;
- (IBAction)back:(id)sender {
            
    [self.delegate nameViewControllerDidBack:self];
}

in other vc (to call the call back)
.h
#import "NameViewController.h"
@interface RootViewController : UITableViewController <NameViewControllerDelegate> 

.m
#pragma mark - NameViewControllerDelegate

in some function when load the 1st vc:
nameViewController.delegate = self; //set delegate

- (void)nameViewControllerDidBack:(NameViewController *)controller
{
    //dismiss the subview, back to menu page
	[self dismissViewControllerAnimated:YES completion:nil];
}

[[Top drop down info panel]]
[MKInfoPanel showPanelInView:self.view
        type:MKInfoPanelTypeError
       title:NSLocalizedString(@"NoInternetConnectionKey", nil)
    subtitle:nil
   hideAfter:3];
   
   
[[Animate View]]   
e.g. set alpha to 0
[UIView beginAnimations:nil context:NULL]; {
        [UIView setAnimationCurve:UIViewAnimationCurveEaseInOut];
        [UIView setAnimationDuration:1.0];
        [UIView setAnimationDelegate:self];
        self.maskButton.alpha = 0;
        
} [UIView commitAnimations];

or 

[UIView animateWithDuration:0.5 
          delay:0.7 options:UIViewAnimationOptionAllowUserInteraction
     animations:^(void) {
         //self.closeAdsButton.alpha = 1;
         self.adsView.alpha = 1;                         
     } completion:^(BOOL finished) {
     }];

[[set toolbar color]]
UIColor *mcolor = [UIColor colorWithRed:0.16 green:0.47 blue:0.67 alpha:1];
self.toolTopBar.tintColor = mcolor;

[[reserve array loop]]
NSArray* reversedArray = [[self.prefixQueue reverseObjectEnumerator] allObjects];
for (UIImageView *img in reversedArray) {
    
    [self.view bringSubviewToFront:img];
}

[[dismiss multi modal views]]
[self.presentingViewController.presentingViewController dismissModalViewControllerAnimated:YES];

[[shake image]]
CABasicAnimation* anim = [CABasicAnimation animationWithKeyPath:@"transform.rotation"];
[anim setToValue:[NSNumber numberWithFloat:-M_PI/14]];
[anim setFromValue:[NSNumber numberWithDouble:M_PI/14]]; // rotation angle
[anim setDuration:0.1];
[anim setRepeatCount:0];
[anim setAutoreverses:YES];
[button.layer addAnimation:anim forKey:@"iconShake"];

[[fmdb sqlite]]
http://ssdkfk.wordpress.com/2011/07/04/fmdbをつかってiphoneで簡単にsqliteを使う/

[[Present Modal View Programmatically]]
RootViewController *vc = [self.storyboard instantiateViewControllerWithIdentifier:@"RootView"]; //show lesson
...
[self presentModalViewController:vc animated:YES];    

[[Open File in other app]]
.h
add <UIDocumentInteractionControllerDelegate>
.m
NSString *localFile = [[NSBundle mainBundle] pathForResource:@"iYWorks_Prefix_Study_PDF_v1.0" ofType:@"pdf"];
    NSURL *url = [NSURL fileURLWithPath:localFile];
                               
    if ([[NSFileManager defaultManager] fileExistsAtPath:[url path]]) {
        NSLog(@"File exists!");
    } else {
        NSLog(@"File DOES NOT exist!");
    }
    
    //NSURL *url = [NSURL URLWithString:filePath];
    self.preview = [UIDocumentInteractionController interactionControllerWithURL:url];
    self.preview.delegate = self;
    [preview presentPreviewAnimated:YES];
    BOOL isValid = [preview presentOpenInMenuFromRect:CGRectZero inView:self.view animated:NO];
    NSLog(@"Open File: %@",isValid?@"OK":@"Failed");
}
- (void)documentInteractionController:(UIDocumentInteractionController *)controller willBeginSendingToApplication:(NSString *)application {
    NSLog(@"!!!!! Sending to: %@", application);
}
- (void)documentInteractionController:(UIDocumentInteractionController *)controller didEndSendingToApplication:(NSString *)application {
    NSLog(@"!!!!! Sent to: %@", application);
}
- (void)documentInteractionControllerDidDismissOpenInMenu:(UIDocumentInteractionController *)controller {
    self.preview = nil;
}

[[shuffle array]]
int l = 0;
for (int j=0; j<[self.dataArray count]; j++) {
    l = (arc4random() % ([self.dataArray count]-j)); // 0,..., [self.dataArray count]-1
    [self.dataArray exchangeObjectAtIndex:j withObjectAtIndex:j+l];
}


[[sub thread]]
 // dispatch_get_global_queue is called to get a new global queue
    dispatch_async(dispatch_get_global_queue( DISPATCH_QUEUE_PRIORITY_HIGH, 0), ^{
       /// do something here
               
        //dispatch_async returns immediately, running the block asynchronously, while dispatch_sync blocks execution until the provided block returns
        dispatch_sync(dispatch_get_main_queue(), ^{    
        // async: do sth right now
        // sync: do sth after the dispatch_sync blocks execution completed
            
        });
    });
    
// example!
dispatch_async(dispatch_get_global_queue( DISPATCH_QUEUE_PRIORITY_HIGH, 0), ^{
    // Do something in subthread
            
    dispatch_async(dispatch_get_main_queue(), ^{            
    // update UI without waiting for the subthread above
        
    });
});

[[iOS5.0 Rotation]] It is also needed in iOS6 version (for iOS5 device)
- (BOOL)shouldAutorotateToInterfaceOrientation:(UIInterfaceOrientation)interfaceOrientation
{
    
    if (IS_IPHONE) //iphone
        return (interfaceOrientation == UIInterfaceOrientationPortrait);
    else // ipad
        return YES;
}


[[iOS6.0 Devide Rotation Orientation]]
- (BOOL)shouldAutorotate
{
    return YES;
}

- (NSUInteger)supportedInterfaceOrientations
{
    return IS_IPHONE?UIInterfaceOrientationMaskPortrait:UIInterfaceOrientationMaskAll;
}


[[Check if isIphone5]]
-(BOOL) isIphone5 {
    CGFloat height = [UIScreen mainScreen].bounds.size.height;
    CGFloat scale = 1;
    if ([ [UIScreen mainScreen] respondsToSelector: @selector(scale)] == YES) {
        scale = [ [UIScreen mainScreen] scale];
    }
    
    return ( (UI_USER_INTERFACE_IDIOM() == UIUserInterfaceIdiomPhone) && ( (height * scale) >= 1136) );
}

[[iOS6 Present Model View Controller]]
x: [self presentModalViewController:vc animated:YES];
O: [self presentViewController:vc animated:YES completion:^{}];

x: [self dismissModalViewControllerAnimated:NO];
O: [self dismissViewControllerAnimated:NO completion:^{}];
    
[[Dropdown Refresh Controll]]
add ODRefreshControll Class


#import "ODRefreshControl.h"

in viewDidLoad

//refresh control
ODRefreshControl *refreshControl = [[ODRefreshControl alloc] initInScrollView:self.chapterTableView];
[refreshControl addTarget:self action:@selector(dropViewDidBeginRefreshing:) forControlEvents:UIControlEventValueChanged];    

add func:
- (void)dropViewDidBeginRefreshing:(ODRefreshControl *)refreshControl
{
    // do sth
    self.sharedRecord.currBookFileName = IYLASTCHAPTER; // used for the subfolder name on the server, unique
    self.sharedRecord.currBookTitle = IYLASTCHAPTERTITLE;
    /// start update the latest chapters TOC
    [self.sharedRecord getTOCFromServer];

    double delayInSeconds = 1.0;
    dispatch_time_t popTime = dispatch_time(DISPATCH_TIME_NOW, delayInSeconds * NSEC_PER_SEC);
    dispatch_after(popTime, dispatch_get_main_queue(), ^(void){
        [refreshControl endRefreshing];
    });
}

[[Fit subview based on the device orientation on rotation]]
UIInterfaceOrientation orientation = self.interfaceOrientation;
CGRect newRC;
if (UIInterfaceOrientationIsLandscape(orientation)) {
    //landscape
    newRC = self.view.bounds;
    newRC.size.height = newRC.size.height*0.96;
    newRC.size.width = newRC.size.width*0.8;
    [self.lastVisitVC.view setFrame:newRC];
} else {
    //portait
    newRC = self.view.bounds;
    newRC.size.height = newRC.size.height*0.96;
    newRC.size.width = newRC.size.width*0.96;
    [self.lastVisitVC.view setFrame:newRC];
}

[[Skip iClode]]
// skip the icloud stroage YWA1
[self addSkipBackupAttributeToItemAtURL:[NSURL fileURLWithPath:pageFileFullPath]];

#pragma mark - iCloud Util
-(BOOL)addSkipBackupAttributeToItemAtURL:(NSURL *)URL
{
    
    const char* filePath = [[URL path] fileSystemRepresentation];
    const char* attrName = "com.apple.MobileBackup";
    if (&NSURLIsExcludedFromBackupKey == nil) {
        // iOS 5.0.1 and lower
        u_int8_t attrValue = 1;
        int result = setxattr(filePath, attrName, &attrValue, sizeof(attrValue), 0, 0);
        return result == 0;
        
    }
    else {
        // First try and remove the extended attribute if it is present
        int result = getxattr(filePath, attrName, NULL, sizeof(u_int8_t), 0, 0);
        if (result != -1) {
            // The attribute exists, we need to remove it
            int removeResult = removexattr(filePath, attrName, 0);
            if (removeResult == 0) {
                NSLog(@"Removed extended attribute on file %@", URL);
            }
        }
        
        // Set the new key
        NSError *error = nil;
        [URL setResourceValue:[NSNumber numberWithBool:YES] forKey:NSURLIsExcludedFromBackupKey error:&error];
        return error == nil;
    }
}

#Auto-size the line-height
NSString *setTextSizeRule = [NSString stringWithFormat:@"addCSSRule('body', '-webkit-text-size-adjust: %d%%; line-height:%fem')", currentTextSize, ((40/(float)currentTextSize)*3.9)];

# Check iOS Version
// add this code
if ([self.sharedRecord doesSystemVersionMeetRequirement:@"6.0"]) {
        NSLog(@"It is >= 6.0!");
    } else {
        NSLog(@"It is < 6.0!");
    }

// iyrecord.m
-(BOOL)doesSystemVersionMeetRequirement:(NSString *)minRequirement {
    
    // eg  NSString *reqSysVer = @"4.0";
    NSString *currSysVer = [[UIDevice currentDevice] systemVersion];
    
    if ([currSysVer compare:minRequirement options:NSNumericSearch] != NSOrderedAscending)
    {
        return YES;
    }else{
        return NO;
    }
}

//Auto-size the line-height in DataViewController
    NSString *setTextSizeRule;
    if ([self.sharedRecord doesSystemVersionMeetRequirement:@"6.0"]) {
        NSLog(@"It is >= 6.0!");
         setTextSizeRule = [NSString stringWithFormat:@"addCSSRule('body', '-webkit-text-size-adjust: %d%%; line-height:%fem')", currentTextSize, ((40/(float)currentTextSize)*3.9)];
    } else {
        NSLog(@"It is < 6.0!");
        setTextSizeRule = [NSString stringWithFormat:@"addCSSRule('body', '-webkit-text-size-adjust: %d%%;')", currentTextSize];
    }


# Get SuperView (e.g. get the cell from button in the cell in UITableView
UIView *v = sender;
while (v && ![v isKindOfClass:[UITableViewCell class]]) v = v.superview;
NSLog(@"tag: %d", v.tag);

[Batch png to jpg converting]
Change Format JPG to PNG
command: mogrify -format jpg *.png

Resize all image lager than 400 (width) to 400, keep ratio
command: mogrify -resize 400">" *.jpeg
Resize all image lager than 400 (height) to 400, keep ratio
command: mogrify -resize x400">" *.jpeg

Resize images to 100K pixels
mogrify -resize 100000 *.jpg

Link: http://dptnt.com/2007/09/batch-resize-images-using-imagemagick/

[viewDidUnload -> Dealloc]
// viewDidUnload is deprecated iOS6.0 above
-(void) dealloc {
    NSLog(@"MenuVC dealloc");
    [[NSNotificationCenter defaultCenter] removeObserver:self];
    ...
}

[Simplified Traditional Convert]
NSString *currLang = [[NSLocale preferredLanguages] objectAtIndex:0];
//NSLog(@"current Lang: %@", currLang); //sim:zh-Hans , traditional: zh-Hant
if ([currLang isEqualToString:@"zh-Hant"]) { //if device lang is set to traditional, convert!
    bookLabelStr= [self.sharedRecord toTraditionString:bookLabelStr];
}

［main.css]
img {
  max-width: 95%;
  max-height: 95%;
  display: block;
  margin-left: auto;   
  margin-right: auto; 
}


[iOS6.1 Xcode Fixes]
// YWA14 convert curve to options
static inline UIViewAnimationOptions animationOptionsWithCurve(UIViewAnimationCurve curve)
{
    switch (curve) {
        case UIViewAnimationCurveEaseInOut:
            return UIViewAnimationOptionCurveEaseInOut;
        case UIViewAnimationCurveEaseIn:
            return UIViewAnimationOptionCurveEaseIn;
        case UIViewAnimationCurveEaseOut:
            return UIViewAnimationOptionCurveEaseOut;
        case UIViewAnimationCurveLinear:
            return UIViewAnimationOptionCurveLinear;
    }
}


[Server List]
http://mumuworks.lolipop.jp/iybk/iyGetPage.php
http://www.iiread.net/iybk/iyGetPage.php


[Hud with progress bar]
self.hud.delegate = nil;
self.hud = nil;
self.hud = [[MBProgressHUD alloc] initWithView:self.view];
[self.hud hide:NO];
[self.view addSubview:self.hud];


// Set determinate mode
self.hud.mode = MBProgressHUDModeAnnularDeterminate;
self.hud.progress = 0.0f;
self.hud.delegate = self;
self.hud.labelText = NSLocalizedString(@"Downloading", nil);
self.hud.detailsLabelText = NSLocalizedString(@"Tap to cancel", nil);

UITapGestureRecognizer *HUDSingleTap = [[UITapGestureRecognizer alloc]initWithTarget:self action:@selector(singleTap:)];
[self.hud addGestureRecognizer:HUDSingleTap];

// myProgressTask uses the HUD instance to update progress
[self.hud showWhileExecuting:@selector(myProgressTask) onTarget:self withObject:nil animated:YES];

[iOS7 Blur Effect GIMP]
http://graphicdesign.stackexchange.com/questions/20711/how-to-re-create-this-ios7-blur-effect 

[Japanese Font]
http://lightbox.on.coocan.jp/html/fontImage.php?session=&s=26&x=8&w=579&y=38&height=431&font=07LogoTypeGothic7&backColor=FFFFFF&textColor=000000&TitleText=%82%A0%82%A2%82%A4%82%A6%82%A8%82%A9%82%AB%82%AD%82%AF%82%B1%82%B3%82%B5%82%B7%82%B9%82%BB%82%BD%0D%0A%82%BF%82%C2%82%C4%82%C6%82%C8%82%C9%82%CA%82%CB%82%CC%82%CD%82%D0%82%D3%82%D6%82%D9%82%DC%82%DD%0D%0A%82%DE%82%DF%82%E0%82%E2%82%E4%82%E6%82%E7%82%E8%82%E9%82%EA%82%EB%82%ED%82%F0%82%F1%81%5B%82%EF%0D%0A%83A%83C%83E%83G%83I%83J%83L%83N%83P%83R%83T%83V%83X%83Z%83%5C%83%5E%0D%0A%83%60%83c%83e%83g%83i%83j%83k%83l%83m%83n%83q%83t%83w%83z%83%7D%83~%0D%0A%83%80%83%81%83%82%83%84%83%86%83%88%83%89%83%8A%83%8B%83%8C%83%8D%83%8F%83%92%83%93%81%5B%83%91%0D%0A%83K%83M%83O%83Q%83S%83U%83W%83Y%83%5B%83%5D%83p%83s%83v%83y%83%7C%81H%0D%0A%83_%83W%83d%83f%83h%82%CF%82%D2%82%D5%82%D8%82%DB%93%FA%96%7B%8C%EA%95%5C%8E%A6%82O%0D%0A%82P%82Q%82R%82S%82T%82U%82V%82W%82X%82%60%82a%82b%82c%82d%82e%82f%0D%0A%82g%82h%82i%82j%82k%82l%82m%82n%82o%82p%82q%82r%82s%82t%82u%82v%0D%0A%82w%82x%82y%0D%0A&a=0&bd=0&backColorImage=FFFFFF&url1x=0&url1y=0&url1t=100&url1=&check=1
选清柳隶属しも　120　

[Chinese Font]
http://www.qt86.com/
Choose 
方正静蕾简体 or 腾祥铁山楷书

［Blur Effect using GIMP］
http://graphicdesign.stackexchange.com/questions/20711/how-to-re-create-this-ios7-blur-effect

The bottom part is gaussian blurred and has a semitransparent white overlay.
Step1: Select the overlay area on the background (the original image) and apply a gaussian blur of radius 12px.
Step2: Create a new layer, select the same part for the overlay, fill it with white, and give this layer an opacity of 66%
Reproduced with the upper part of your reference image:
EDIT : new parameters to match the original
