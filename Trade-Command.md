# Trade

**Trade** is designed to handle trades hosted by server members.

`trade` is used to list an item for trade. `offer` is used to submit an offer for an existing trade listing.

To prevent overloading, **trade listings are automatically deleted every four hours or so**. Trades can also be **closed by either the trade host, or an administrator with bot control**.

Server members are limited to **five** trade listings at a time.

## Commands

Command | Description
------------ | -------------
`?trade your message` | Creates a trade listing.
`?offer #### your message`| Posts an offer on a trade listing. #### = 4 digit trade ID number.
`?close trade ####` | Removes trade listing by host. #### = 4 digit trade ID number.
`?unregister trade ####` | Removes an offer on a trade listing. #### = 4 digit trade ID number.


## Examples
* `?trade Cherry Blossom Umbrella`
* `?offer 1234 Golden Toilet DIY`
* `?close trade 1234`
* `?unregister trade 1234`

---

[![Image from Gyazo]()

[![Image from Gyazo]()

[![Image from Gyazo]()