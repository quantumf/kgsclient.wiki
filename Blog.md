# 29 March 2016 

Still trying to get my head around the react update model. The idea that the parent app has to re-render the child component (passing in the updated data) when the parent is aware of changes seems bizarre to me.

It's been suggested that instead of doing a GET every second, I do a new GET every time a GET succeeds. That seems a better pattern, and seems to be what I recall being wms' advice anyways.

# 27 March 2016 - update 2

Made some progress. Dropped the grid for the time being because it was causing react conflict. There is no CDN deployment as far as I can tell, so until we move to npm, we're stuck wi the rising still.

Apart from that, using props rather than state, and figuring out how to re-render, seems to have done the trick.

# 27 March 2016 - update 1

So, in this version, I've sort of gotten the vague idea of react classes and components, but I'm still battling with the event model, not to mention how to handle the M part of MVC. 

The KGS json API is sort of under control, in that there is a 1 second polling loop for updates. Right now we're listening for user updates, and can add the new users to a structure, but to get the grid to listen to those updates seems challenging to say the least. I'm sticking to simple react right now, avoiding Flux, as well as other libraries. The only exception at this stage is the usage of the react datagrid.

We've also got to break apart kgs.html into distinct js files at some imminent stage.

# 27 March 2016 - initial release

This is an exercise in learning reactjs by tinkering with the KGS json api. My ambitions are limited, but if you find something useful here, that's great.