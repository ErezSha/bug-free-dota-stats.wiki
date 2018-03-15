Welcome to the bug-free-dota-stats wiki!

### How to use the shuffler script:
* --help for inline help
* --shuffle <fileName inside data folder> : will shuffle the 2700 games to 700 validation and 2000 test.
* -valSize : Overrides the default 700 validation games to the specified amount.
* -testTo :  Overrides the default file name ("testGames.json") of where to write the test data.
* -validationTo : Overrides the default file name ("validationGames.json") of where to write the validation data.

Example:

python ./scripts/shuffler.py --shuffle parsedGames.json -valSize 800 -testTo foo.json -validationTo bar.json

will take 800 games, write them to "/data/bar.json" and rest of the games will write to "/data/foo.json"