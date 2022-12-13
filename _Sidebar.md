<details>
<summary>Data structures</summary>
<blockquote>

<!-- Begin attendance -->
<details>
<summary>Attendance</summary>

<blockquote>

<details>
<summary>aggregatetotals</summary>

<blockquote>

openingstotalaway   
openingstotalhome   
openingstotallost   
openingstotalytd   
attendanceaverageytd   
attendancehigh   
attendancehighdate   
attendancetotal   
attendancetotalaway   
attendancetotalhome   
attendanceaverageaway   
attendanceaveragehome 
</blockquote>
</details>
<!-- End aggregatetotals -->

<details>
<summary>records</summary>

<blockquote>

openingstotal  
openingstotalaway  
openingstotalhome  
openingstotallost  
gamestotal  
gamesawaytotal  
gameshometotal  
year  
attendanceaverageytd  
attendancetotal  
<details>
<summary>gametype</summary>

<blockquote>

id   
description   
</blockquote>

</details>
<!-- End gametype -->

team: Link this shit to Team  
attendanceaverageaway  
attendanceaveragehome  
attendancehigh  
attendancehighdate 
<details>
<summary>attendancehighgame: Optional[Union[AttendanceHighLowGame, dict]] = None  </summary>

<blockquote>

gamepk: int   
link: str   
<details>
<summary>content: Union[AttendanceHighLowGameContent, dict]  </summary>

<blockquote>

link: str    
</blockquote>
</details>

daynight: str   
</blockquote>
</details>

attendancelow  
attendancelowdate  
<details>
<summary>attendancelowgame: Optional[Union[AttendanceHighLowGame, dict]] = None  </summary>

<blockquote>

gamepk: int   
link: str      
<details>
<summary>content: Union[AttendanceHighLowGameContent, dict]  </summary>

<blockquote>

link: str    
</blockquote>
</details>

daynight: str   
</blockquote>
</details>

attendancetotalaway  
attendancetotalhome  
attendanceopeningaverage  
</blockquote>

</details>
<!-- End records -->

</blockquote>

</details>
<!-- End attendance -->

<!-- Start Awards -->
<details>
<summary>Award</summary>
<blockquote>

id: str   
name: str   
date: str   
season: str   
team: Link Team here   
player: Link Person here   
notes: Optional[str] = None   
</blockquote>
</details>
<!-- End Awards -->

<!-- Start Division -->
<details>
<summary>Division</summary>
<blockquote>

id: int   
link: str   
name: Optional[str] = None   
season: Optional[str] = None   
nameshort: Optional[str] = None   
abbreviation: Optional[str] = None   
league: Optional[Union[League, dict]] = None   Link League here   
sport: Optional[Union[Sport, dict]] = None     Link Sport here   
haswildcard: Optional[bool] = None   
sortorder: Optional[int] = None   
numplayoffteams: Optional[int] = None   
active: Optional[bool] = None   
</blockquote>
</details>
<!-- End Division -->

<!-- Start Drafts -->
<details>
<summary>Drafts</summary>
<blockquote>

round: str     
<!-- Start Draft -->
<details>
<summary>picks: List[DraftPick] </summary>
<blockquote>

bisplayerid: Optional[int] = None   
pickround:  str   
picknumber:  int   
roundpicknumber:  int   
rank: Optional[int] = None   
pickvalue: Optional[str] = None   
signingbonus:  str   
home: dict   
scoutingreport: Optional[str] = None   
school: dict   
blurb: Optional[str] = None   
headshotlink: str   
team: Union[Team, dict] Link to Team here   
drafttype: dict   
isdrafted: bool   
ispass: bool   
year: str   
All Person attributes: Link to person
</blockquote>
</details>
<!-- End Draft -->

</blockquote>
</details>
<!-- End Drafts -->



</blockquote>

</details>
<!-- End Data structures -->


<!-- Start Drafts -->
<details>
<summary>Drafts</summary>
<blockquote>

round: str     
<!-- Start Draft -->
<details>
<summary>picks: List[DraftPick] </summary>
<blockquote>

</blockquote>
</details>
<!-- End Draft -->

</blockquote>
</details>
<!-- End Drafts -->

<!-- Start Person -->
<details>
<summary>Person</summary>
<blockquote>

id: int
link: str
primaryposition: Union[Position, Dict[str, Any]] = field(default_factory=dict)
pitchhand: Union[PitchHand, Dict[str, Any]] = field(default_factory=dict)
batside: Union[BatSide, Dict[str, Any]] = field(default_factory=dict)
fullname: Optional[str] = None
firstname: Optional[str] = None
lastname: Optional[str] = None
primarynumber: Optional[str] = None
birthdate: Optional[str] = None
currentteam: Optional[str] = None
currentage: Optional[str] = None
birthcity: Optional[str] = None
birthstateprovince: Optional[str] = None
height: Optional[str] = None
weight: Optional[int] = None
active: Optional[bool] = None
usename: Optional[str] = None
middlename: Optional[str] = None
boxscorename: Optional[str] = None
nickname: Optional[str] = None
draftyear: Optional[int] = None
mlbdebutdate: Optional[str] = None
namefirstlast: Optional[str] = None
nameslug: Optional[str] = None
firstlastname: Optional[str] = None
lastfirstname: Optional[str] = None
lastinitname: Optional[str] = None
initlastname: Optional[str] = None
fullfmlname: Optional[str] = None
fulllfmname: Optional[str] = None
birthcountry: Optional[str] = None
pronunciation: Optional[str] = None
strikezonetop: Optional[float] = None
strikezonebottom: Optional[float] = None
nametitle: Optional[str] = None
gender: Optional[str] = None
isplayer: Optional[bool] = None
isverified: Optional[bool] = None
namematrilineal: Optional[str] = None
deathdate: Optional[str] = None
deathcity: Optional[str] = None
deathcountry: Optional[str] = None
deathstateprovince: Optional[str] = None
lastplayeddate: Optional[str] = None
uselastname: Optional[str] = None
namesuffix: Optional[str] = None

</blockquote>
</details>
<!-- End Person -->

</blockquote>

</details>
<!-- End Data structures -->