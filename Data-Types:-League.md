## Usage that returns League objects

_To be added_

## League Structure

**Attributes are expandable and collapsable - [Link to League dataclass](https://github.com/zero-sum-seattle/python-mlb-statsapi/blob/ef5c8bd1d59a30345ab6a70fa0aa6f5910489a9a/mlbstatsapi/models/leagues/league.py#L31)**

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

<details>
<summary>nameshort : str  </summary>

* Short name for the league  
</details>

<details>
<summary>seasonstate : str  </summary>

* State of the leagues season  
</details>

<details>
<summary>haswildcard : bool  </summary>

* Status of the leagues wildcard  
</details>

<details>
<summary>hassplitseason : bool  </summary>

* Status of the leagues split season  
</details>

<details>
<summary>numgames : int  </summary>

* Total number of league games  
</details>

<details>
<summary>hasplayoffpoints : bool  </summary>

* Status of the leagues playoff points  
</details>

<details>
<summary>numteams : int  </summary>

* Total number of team in league  
</details>

<details>
<summary>numwildcardteams : int  </summary>

* Total number of wildcard teams in league  
</details>

<details>
<summary>seasondateinfo : LeagueSeasonDateInfo  </summary>

* LeagueSeasonDateInfo attribue  
</details>

<details>
<summary>season : str  </summary>

* League season  
</details>

<details>
<summary>orgcode : str  </summary>

* Leagues orginization code  
</details>

<details>
<summary>conferencesinuse : bool  </summary>

* Status of the in use conferences of the league  
</details>

<details>
<summary>divisionsinuse : bool  </summary>

* Status of leagues divisions in use  
</details>

<details>
<summary>sport : Sport  </summary>

* What 'sport' this league is a part of  
</details>

<details>
<summary>sortorder : int  </summary>

* League sort order  
</details>

<details>
<summary>active : bool  </summary>

* Status on the activity of the league  
</details>


</blockquote>

## Example output from MLB stats api endpoint

#### Mlb stats api Query:   
```https://statsapi.mlb.com/api/v1/league?leagueIds=103&seasons=2018```

#### Equivelant with *python-mlb-statsapi*:   
```
import mlbstatsapi

mlb = mlbstatsapi.Mlb()

mlb.get_league(league_id = 103, seasons = 2018)
```