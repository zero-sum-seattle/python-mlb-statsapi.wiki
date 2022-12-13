## Usage that returns Homerunderby objects

_To be added_

## Homerunderby Structure

**Attributes are expandable and collapsable - [Link to Homerunderby dataclass](https://github.com/zero-sum-seattle/python-mlb-statsapi/blob/development/mlbstatsapi/models/homerunderby/homerunderby.py)**


_To be added_


## Example output from MLB stats api endpoint

#### Mlb stats api Query:   
```https://statsapi.mlb.com/api/v1/homeRunDerby/511101```

#### Equivelant with *python-mlb-statsapi*:   
```
import mlbstatsapi

mlb = mlbstatsapi.Mlb()

mlb.get_homerunderby(game_id = 511101)
```