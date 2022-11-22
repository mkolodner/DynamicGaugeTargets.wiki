I would have liked to include in this package a template flow for updating all the dashboardtargets once per day. But that flow has to be based on the subflows for each object. And you can't include one of those subflows in in the flow unless it's active, which means I would have to ship the subflow(s) active just to ship this scheduled flow. 

Instead, let me show you how to build your own flow that can update all the dashboardtargets in your org! Actually, we're going to build two versions, one for use on-demand and one that will be scheduled to run, probably once per day.

1. We'll build the on-demand version first. This is really a very simple flow:
![DashboardTarget_Run object updates flow](https://github.com/mkolodner/DynamicGaugeTargets/blob/6d740464c44e1f72d9d9aae7d07e715f2c9e817a/Wiki%20Images/DashboardTarget_Run%20object%20updates%20flow.png)
* Create a new auto-launched flow and name it DashboardTarget_Run_object_updates (or whatever you would prefer.)
* Add a Pause element. This step is not strictly necessary. But putting in this pause element ensures that the actual work of the flow (updating all the DashboardTarget records) is completed asynchronously and, therefore, is less likely to hit limits.
* Set the pause element to Always Pause flow - No Conditions
IMAGE HERE
* Then click on the RESUME EVENT tab and set that to resume at a specific time, with the base time being the start time of the flow interview, and the offset being 0 Hours.
IMAGE HERE
* Last, add the subflow (or subflows) that you have to run the dashboardtarget updates for each object. In the picture above I have just one object worth of subflows (Contact).
* If you think you might need it, you could add additional pause elements before some of those subflows.