# Event

**Event** is designed to handle server-wide Animal Crossing New Horizons visitation gatherings. For example, discord members can set events to invite other server members when Saharah, Celeste, or Daisy Mae is on their island.

The **event** command requires two parameters: _limit_ and _msg_.

`limit` must be a number value between 1 to 20. It represents the max amount of queue individuals for your event.

`msg` is a short note to people planning on queuing for your event. `msg` notes cannot contain punctuation marks.

Both `limit` and `msg` values need to be enclosed in quotes. Using the `event` command with an _Event ID (Queue ID)_ will list the current queue for that event.

To prevent overloading, **events are automatically deleted every two hours or so**. Events can also be **closed by either the event host, or an administrator with bot control**.

## Commands

Command | Description
------------ | -------------
`?event saharah limit="#" msg="your message"`| Creates a visitation event for Saharah. # = Maximum number of visitors allotted by host (Max queue is set at 20).
`?event celeste limit="#" msg="your message"`| Creates a visitation event for Celeste. # = Maximum number of visitors allotted by host (Max queue is set at 20). "your message" (max character 50) = Type a message! *Preferably mention if there's an ongoing meteor shower or not.*
`?event diy limit="#" msg="your message"`| Creates a visitation event for a villager handing out a DIY. # = Maximum number of visitors allotted by host (Max queue is set at 20). "your message" (max character 50) = Type a message! *Preferably naming the DIY.*
`?event daisymae limit="#" msg="your message"`| Creates a visitation event for Daisy Mae. # = Maximum number of visitors allotted by host (Max queue is set at 20). "your message" (max character 50) = Type a message! *Preferably list price of turnips.*
`?event meteor limit="#" msg="your message"`| Creates a visitation event for an ongoing meteor shower. # = Maximum number of visitors allotted by host (Max queue is set at 20). "your message" (max character 50) = Type a message! *Preferably mention how long event will last.*
`?close event ####`| Removes event from listings. Only event host and administrators with bot control can manually remove event listings. Events will automatically be deleted after 2 hours. #### = 4 digit event queue ID number.


## Examples

1. `?event saharah limit="6" msg="white rose rug stormy night wallpaper castle flooring"`
2.  `?event celeste limit="2" msg="No meteor shower"`
3. `?event diy limit="4" msg="Cheri is handing out golden armor DIY"`
4. `?event daisymae limit="6" msg="Turnips on sale for 91 bells"`
5.  `?event daisymae limit="6" msg="Staying open for 1 hr"`
6. `?event 1234`
7. `?close event 1234`

---

[![Image from Gyazo](https://i.gyazo.com/5aaa469f6f0be587276ff65b0274e268.gif)](https://gyazo.com/5aaa469f6f0be587276ff65b0274e268)

[![Image from Gyazo](https://i.gyazo.com/d9dbb8e2293345ee4b1b91fd7024c33f.gif)](https://gyazo.com/d9dbb8e2293345ee4b1b91fd7024c33f)

[![Image from Gyazo](https://i.gyazo.com/676331ca091d7742cda8f4bcf624b93f.gif)](https://gyazo.com/676331ca091d7742cda8f4bcf624b93f)