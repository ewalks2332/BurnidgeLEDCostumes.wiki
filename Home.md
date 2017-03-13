Welcome to the BurnidgeLEDCostumes wiki!

This was a project that we worked on for and independent study. I wrote the bulk of this code while a classmate Edwin wrote the interrupt code to optimize it.

We used a high density neopixel strip with an arduino and an RC4 to finish this project. The RC4 triggers 2 interrupt pins to change the "cue" or just our int value that we pass into start show. This changes the current "cue" and will set each of the LED values to something new. The code also uses what is called an auto follow, were we don't wait for an interrupt and just move into the next cue. This is done by simply incrementing our cue value within a cue. Each cue either calls a function to provide a different look, or fades in or out of a previous or post look. One function is implemented, but not used, in case a user would want to change the rainbow cycle to cycle through 3 colors in the same way.

More information and photos can be found at my tumblr.

Tumblr: https://www.tumblr.com/blog/ewalker23/