## Time in OpenRCT2

In OpenRCT2, the game logic is updated exactly 40 times per second, or every 25 milliseconds. This is called a **tick**.

> Note that this is completely unrelated to the framerate: If the client manages to render more than 40 frames per second, it will use the extra frames to interpolate sprite movement for a smoother look.

Every month takes 2^14 = 16384 ticks to complete, no matter if it has 30 or 31 days. This equates to 54 minutes 36.8 seconds real-time per in-game month:

![f_time_per_month]

As an OpenRCT2-year goes from March to October, one year lasts 2^14 * 8 = 131072 ticks, which is 54 minutes and 36.8 seconds of real-time:

![f_time_per_year]

Interestingly, a week in OpenRCT2 always lasts exactly a quarter of a month (and a fortnight lasts half of it).

[f_time_per_month]: https://chart.apis.google.com/chart?cht=tx&chl=\frac{0.025\text{%20seconds}}{\text{tick}}\times\frac{2^{14}\text{%20ticks}}{\text{month}}=6\text{%20min%20}49.6\text{%20sec}/\text{month}

[f_time_per_year]: https://chart.apis.google.com/chart?cht=tx&chl=\frac{0.025\text{%20seconds}}{\text{tick}}\times\frac{2^{14}\text{%20ticks}}{\text{month}}\times\frac{8\text{%20months}}{\text{year}}=54\text{%20min%20}36.8\text{%20sec}/\text{month}

## The GameDate API

The GameDate API is accessible via the global `date` object. It has the following properties:

- `date.ticksElapsed` is the total number of ticks that have elapsed since the beginning of the scenario. It starts at 0 and increases during gameplay (40 ticks per second, as explained above). It is persistent after saving and loading the game, i.e. after loading a saved game it will continue counting from where it stopped when it was saved.\
This tick counter is used to synchronize clients with a server. It is not linked to the in-game date. So, naturally, this counter is read-only and should never reset.
- `monthsElapsed` represents the total number of months that have elapsed. This equates to 0 at the beginning of the scenario, 1 in April Year 1, 8 in March Year 2, and so on. (This is different from what is stated in the API docs!)
- `yearsElapsed` is the total number of years that have elapsed. This always equates to `(monthsElapsed / 8)`.
- `monthProgress` indicates how far through the month we are between 0 and 65536. This is incremented by 4 each tick, so that it takes 16384 ticks to complete (see above).
- `day` is the day of the month from 1 to 30 or 31 (depending on the month). To be exact, it equates to `monthProgress * [days in the current month] / 65536 + 1`.
- `month` is the current month of the year from 0 to 7, where 0 is March and 7 is October. It is calculated as `monthsElapsed % 8`.
- `year ` is the current year starting from 1. It equates to `monthsElapsed / 8 + 1` or simply `yearsElapsed + 1`.

The two properties `monthsElapsed` and `monthProgress` together represent the current date of the scenario. They are the only properties that can be read **and** changed, while all other properties are read-only.

**Caution**: Currently, when a scenario is loaded and the plugin is initialised, the date will be some scenario-specific, non-zero date. Before the first game tick happens, the date will reset to 1st of March, year 1. So, even the first interval.tick hook will have the correct date.

## Examples

<details>
<summary>Log the current in-game date to the console:</summary>

 ```javascript
 var out = "Today is the ";
 out += date.day;
 switch (date.day) {
     case 1:
         out += "st";
         break;
     case 2:
         out += "nd";
         break;
     case 3:
         out += "rd";
         break;
     default:
         out += "th";
         break;
 }
 out += " of ";
 switch (date.month) {
     case 0:
         out += "March";
         break;
     case 1:
         out += "April";
         break;
     case 2:
         out += "May";
         break;
     case 3:
         out += "June";
         break;
     case 4:
         out += "July";
         break;
     case 5:
         out += "August";
         break;
     case 6:
         out += "September";
         break;
     case 7:
         out += "October";
         break;
 }
 out += ", year " + date.year;
 console.log(out);
 ```
</details>

<details>
<summary>Set the current date to 4th of July, year 3:</summary>

 ```javascript
 date.monthsElapsed =
     4 +        // July has the number 4
     8 *        // 8 months per year
     2;         // year 3 means 2 years are elapsed
 date.monthProgress =
     3 /        // 4th of July means 3 days are elapsed
     31 *       // 31 days in July
     (1 << 16); // progress ranges from 0 to 2^16=65536
 ```
</details>