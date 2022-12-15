## Usage that returns Game objects

_To be added_

## Game Structure

**Attributes are expandable and collapsable - [Link to Game dataclass](https://github.com/zero-sum-seattle/python-mlb-statsapi/blob/development/mlbstatsapi/models/game/game.py)**


<details>
<summary>gamepk : int  </summary>

* id number of this game  
</details>

<details>
<summary>link : str  </summary>

* link to the api address for this game  
</details>

<details>
<summary>copyright : str  </summary>

* MLB AM copyright information  
</details>

<details>
<summary>metadata : MetaData  </summary>

* metaData of this game. Dataclass: [MetaData](https://github.com/zero-sum-seattle/python-mlb-statsapi/blob/development/mlbstatsapi/models/game/attributes.py) 

<blockquote>

<details>
<summary>wait : int  </summary>

* No idea what this wait signifies  
</details>

<details>
<summary>timestamp : str  </summary>

* The timeStamp  
</details>

<details>
<summary>gameevents : List[str]  </summary>

* Current game events for this game  
</details>

<details>
<summary>logicalevents : List[str]  </summary>

* Current logical events for this game  
</details>


</blockquote>

</details>

<details>
<summary>gamedata : GameData  </summary>

* gameData of this game. Dataclass: [GameData](https://github.com/zero-sum-seattle/python-mlb-statsapi/blob/development/mlbstatsapi/models/game/gamedata/gamedata.py) 

<blockquote>

<details>
<summary>game : GameDataGame  </summary>

* game information about this game. Dataclass: [GameDataGame](https://github.com/zero-sum-seattle/python-mlb-statsapi/blob/development/mlbstatsapi/models/game/gamedata/attributes.py)  

<blockquote>

<details>
<summary>pk : int  </summary>

* This game's game id  
</details>

<details>
<summary>type : str  </summary>

* This game's game type code  
</details>

<details>
<summary>doubleheader : str  </summary>

* Represents if this game is a double header or not  
</details>

<details>
<summary>id : str  </summary>

* An unknown Id  
</details>

<details>
<summary>gamedaytype : str  </summary>

* This game's gameday type code  
</details>

<details>
<summary>tiebreaker : str  </summary>

* Is this game a tie breaker  
</details>

<details>
<summary>gamenumber : int  </summary>

* The game number for this game. If double header will be 2.  
</details>

<details>
<summary>calendareventid : str  </summary>

* The id for this calendar event  
</details>

<details>
<summary>season : str  </summary>

* This game's season year  
</details>

<details>
<summary>seasondisplay : str  </summary>

* This game's displayed season  
</details>


</blockquote>

</details>

<details>
<summary>datetime : GameDatetime  </summary>

* Time and dates for this game. Dataclass: [GameDatetime](https://github.com/zero-sum-seattle/python-mlb-statsapi/blob/development/mlbstatsapi/models/game/gamedata/attributes.py)

<blockquote>

<details>
<summary>datetime : str  </summary>

* Date time for this game  
</details>

<details>
<summary>originaldate : str  </summary>

* The original scheduled date for this game  
</details>

<details>
<summary>officialdate : str  </summary>

* The current scheduled date for this game  
</details>

<details>
<summary>daynight : str  </summary>

* The current lighting condition game type  
</details>

<details>
<summary>time : str  </summary>

* The time  
</details>

<details>
<summary>ampm : str  </summary>

* The games am or pm code  
</details>


</blockquote>

</details>

<details>
<summary>status : GameStatus  </summary>

* information on this game's status. Dataclass: [GameStatus](https://github.com/zero-sum-seattle/python-mlb-statsapi/blob/development/mlbstatsapi/models/game/gamedata/attributes.py)

<blockquote>

<details>
<summary>abstractgamestate : str  </summary>

* The abstract game state  
</details>

<details>
<summary>codedgamestate : str  </summary>

* The coded game state  
</details>

<details>
<summary>detailedstate : str  </summary>

* The detailed game state  
</details>

<details>
<summary>statuscode : str  </summary>

* Status code for this game  
</details>

<details>
<summary>starttimetbd : bool  </summary>

* If the start time is TBD  
</details>

<details>
<summary>abstractgamecode : str  </summary>

* The abstract game code  
</details>

<details>
<summary>reason : str  </summary>

* reason for a state. Usually used for delays or cancellations  
</details>


</blockquote>

</details>

<details>
<summary>teams : GameTeams  </summary>

* Our two teams for this game, home and away. Dataclass: [GameTeams](https://github.com/zero-sum-seattle/python-mlb-statsapi/blob/development/mlbstatsapi/models/game/gamedata/attributes.py)

<blockquote>

<details>
<summary>away : Team  </summary>

* Away team. Dataclass: [Team](https://github.com/zero-sum-seattle/python-mlb-statsapi/blob/development/mlbstatsapi/models/teams/team.py)

<blockquote>

<details>
<summary>springleague : League  </summary>

* The spring league of the team. Dataclass: [League](https://github.com/zero-sum-seattle/python-mlb-statsapi/blob/development/mlbstatsapi/models/leagues/league.py)

<blockquote>

<details>
<summary>id : int  </summary>

* id number of the league  
</details>

<details>
<summary>name : str  </summary>

* name of the league  
</details>

<details>
<summary>link : str  </summary>

* link of the league  
</details>

<details>
<summary>abbreviation : str  </summary>

* abbreviation the league  
</details>


</blockquote>

</details>

<details>
<summary>allstarstatus : str  </summary>

* The all status status of the team  
</details>

<details>
<summary>id : int  </summary>

* id number of the team  
</details>

<details>
<summary>name : str  </summary>

* name of the team  
</details>

<details>
<summary>link : str  </summary>

* The API link for the team  
</details>

<details>
<summary>season : str  </summary>

* The team's current season  
</details>

<details>
<summary>venue : Venue  </summary>

* The team's home venue. Dataclass: [Venue](https://github.com/zero-sum-seattle/python-mlb-statsapi/blob/development/mlbstatsapi/models/venues/venue.py)

<blockquote>

<details>
<summary>id : int  </summary>

* id for this venue  
</details>

<details>
<summary>name : str  </summary>

* Name for this venue  
</details>

<details>
<summary>link : str  </summary>

* Link to venues endpoint  
</details>


</blockquote>

</details>

<details>
<summary>springvenue : Venue  </summary>

* The team's spring venue. Dataclass: [Venue](https://github.com/zero-sum-seattle/python-mlb-statsapi/blob/development/mlbstatsapi/models/venues/venue.py)

<blockquote>

<details>
<summary>id : int  </summary>

* id for this venue  
</details>

<details>
<summary>link : str  </summary>

* Link to venues endpoint  
</details>

</blockquote>

</details>

<details>
<summary>teamcode : str  </summary>

* team code   
</details>

<details>
<summary>filecode : str  </summary>

* filecode name of the team  
</details>

<details>
<summary>abbreviation : str  </summary>

* The abbreviation of the team name  
</details>

<details>
<summary>teamname : str  </summary>

* The team name   
</details>

<details>
<summary>locationname : str  </summary>

* The location of the team  
</details>

<details>
<summary>firstyearofplay : str  </summary>

* The first year the team began play  
</details>

<details>
<summary>league : League  </summary>

* The league of the team. Dataclass: [League](https://github.com/zero-sum-seattle/python-mlb-statsapi/blob/development/mlbstatsapi/models/leagues/league.py)

<blockquote>

<details>
<summary>id : int  </summary>

* id number of the league  
</details>

<details>
<summary>name : str  </summary>

* name of the league  
</details>

<details>
<summary>link : str  </summary>

* link of the league  
</details>

</blockquote>

</details>

<details>
<summary>division : Division  </summary>

* The division the team is in. Dataclass: [Division](https://github.com/zero-sum-seattle/python-mlb-statsapi/blob/development/mlbstatsapi/models/divisions/division.py)

<blockquote>

<details>
<summary>id : int  </summary>

* id number of the divison  
</details>

<details>
<summary>name : str  </summary>

* name of the division  
</details>

<details>
<summary>link : str  </summary>

* link of the division  
</details>


</blockquote>

</details>

<details>
<summary>sport : Sport  </summary>

* The sport of the team. Dataclass: [Sport](https://github.com/zero-sum-seattle/python-mlb-statsapi/blob/development/mlbstatsapi/models/sports/sport.py)

<blockquote>

<details>
<summary>id : int </summary>

* id number of the sport  
</details>

<details>
<summary>name : str  </summary>

* name the sport  
</details>

<details>
<summary>link : str </summary>

* link of the sport  
</details>


</blockquote>

</details>

<details>
<summary>shortname : str  </summary>

* The shortname of the team  
</details>

<details>
<summary>record : TeamRecord  </summary>

* The record of the team. Dataclass: [TeamRecord](https://github.com/zero-sum-seattle/python-mlb-statsapi/blob/development/mlbstatsapi/models/teams/attributes.py)

<blockquote>

<details>
<summary>gamesplayed : int  </summary>

* Number of game played by team  
</details>

<details>
<summary>wildcardgamesback : str  </summary>

* Number of game back from wildcard  
</details>

<details>
<summary>leaguegamesback : str  </summary>

* Number of league games back  
</details>

<details>
<summary>springleaguegamesback : str  </summary>

* Number of game back in spring league  
</details>

<details>
<summary>sportgamesback : str  </summary>

* Number of games back in sport  
</details>

<details>
<summary>divisiongamesback : str  </summary>

* Number of games back in division  
</details>

<details>
<summary>conferencegamesback : str  </summary>

* Number of games back in conference  
</details>

<details>
<summary>leaguerecord : Dict  </summary>

* Record in league  
</details>

<details>
<summary>records : Dict  </summary>

* Records  
</details>

<details>
<summary>divisionleader : bool  </summary>

* Is this team a divison leader  
</details>

<details>
<summary>wins : int  </summary>

* Number of wins  
</details>

<details>
<summary>losses : int  </summary>

* Number of losses  
</details>

<details>
<summary>winningpercentage : str  </summary>

* Winning percentage  
</details>


</blockquote>

</details>

<details>
<summary>franchisename : str  </summary>

* The franchisename of the team  
</details>

<details>
<summary>clubname : str  </summary>

* The clubname of the team  
</details>

<details>
<summary>active : str  </summary>

* Active status of the team  
</details>


</blockquote>

</details>

<details>
<summary>home : Team  </summary>

* Home team. Dataclass: [Team](https://github.com/zero-sum-seattle/python-mlb-statsapi/blob/development/mlbstatsapi/models/teams/team.py)


<blockquote>

<details>
<summary>springleague : League  </summary>

* The spring league of the team. Dataclass: [League](https://github.com/zero-sum-seattle/python-mlb-statsapi/blob/development/mlbstatsapi/models/leagues/league.py)

<blockquote>

<details>
<summary>id : int  </summary>

* id number of the league  
</details>

<details>
<summary>name : str  </summary>

* name of the league  
</details>

<details>
<summary>link : str  </summary>

* link of the league  
</details>

<details>
<summary>abbreviation : str  </summary>

* abbreviation the league  
</details>


</blockquote>

</details>

<details>
<summary>allstarstatus : str  </summary>

* The all status status of the team  
</details>

<details>
<summary>id : int  </summary>

* id number of the team  
</details>

<details>
<summary>name : str  </summary>

* name of the team  
</details>

<details>
<summary>link : str  </summary>

* The API link for the team  
</details>

<details>
<summary>season : str  </summary>

* The team's current season  
</details>

<details>
<summary>venue : Venue  </summary>

* The team's home venue. Dataclass: [Venue](https://github.com/zero-sum-seattle/python-mlb-statsapi/blob/development/mlbstatsapi/models/venues/venue.py)

<blockquote>

<details>
<summary>id : int  </summary>

* id for this venue  
</details>

<details>
<summary>name : str  </summary>

* Name for this venue  
</details>

<details>
<summary>link : str  </summary>

* Link to venues endpoint  
</details>


</blockquote>

</details>

<details>
<summary>springvenue : Venue  </summary>

* The team's spring venue. Dataclass: [Venue](https://github.com/zero-sum-seattle/python-mlb-statsapi/blob/development/mlbstatsapi/models/venues/venue.py)

<blockquote>

<details>
<summary>id : int  </summary>

* id for this venue  
</details>

<details>
<summary>link : str  </summary>

* Link to venues endpoint  
</details>

</blockquote>

</details>

<details>
<summary>teamcode : str  </summary>

* team code   
</details>

<details>
<summary>filecode : str  </summary>

* filecode name of the team  
</details>

<details>
<summary>abbreviation : str  </summary>

* The abbreviation of the team name  
</details>

<details>
<summary>teamname : str  </summary>

* The team name   
</details>

<details>
<summary>locationname : str  </summary>

* The location of the team  
</details>

<details>
<summary>firstyearofplay : str  </summary>

* The first year the team began play  
</details>

<details>
<summary>league : League  </summary>

* The league of the team. Dataclass: [League](https://github.com/zero-sum-seattle/python-mlb-statsapi/blob/development/mlbstatsapi/models/leagues/league.py)

<blockquote>

<details>
<summary>id : int  </summary>

* id number of the league  
</details>

<details>
<summary>name : str  </summary>

* name of the league  
</details>

<details>
<summary>link : str  </summary>

* link of the league  
</details>

</blockquote>

</details>

<details>
<summary>division : Division  </summary>

* The division the team is in. Dataclass: [Division](https://github.com/zero-sum-seattle/python-mlb-statsapi/blob/development/mlbstatsapi/models/divisions/division.py)

<blockquote>

<details>
<summary>id : int  </summary>

* id number of the divison  
</details>

<details>
<summary>name : str  </summary>

* name of the division  
</details>

<details>
<summary>link : str  </summary>

* link of the division  
</details>


</blockquote>

</details>

<details>
<summary>sport : Sport  </summary>

* The sport of the team. Dataclass: [Sport](https://github.com/zero-sum-seattle/python-mlb-statsapi/blob/development/mlbstatsapi/models/sports/sport.py)

<blockquote>

<details>
<summary>id : int </summary>

* id number of the sport  
</details>

<details>
<summary>name : str  </summary>

* name the sport  
</details>

<details>
<summary>link : str </summary>

* link of the sport  
</details>


</blockquote>

</details>

<details>
<summary>shortname : str  </summary>

* The shortname of the team  
</details>

<details>
<summary>record : TeamRecord  </summary>

* The record of the team. Dataclass: [TeamRecord](https://github.com/zero-sum-seattle/python-mlb-statsapi/blob/development/mlbstatsapi/models/teams/attributes.py)

<blockquote>

<details>
<summary>gamesplayed : int  </summary>

* Number of game played by team  
</details>

<details>
<summary>wildcardgamesback : str  </summary>

* Number of game back from wildcard  
</details>

<details>
<summary>leaguegamesback : str  </summary>

* Number of league games back  
</details>

<details>
<summary>springleaguegamesback : str  </summary>

* Number of game back in spring league  
</details>

<details>
<summary>sportgamesback : str  </summary>

* Number of games back in sport  
</details>

<details>
<summary>divisiongamesback : str  </summary>

* Number of games back in division  
</details>

<details>
<summary>conferencegamesback : str  </summary>

* Number of games back in conference  
</details>

<details>
<summary>leaguerecord : Dict  </summary>

* Record in league  
</details>

<details>
<summary>records : Dict  </summary>

* Records  
</details>

<details>
<summary>divisionleader : bool  </summary>

* Is this team a divison leader  
</details>

<details>
<summary>wins : int  </summary>

* Number of wins  
</details>

<details>
<summary>losses : int  </summary>

* Number of losses  
</details>

<details>
<summary>winningpercentage : str  </summary>

* Winning percentage  
</details>


</blockquote>

</details>

<details>
<summary>franchisename : str  </summary>

* The franchisename of the team  
</details>

<details>
<summary>clubname : str  </summary>

* The clubname of the team  
</details>

<details>
<summary>active : str  </summary>

* Active status of the team  
</details>


</blockquote>

</details>


</blockquote>

</details>

<details>
<summary>players : List[Person]  </summary>

* A list of all the players for this game. Dataclass: [Person](https://github.com/zero-sum-seattle/python-mlb-statsapi/blob/development/mlbstatsapi/models/people/people.py)

<blockquote>

<details>
<summary>id : int  </summary>

* id number of the person  
</details>

<details>
<summary>full_name : str  </summary>

* full_name of the person  
</details>

<details>
<summary>primaryposition : str  </summary>

* PrimaryPosition of the Person  
</details>

<details>
<summary>pitchhand : str  </summary>

* PitchHand of the Person  
</details>

<details>
<summary>batside : str  </summary>

* BatSide of the Person  
</details>

<details>
<summary>fullname : str  </summary>

* full name of the Person  
</details>

<details>
<summary>firstname : str  </summary>

* First name of the Person  
</details>

<details>
<summary>lastname : str  </summary>

* Last name of the Person  
</details>

<details>
<summary>primarynumber : str  </summary>

* Primary number of the Person  
</details>

<details>
<summary>birthdate : str  </summary>

* Birth date of the Person  
</details>

<details>
<summary>currentteam : str  </summary>

* The current Team of the Person  
</details>

<details>
<summary>currentage : str  </summary>

* The current age of the Person  
</details>

<details>
<summary>birthcity : str  </summary>

* The birthcity of the Person  
</details>

<details>
<summary>birthstateprovince : str  </summary>

* The province of the birth state  
</details>

<details>
<summary>height : str  </summary>

* The height of the Person  
</details>

<details>
<summary>weight : str  </summary>

* The weight of the Person  
</details>

<details>
<summary>active : str  </summary>

* The active status of the Person  
</details>

<details>
<summary>usename : str  </summary>

* The use name of the Person  
</details>

<details>
<summary>middlename : str  </summary>

* The middle name of the Person  
</details>

<details>
<summary>boxscorename : str  </summary>

* The box score name of the Person  
</details>

<details>
<summary>nickname : str  </summary>

* The nickname of the Person  
</details>

<details>
<summary>draftyear : int  </summary>

* The draft year of the Person  
</details>

<details>
<summary>mlbdebutdate : str  </summary>

* The MLB debut date of the Person  
</details>

<details>
<summary>namefirstlast : str  </summary>

* The first and last name of the Person  
</details>

<details>
<summary>nameslug : str  </summary>

* The name slug of the Person  
</details>

<details>
<summary>firstlastname : str  </summary>

* The first and last name of the Person  
</details>

<details>
<summary>lastfirstname : str  </summary>

* The last and first name of the Person  
</details>

<details>
<summary>lastinitname : str  </summary>

* The last init name of the Person  
</details>

<details>
<summary>initlastname : str  </summary>

* The init last name of the Person  
</details>

<details>
<summary>fullfmlname : str  </summary>

* The full fml name of the Person  
</details>

<details>
<summary>fulllfmname : str  </summary>

* The full lfm name of the Person  
</details>

<details>
<summary>uselastname : str  </summary>

* The last name of the  
</details>

<details>
<summary>birthcountry : str  </summary>

* The birth country of the Person  
</details>

<details>
<summary>pronunciation : str  </summary>

* The pronuciation of the Person's name  
</details>

<details>
<summary>strikezonetop : float  </summary>

* The strike zone top of the Person  
</details>

<details>
<summary>strikezonebottom : float  </summary>

* The strike zone bottom of the Person  
</details>

<details>
<summary>nametitle : str  </summary>

* The name title of the Person  
</details>

<details>
<summary>gender : str  </summary>

* The gender of the Person  
</details>

<details>
<summary>isplayer : bool  </summary>

* The player status of the Person  
</details>

<details>
<summary>isverified : bool  </summary>

* The verification of the Person  
</details>

<details>
<summary>namematrilineal : str  </summary>

* The name matrilineal of the Person  
</details>

<details>
<summary>deathdate : str  </summary>

* The death date of the Person  
</details>

<details>
<summary>deathcity : str  </summary>

* The death city of the Person  
</details>

<details>
<summary>deathcountry : str  </summary>

* The death country of the Person  
</details>

<details>
<summary>lastplayeddate : str  </summary>

* The last played date of the Person  
</details>

<details>
<summary>namesuffix : str  </summary>

* The namesuffix of the Person  
</details>

</blockquote>

</details>

<details>
<summary>venue : Venue  </summary>

* Venue information for this game. Dataclass: [Venue](https://github.com/zero-sum-seattle/python-mlb-statsapi/blob/development/mlbstatsapi/models/venues/venue.py)

<blockquote>

<details>
<summary>id : int  </summary>

* id for this venue  
</details>

<details>
<summary>name : str  </summary>

* Name for this venue  
</details>

<details>
<summary>link : str  </summary>

* Link to venues endpoint  
</details>

<details>
<summary>location : Location  </summary>

* Location for this venue. Dataclass: [Location](https://github.com/zero-sum-seattle/python-mlb-statsapi/blob/development/mlbstatsapi/models/venues/attributes.py)

<blockquote>

<details>
<summary>address1 : str  </summary>

* Venues first address line  
</details>

<details>
<summary>address2 : str  </summary>

* Venues second address line  
</details>

<details>
<summary>city : str  </summary>

* City the venue is in  
</details>

<details>
<summary>state : str  </summary>

* The State the venue is in  
</details>

<details>
<summary>stateAbbrev : str  </summary>

* The staes abbreviation  
</details>

<details>
<summary>postalCode : str  </summary>

* Postal code for this venue  
</details>

<details>
<summary>defaultCoordinates : VenueDefaultCoordinates  </summary>

* Long and lat for this venues location. Dataclass: [VenueDefaultCoordinates](https://github.com/zero-sum-seattle/python-mlb-statsapi/blob/development/mlbstatsapi/models/venues/attributes.py)

<blockquote>

<details>
<summary>latitude : float </summary>

* The latatude coordinate for this venue  
</details>

<details>
<summary>longitude : float </summary>

* The longitude coordinate for this venue  
</details>

</blockquote>

</details>

<details>
<summary>country : str  </summary>

* What country this venue is in  
</details>

<details>
<summary>phone : str  </summary>

* Phone number for this venue  
</details>

</blockquote>

</details>

<details>
<summary>timezone : TimeZone  </summary>

* Timezone for this venue. Dataclass: [VenueTimeZone](https://github.com/zero-sum-seattle/python-mlb-statsapi/blob/development/mlbstatsapi/models/venues/attributes.py)

<blockquote>

<details>
<summary>id : str  </summary>

* id string for a venues timezone  
</details>

<details>
<summary>offset : int  </summary>

* The offset for this timezone from  
</details>

<details>
<summary>tz : str  </summary>

* Timezone string  
</details>

</blockquote>

</details>

<details>
<summary>fieldinfo :  FieldInfo  </summary>

* Info on this venue's field. Dataclass: [FieldInfo](https://github.com/zero-sum-seattle/python-mlb-statsapi/blob/development/mlbstatsapi/models/venues/attributes.py)

<blockquote>

<details>
<summary>capacity : int  </summary>

* Capacity for this venue  
</details>

<details>
<summary>turfType : str  </summary>

* The type of turf in this venue  
</details>

<details>
<summary>roofType : str  </summary>

* What kind of roof for this venue  
</details>

<details>
<summary>leftLine : int  </summary>

* Distance down the left line  
</details>

<details>
<summary>left : int  </summary>

* Distance to left  
</details>

<details>
<summary>leftCenter : int  </summary>

* Distance to left center  
</details>

<details>
<summary>center : int  </summary>

* Distance to center  
</details>

<details>
<summary>rightCenter : int  </summary>

* Distance to right center  
</details>

<details>
<summary>right : int  </summary>

* Distance to right  
</details>

<details>
<summary>rightLine : int  </summary>

* Distance to right line  
</details>

</blockquote>

</details>

<details>
<summary>active : bool  </summary>

* Is this field currently active  
</details>


</blockquote>

</details>

<details>
<summary>officialvenue : Venue  </summary>

* The official venue for this game. Dataclass: [Venue](https://github.com/zero-sum-seattle/python-mlb-statsapi/blob/development/mlbstatsapi/models/venues/venue.py)

<blockquote>

<details>
<summary>id : int  </summary>

* id for this venue  
</details>

<details>
<summary>link : str  </summary>

* Link to venues endpoint  
</details>

</blockquote>

</details>

<details>
<summary>weather : GameWeather  </summary>

* The weather for this game. Dataclass: [GameWeather](https://github.com/zero-sum-seattle/python-mlb-statsapi/blob/development/mlbstatsapi/models/game/gamedata/attributes.py)

<blockquote>

<details>
<summary>condition : str  </summary>

* The weather condition  
</details>

<details>
<summary>temp : str  </summary>

* The temperature in F  
</details>

<details>
<summary>wind : str  </summary>

* The wind in MPH and the direction  
</details>

</blockquote>

</details>

<details>
<summary>gameinfo : GameInfo  </summary>

* information on this game. Dataclass: [GameInfo](https://github.com/zero-sum-seattle/python-mlb-statsapi/blob/development/mlbstatsapi/models/game/gamedata/attributes.py)

<blockquote>

<details>
<summary>attendance : int  </summary>

* The attendance for this game  
</details>

<details>
<summary>firstpitch : str  </summary>

* The time of the first pitch  
</details>

<details>
<summary>gamedurationminutes : int  </summary>

* The duration of the game in minutes  
</details>

<details>
<summary>delaydurationminutes : int  </summary>

* The length of delay for the game in minutes  
</details>

</blockquote>

</details>

<details>
<summary>review : GameReview  </summary>

* Game review info and team challenges. Dataclass: [GameReview](https://github.com/zero-sum-seattle/python-mlb-statsapi/blob/development/mlbstatsapi/models/game/gamedata/attributes.py)

<blockquote>

<details>
<summary>haschallenges : bool  </summary>

* If their are challenges  
</details>

<details>
<summary>away : ReviewInfo  </summary>

* Away team review info. Dataclass: [ReviewInfo](https://github.com/zero-sum-seattle/python-mlb-statsapi/blob/development/mlbstatsapi/models/game/gamedata/attributes.py)  

<blockquote>

<details>
<summary>used : int  </summary>

* How many challenges used  
</details>

<details>
<summary>remaining : int  </summary>

* How many challenges are remaining  
</details>

</blockquote>

</details>

<details>
<summary>home : ReviewInfo  </summary>

* Home team review info. Dataclass: [ReviewInfo](https://github.com/zero-sum-seattle/python-mlb-statsapi/blob/development/mlbstatsapi/models/game/gamedata/attributes.py)    

<blockquote>

<details>
<summary>used : int  </summary>

* How many challenges used  
</details>

<details>
<summary>remaining : int  </summary>

* How many challenges are remaining  
</details>

</blockquote>

</details>

</blockquote>

</details>

<details>
<summary>flags : GameFlags  </summary>

* Flag bools for this game. Dataclass: [GameFlags](https://github.com/zero-sum-seattle/python-mlb-statsapi/blob/development/mlbstatsapi/models/game/gamedata/attributes.py)

<blockquote>

<details>
<summary>nohitter : bool  </summary>

* If there is a no hitter in this game  
</details>

<details>
<summary>perfectgame :  bool  </summary>

* If there this game is a perfect game  
</details>

<details>
<summary>awayteamnohitter : bool  </summary>

* If the away team has a no hitter  
</details>

<details>
<summary>awayteamperfectgame : bool  </summary>

* If the away team has a perfect game  
</details>

<details>
<summary>hometeamnohitter : bool  </summary>

* If the home team has a no hitter  
</details>

<details>
<summary>hometeamperfectgame : bool  </summary>

* If the home team has a perfect game  
</details>

</blockquote>

</details>

<details>
<summary>alerts : List[]  </summary>

* Alerts  
</details>

<details>
<summary>probablepitchers : GameProbablePitchers  </summary>

* Home and away probable pitchers for this game. Dataclass: [GameProbablePitchers](https://github.com/zero-sum-seattle/python-mlb-statsapi/blob/development/mlbstatsapi/models/game/gamedata/attributes.py)

<blockquote>

<details>
<summary>home : Person  </summary>

* Home team probable pitcher. Dataclass: [Person](https://github.com/zero-sum-seattle/python-mlb-statsapi/blob/development/mlbstatsapi/models/people/people.py)

<blockquote>

<details>
<summary>id : int  </summary>

* id number of the person  
</details>

<details>
<summary>full_name : str  </summary>

* full_name of the person  
</details>

<details>
<summary>link : str  </summary>

* Link to person  
</details>

</blockquote>

</details>

<details>
<summary>away : Person  </summary>

* Away team probable pitcher. Dataclass: [Person](https://github.com/zero-sum-seattle/python-mlb-statsapi/blob/development/mlbstatsapi/models/people/people.py)

<blockquote>

<details>
<summary>id : int  </summary>

* id number of the person  
</details>

<details>
<summary>full_name : str  </summary>

* full_name of the person  
</details>

<details>
<summary>link : str  </summary>

* Link to person  
</details>

</blockquote>

</details>

</blockquote>

</details>

<details>
<summary>officialscorer : Person  </summary>

* The official scorer for this game. Dataclass: [Person](https://github.com/zero-sum-seattle/python-mlb-statsapi/blob/development/mlbstatsapi/models/people/people.py)

<blockquote>

<details>
<summary>id : int  </summary>

* id number of the person  
</details>

<details>
<summary>full_name : str  </summary>

* full_name of the person  
</details>

<details>
<summary>link : str  </summary>

* Link to person  
</details>

</blockquote>

</details>

<details>
<summary>primarydatacaster : Person  </summary>

* The official dataCaster for this game. Dataclass: [Person](https://github.com/zero-sum-seattle/python-mlb-statsapi/blob/development/mlbstatsapi/models/people/people.py)

<blockquote>

<details>
<summary>id : int  </summary>

* id number of the person  
</details>

<details>
<summary>full_name : str  </summary>

* full_name of the person  
</details>

<details>
<summary>link : str  </summary>

* Link to person  
</details>

</blockquote>
  
</details>


</blockquote>

</details>

<details>
<summary>livedata : LiveData  </summary>

* liveData of this game  
</details>



## Example output from MLB stats api endpoint

#### Mlb stats api Query:   
```https://statsapi.mlb.com/api/v1.1/game/534196/feed/live```

#### Equivelant with *python-mlb-statsapi*:   
```
import mlbstatsapi

mlb = mlbstatsapi.Mlb()

mlb.get_game(game_id = 534196)
```