### How to use the shuffler script:
* --create : Takes a filename. Creates bogus data with default values.
* -dataSize : Takes integer. Number of games to create. Defaults to 10,000.
* -heroPoolSize : Takes integer. Number of hero ids to use as base hero pool. Defaults to 20.
* -desWinPer : Takes float. Desired win percentage of winning hero. Defaults to 0.9.

Example:

python ./scripts/main.py --create bogusData.json -dataSize 30

will create 30 bogus games with a hero pool of 20 and winrate of 90% for a specific hero id against another hero id.