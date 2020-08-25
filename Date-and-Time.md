## Time in OpenRCT2

In OpenRCT2, the game logic is updated exactly 40 times per second, or every 25 milliseconds. This is called a **tick**.

Note that this is completely unrelated to the framerate: If the client manages to render more than 40 frames per second, it will use the extra frames to interpolate sprite movement for a smoother look.

Every month takes `2^14 = 16384` ticks to complete, no matter if it has 28 or 31 days. This equates to `2^14 ticks / month * 0.025 seconds / tick = 54 minutes 36.8 seconds / month`

![f4]

[f4]: https://latex.codecogs.com/gif.download?%5Cfrac%7B2%5E%7B14%7D%5C%3A%5Ctext%7Bticks%7D%7D%7B%5Ctext%7Bmonth%7D%7D%5Ctimes%5Cfrac%7B0.025%5C%3A%5Ctext%7Bseconds%7D%7D%7B%5Ctext%7Btick%7D%7D%3D%5Cfrac%7B54%5C%3A%5Ctext%7Bminutes%7D%5C%3A36.8%5C%3A%5Ctext%7Bseconds%7D%7D%7B%5Ctext%7Bmonth%7D%7D
