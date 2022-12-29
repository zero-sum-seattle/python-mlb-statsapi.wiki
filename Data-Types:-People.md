## People Structure

**People are expandable and collapsable - [Link to people dataclass](https://github.com/zero-sum-seattle/python-mlb-statsapi/blob/development/mlbstatsapi/models/people/people.py)**

<blockquote>

<details>
<summary>id : int  </summary>

* People id 
</details>

<details>
<summary>link : str </summary>

* link to people endpoint
</details>

<details>
<summary>primaryposition : Position </summary>

* Person primary position. Dataclass: [Position](https://github.com/zero-sum-seattle/python-mlb-statsapi/blob/development/mlbstatsapi/models/people/attributes.py) 

<blockquote>

<details>
<summary>code: str </summary>

* code number of the Position 
</details>

<details>
<summary>name: str </summary>

* the name of the Position 
</details>

<details>
<summary>type: str </summary>

* the type of the Position 
</details>

<details>
<summary>abbreviation: str </summary>

* the abbreviation of the Position 
</details>

</blockquote>

</details>

<details>
<summary>pitchhand : PitchHand </summary>

* Person primary position. Dataclass: [PitchHand](https://github.com/zero-sum-seattle/python-mlb-statsapi/blob/development/mlbstatsapi/models/people/attributes.py) 

<blockquote>

<details>
<summary>code : str </summary>

* code number of the PitchHand 
</details>

<details>
<summary>descritpion: str </summary>

* description of the PitchHand 
</details>

</blockquote>

</details>

<details>
<summary>batside : BatSide </summary>

* Person's BatSide. Dataclass: [BatSide](https://github.com/zero-sum-seattle/python-mlb-statsapi/blob/development/mlbstatsapi/models/people/attributes.py) 

<blockquote>

<details>
<summary>code : str </summary>

* code number of the BatSide 
</details>

<details>
<summary>descritpion: str </summary>

* description of the BatSide 
</details>

</blockquote>
 
</details>

<details>
<summary>fullname : str </summary>

* full name of the Person
</details>

<details>
<summary>firstname : str </summary>

* First name of the Person
</details>

<details>
<summary>lastname : str </summary>

* Last name of the Person
</details>

<details>
<summary>primarynumber : str </summary>

* Primary number of the Person
</details>

<details>
<summary>birthdate : str </summary>

* Birth date of the Person 
</details>

<details>
<summary>currentteam : str </summary>

* The current Team of the Person 
</details>

<details>
<summary>currentage : str </summary>

* The current age of the Person 
</details>

<details>
<summary>birthcity : str </summary>

* The birthcity of the Person 
</details>

<details>
<summary>birthstateprovince : str </summary>

* The province of the birth state 
</details>

<details>
<summary>height : str </summary>

* The height of the Person 
</details>

<details>
<summary>active : str </summary>

* The active status of the Person 
</details>

<details>
<summary>usename : str </summary>

* The use name of the Person 
</details>

<details>
<summary>middlename : str </summary>

* The middle name of the Person 
</details>

<details>
<summary>boxscorename : str </summary>

* The box score name of the Person 
</details>

<details>
<summary>nickname : str </summary>

* The nickname of the Person
</details>

<details>
<summary>draftyear : str </summary>

* The draft year of the Person 
</details>

<details>
<summary>mlbdebutdate : str </summary>

* The MLB debut date of the Person 
</details>

<details>
<summary>namefirstlast : str </summary>

* The first and last name of the Person 
</details>
        
<details>
<summary>nameslug : str </summary>

* The name slug of the Person
</details>
        
<details>
<summary>firstlastname : str </summary>

* The first and last name of the Person 
</details>
        
<details>
<summary>lastfirstname : str </summary>

* The last and first name of the Person
</details>

<details>
<summary>lastinitname : str </summary>

* The last and first name of the Person
</details>

<details>
<summary>lastfirstname : str </summary>

* The last init name of the Person
</details>

<details>
<summary>initlastname : str </summary>

* The init last name of the Person
</details>
        
<details>
<summary>fullfmlname : str </summary>

* The init last name of the Person
</details>

<details>
<summary>initlastname : str </summary>

* The full fml name of the Person
</details>

<details>
<summary>fulllfmname : str </summary>

* The full lfm name of the Person
</details>

<details>
<summary>uselastname : str </summary>

* The last name of the Person
</details>
        
<details>
<summary>birthcountry : str </summary>

* The birth country of the Person
</details>

<details>
<summary>pronunciation : str </summary>

* The pronuciation of the Person's name
</details>

<details>
<summary>strikezonetop : str </summary>

* The strike zone top of the Person
</details>

<details>
<summary>strikezonebottom : str </summary>

* The strike zone bottom of the Person
</details>

<details>
<summary>nametitle : str </summary>

* The name title of the Person
</details>

<details>
<summary>gender : str </summary>
 
 * The gender of the Person
</details>

<details>
<summary>isplayer : str </summary>

* The player status of the Person
</details>

<details>
<summary>isverified : str </summary>

* The verification of the Person
</details>

<details>
<summary>namematrilineal : str </summary>

* The name matrilineal of the Person
</details>
       
<details>
<summary>deathdate : str </summary>

* The death date of the Person
</details>

<details>
<summary>deathcity : str </summary>

* The death city of the Person
</details>
        
<details>
<summary>deathcountry : str </summary>

* The death country of the Person
</details>

<details>
<summary>lastplayeddate : str </summary>

* The last played date of the Person
</details>

<details>
<summary>namesuffix : str </summary>

* The namesuffix of the Person
</details>

</blockquote>

## Usage that returns League objects

### `get_person`

Description: Return Person Object from Id

**Parameters:**


| Name       | Type      | Required | Description                         | Default
| ---------- | --------- | -------- | ----------------------------------- | -------
| `person_id`  | string/int| Yes      | Insert personId for a specific player, coach or umpire based on playerId. | 

### `get_people`

Description: Return list of all people for sport_id

**Parameters:**


| Name       | Type      | Required | Description                         | Default
| ---------- | --------- | -------- | ----------------------------------- | -------
| `sport_id`  | string/int| Yes      | Insert a sportId to return player information for a particular sport. For a list of all sportIds: http://statsapi.mlb.com/api/v1/sports | 1

**Other Parameters:**

| Name       | Type      | Required | Description                         | Default
| ---------- | --------- | -------- | ----------------------------------- | -------
| `season`  | string/int| Yes      | Insert year to return player information for a particular season. | 
| `gameType`   | string| Yes       | Insert gameType to return player information for a particular gameType. Find available game types at https://statsapi.mlb.com/api/v1/gameTypes | 

### `get_people_id`
----------

Description: Return Person Id(s) from fullname

**Parameters:**

| Name       | Type      | Required | Description                         | Default
| ---------- | --------- | -------- | ----------------------------------- | -------
| `sport_id`  | string/int| Yes      | Insert a sportId to return player information for a particular sport. For a list of all sportIds: http://statsapi.mlb.com/api/v1/sports | 1
| `fullname`   | string| Yes       | Search fullname | 
| `search_key` | string| No     | Search key | 'fullname'

**Other Parameters:**

| Name       | Type      | Required | Description                         | Default
| ---------- | --------- | -------- | ----------------------------------- | -------
| `season`  | string/int| Yes      | Insert year to return player information for a particular season. | 
| `gameType`   | string| Yes       | Insert gameType to return player information for a particular gameType. Find available game types at https://statsapi.mlb.com/api/v1/gameTypes | 

## Example output from MLB stats api endpoint

#### Mlb stats api Query:   
```https://statsapi.mlb.com/api/v1/people?personIds=605151```

#### Equivelant with *python-mlb-statsapi*:   
```python
>>> import mlbstatsapi
>>>
>>> mlb = mlbstatsapi.Mlb()
>>>
>>> player = mlb.get_person(player_id = 605151)
>>>
>>> print(player)
Person(id=605151, link=/api/v1/people/605151, primaryposition=Position(code='1', name='Pitcher', type='Pitcher', abbreviation='P'), pitchhand=PitchHand(code='R', description='Right'), batside=BatSide(code='R', description='Right'), fullname=Archie Bradley, firstname=Archie, lastname=Bradley, primarynumber=23, birthdate=1992-08-10, currentage=30, birthcity=Muskogee, birthstateprovince=OK, height="6' 4", weight=215, active=True, usename=Archie, middlename=N., boxscorename=Bradley, nickname=Crash Landing, draftyear=2011, mlbdebutdate=2015-04-11, namefirstlast=Archie Bradley, nameslug=archie-bradley-605151, firstlastname=Archie Bradley, lastfirstname=Bradley, Archie, lastinitname=Bradley, A, initlastname=A Bradley, fullfmlname=Archie N. Bradley, fulllfmname=Bradley, Archie N., birthcountry=USA, pronunciation=BRAD-lee, strikezonetop=3.549, strikezonebottom=1.627, gender=M, isplayer=True, isverified=True, uselastname=Bradley)
>>>
>>>
>>> player_id = mlb.get_people_id("Ty France")
>>> print(player_id)
[664034]
>>>
```