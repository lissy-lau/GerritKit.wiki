## GUI Mode

## Console Mode
### Command-line Usage
```
usage: GerritKit.py [-h] [--console] [--ssh | --rest] [--debug | --quiet]
                    [--owner <USER>] [--status <STATUS>] [--project <PROJECT>]
                    [--branch <BRANCH>] [--query <QUERY>] [--server <SERVER>]
                    [--server-port <PORT>] [--username <USERNAME>]
                    [--password <PASSWORD>] [--columns <COL1,COL2,...>]
                    [--output <FILE>]
optional arguments:
  -h, --help            show this help message and exit
  --console             run in console mode
  --ssh                 using SSH APIs (default)
  --rest                using REST APIs
  --debug               verbose debug output
  --quiet               be quiet
  --owner <USER>        gerrit owned by <USER>
  --status <STATUS>     <STATUS> = open | reviewed | closed | merged |
                        abandoned
  --project <PROJECT>   gerrit in <PROJECT>
  --branch <BRANCH>     gerrit in <BRANCH>
  --query <QUERY>       user-defined <QUERY>
  --server <SERVER>     gerrit server
  --server-port <PORT>  gerrit server port
  --username <USERNAME>
                        login username
  --password <PASSWORD>
                        login password
  --columns <COL1,COL2,...>
                        query columns
  --output <FILE>       save to <FILE>
```
### Sample Command
```
GerritKit.py --console --server="codereview.qt-project.org" --user="lissy" --password="" --status="open" --branch="dev" --output="test.csv"
```
