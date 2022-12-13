## Usage that returns People objects

`get_people_id`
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

`get_person`
----------

Description: Return Person Object from Id

**Parameters:**


| Name       | Type      | Required | Description                         | Default
| ---------- | --------- | -------- | ----------------------------------- | -------
| `person_id`  | string/int| Yes      | Insert personId for a specific player, coach or umpire based on playerId. | 

`get_people`
----------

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


## People Structure

**People are expandable and collapsable - [Link to people dataclass](https://github.com/zero-sum-seattle/python-mlb-statsapi/blob/development/mlbstatsapi/models/people/people.py)**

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
* Person primary position 
</details>

<details>
<summary>pitchhand : PitchHand </summary>
* Person primary position 
</details>

<details>
<summary>batside : BatSide </summary>
* Person's BatSide 
</details>
