## Time in OpenRCT2

In OpenRCT2, the game logic is updated exactly 40 times per second, or every 25 milliseconds. This is called a **tick**.

Note that this is completely unrelated to the framerate: If the client manages to render more than 40 frames per second, it will use the extra frames to interpolate sprite movement for a smoother look.

Every month takes `2^14 = 16384` ticks to complete, no matter if it has 28 or 31 days. This equates to `2^14 ticks / month * 0.025 seconds / tick = 54 minutes 36.8 seconds / month`

![f4]

[f4]: https://chart.apis.google.com/chart?cht=tx&chl=\frac{2^{14}\:\text{ticks}}{\text{month}}\times\frac{0.025\:\text{seconds}}{\text{tick}}=\frac{54\:\text{minutes}\:36.8\:\text{seconds}}{\text{month}}
