Welcome to the slimmemeter wiki!

Since a week I have 3 digital meters from Fluvious (Belgium): Electricity, gas and water.

As a computer geek and developer I really wanted to see this information in homeassistant which I already used for several other things.

After doing some research how to do this I chose to use the slimmelezer from https://www.zuidwijk.com/product/slimmelezer-plus/

I had several emotinal states with this adventure. Starting very fast with YES, it works, then with o wait, what about gas usage, it's saying NA (not available) then with water usage, hé it's totally not there... Reading all pages from https://www.zuidwijk.com/product/slimmelezer-plus/ and alot of comments written there to solve this, not understanding how you must use that configuration yaml file, trying stuff, thinking at a certain point that I broke the slimmemeter to hé wait, it can be done like this and wait oh that is how it works, until I got the AHA moment, it all works.

So I decided that I have to write down all this information that I gather in the last week because I am going to forget this and other people can for sure also use this information.

So this repo not only contains a couple of files to do the job, it is especially also a description about the smart meter, the slimmelezer module to read its data and send it to homeassistant and what I had to do to make it 100% work.

As already stated, I am from Belgium, so this is focused on the Belgium smart meter and especially the changes I had to do to make the water readout possible are only for Belgium, but I am sure there will be also alot of usefull information for people from other countries also to start with it.

So this is work in progress at the moment.