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

</blockquote>

</details>
<!-- End Data structures -->