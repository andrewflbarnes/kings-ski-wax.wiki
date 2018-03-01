## CompetitionSetProvider
This page documents the CompetitionMatchProvider SPI which must be implemented to provide a way of creating the matches which must be run for a competition

### Clarifications
The SPI (and implementation) does/is
- define how competitions are run at the minimum level. As an example for Kings races, the SPI will define how the competition is run all sets (1, 2, knockouts) for a single division.
- stateless. To simplify and support this returned matches and sets are also stateless i.e. unique match and set IDs are not handled by the provider.
- provides a means for running a full competition. i.e. All matches required to be run are generated. When the final set of matches results are processed by the provider the results of the competition as a whole are returned i.e. the final positions of each team.

The SPI (and implementation) does not/is not
- track the progress of races. It is used to generate the matches which are required to be run for the competition.
- have context of any seeding strategies associated with

### Models
Team - defines a single Team

Match - defines a single competitive match
* `Team teamOne`
* `Team teamTwo`
* `String miniSet` (group under Kings terminology)
* `? winner`
* `String teamOneDsq`
* `String teamTwoDsq`

CompetitionSet - returned by the CompetitionSetProvider generate operations
* `String set`
* `List<Match> matches`
* `boolean finalSet` - identifies this set as the last in the competition
* `boolean additionalRaces` - identifies this set as being additional matches to the set which was just run

### SPI Operations (informational)
* `int getNumberOfSets(int numTeams)` - returns the number of sets this provider needs to generate to fully run a competition for the required number of teams.
* `List<String> getSetNames(int numTeams)` - returns the name of sets this provider needs to generate to fully run a competition for the required number of teams, from first (e.g. 1) to last (e.g. knockout)
* `Map<String, List<Match>> getSetStructure(int numTeams)` - returns a map of all sets this provider needs to generate to fully run a competition for the required number of teams. The key is the set name. Matches are dummy populated with names indicating which team will take that place (e.g. seed 1/winner miniset A/etc.)
* `int getNumberOfMatches(int numTeams)` - returns the number of matches this provider needs to generate to fully run a competition for the required number of teams.

### SPI Operations (generation)
* `CompetitionSet generate(List<Team> teams)` - returns the first set of matches. Teams MUST be provided in seeding order (highest first).
* `CompetitionSet generate(CompetitionSet competitionSet)` - returns the next set of matches to be run based on the results of the provided (previous) set. If the results of this set are ambiguous, unfinished or are such that further races must be run to determine the results then appropriate fields in the returned CompetitionSet are marked or an appropriate exception is thrown
* `List<Team> generateResults(CompetitionSet competitionSet)` - returns the results of the competition for a final set of races. The results are a list of teams returned in their finishing order (i.e. first is first, etc.)