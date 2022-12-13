## Usage that returns Gamepace objects

_To be added_

## Gamepace Structure

**Attributes are expandable and collapsable - [Link to Gamepace dataclass](https://github.com/zero-sum-seattle/python-mlb-statsapi/blob/development/mlbstatsapi/models/gamepace/gamepace.py)**


_To be added_


## Example output from MLB stats api endpoint

#### Mlb stats api Query:   
```https://statsapi.mlb.com/api/v1/gamePace?season=2018```

#### Equivelant with *python-mlb-statsapi*:   
```
import mlbstatsapi

mlb = mlbstatsapi.Mlb()

mlb.get_gamepace(season = 2018)
```