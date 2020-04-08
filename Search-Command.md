# Search

**Search** is designed to look up bugs and fishes from Animal Crossing New Horizons in the _PostgreSQL_ database. The data file used in
the bot is called `data.csv`.

Any changes you would like to make to the data should follow the same format as the original file. Otherwise, you may edit the source files: `dataentry.go`, `search.go`, and `search_test.go`, to match your use case.  

## Commands

Command | Description
------------ | -------------
`?search [bug/fish name]` | Looks up an item from bug and fish database. Displays sell price, location, spawn time, and months available in both northern and southern hemispheres
`?search [hemisphere bug/fish]` | Lists all bugs or fish available for the current month - *Sorry time travelers!*

## Examples

* `?search emperor butterfly`
* `?search north bug`
* `?search south fish`

---

[![Image from Gyazo](https://i.gyazo.com/04739d11cc7849eefcec66328f112ac2.gif)](https://gyazo.com/04739d11cc7849eefcec66328f112ac2)

[![Image from Gyazo](https://i.gyazo.com/bf4631a23f08c71bb27bc5f25dad0453.gif)](https://gyazo.com/bf4631a23f08c71bb27bc5f25dad0453)