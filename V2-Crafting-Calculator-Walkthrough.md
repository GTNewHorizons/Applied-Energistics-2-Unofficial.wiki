
# High level overview

The V2 Crafting calculator is a complete rewrite of the ancient ae2 crafting calculator by eigenraven. The antique design was poorly understood by anyone on the team, making bugfix to it extremely difficult let alone any improvements. The new code operates under a simple principle of *iterative search on crafting recipe tree*. The algorithm is structured in a way that it looks like a recursive algorithm converted to an iterative one using explicit state management via a on heap stack.

Crafting calculator is divided into multiple major components. 

* `CraftingJobV2` is a wrapper around everything else to provide an interface akin to the old ae2 crafting calculator.
* `CraftingContext` controls the crafting calculating process and provides a few utility functions.
* *Crafting tasks* are concrete means of acquiring some particular item (or fluid). 
* *Resolvers* provides *crafting tasks* depending on the current network content.
* `CraftingRequest` encapsulates a concrete request for some item. It tracks both what is requested and how many more of it need to be acquired.
* `RequestInProgress` is a tuple of `CraftingRequest` and *candidate crafting tasks that has yet been pushed onto the active crafting task queue of the context.


Sometimes throughout the code base both *Crafting tasks* and *Resolvers* are represented using the word *resolver*. This ambiguity is possibly due to how most resolvers would always provide exactly one crafting tasks for any given crafting request. When in doubt, look at the type of variable/return value. If it's an instance of `CraftingTask` then it's *Crafting tasks*, otherwise it'd be *Resolvers*. For the most time it'd be *Crafting tasks*.

Now, to put these pieces together: 
* When a newly created CraftingRequest is added to a crafting context, the context will ask each resolver to provide as many crafting tasks as this resolver can, then combine this task list and CraftingRequest itself to one instance of 
* CraftingJobV2 would recieve an allowed simulation budget from `TickHandler` and continously call CraftingContext's doWork() method, which will in turn tell the crafting task sitting at the head of the queue to do something, until either the budgeted time runs out or the crafting context tell it the simulation has finished. 

# Type of resolvers/crafting taskss

While nothing forbids a single resolver from providing different type of tasks, in practice each resolver provides exactly one type of crafting tasks. These resolvers (Excluding the special CheckOtherResolversTask, which doesn't really have a priority) are listed in the priority they are tried from most prioritized to least. AE2FC will probably provides a few more resolver, but let's keep it simple for now.

## CheckOtherResolversTask

This special crafting task does not have a corresponding resolver. This technical crafting task is inserted to task queue directly by the CraftingContext upon recieving every new crafting request (*). It has minimal actual crafting logic attached to it. Instead, this crafting task functions as a callback into CraftingContext to give it an opportunity to inspect the RequestInProgress and determine what to do next. Depending on how many candidate tasks are left and how many more item needs to be acquired, it can have different behaviors.

* No more items needed: return SUCCESS and bail out.
* More items needed. At least 1 candidate crafting tasks left: Queue next candidate task. Keep current instance in the queue. Returns NEEDS_MORE_WORK.
* More Items needed. No candidate crafting tasks left: Return FAILURE. 

*: Theoretically, such a technical task will not be inserted if a crafting request has only 1 candidate crafting task right at the beginning, but in practice this never happens.

## ExtractItemResolver

This resolver always provides one crafting task for any crafting request. That task will try to fulfill the crafting request by extracting it from ME network. There are special handling in constuctor of CraftingJobV2 to ensure this task is not used to fulfill the root crafting request.

## SimulateMissingItemResolver

This resolver fulfills the crafting request by simulating its existence. That is, if a crafting request (or subrequest) is fulfilled via this resolver, it is shown as red in crafting plan screen. This resolver are only activated under simulation mode.

## EmitableItemResolver

This resolver fulfills the crafting request by turning a a level emitter with crafting cards set to "Emit to craft" mode.

## CraftableItemResolver

This resolver fulfills the crafting request by invoking one of the patterns provided by a crafting machine, e.g. patterns in ME interface, ME Crafting Bus. It can creates subtasks. Patterns from network will be pushed out in the ascending order of priority of interface plus slot index. Additionally, under the right condition, it will provide a fake crafting task using the highest priority pattern that allows simulation.

// TODO: Explain how recursive patterns and complex workbench recipes are handled

## IgnoreMissingItemResolver

This resolver fulfills the crafting request by "Assume items will be added into the system later". This one is very similar to SimulateMissingItemResolver but will only be activated when user turns on ignore missing mode.

# General crafting tasks behaviors

Every time crafting context tells crafting tasks to do something, it will do its business logic and return in one of the following ways

* NEEDS_MORE_WORK and Yields a number of new sub crafting requests to process. CraftingContext would then consult resolvers to provide crafting tasks for these subrequests, then __prepend__ its tasks to the head of current task queue while keeping the rest of exsiting task queue unchanged. CheckOtherResolversTask will be inserted by crafting context as usual.
* SUCCESS. This indicates the task has completed in a way that crafting context should dequeue this task and then complete this calculating cycle normally and return control to simulation control. 
* FAILURE. This indicates the task has determined the crafting calculation cannot proceed whatsoever and should be terminated early.
* NEEDS_MORE_WORK but no new tasks to process. This indicated the task still has more to do and CraftingContext will not alter the current task queue. In practice, __this never happens__, but technicall it's possible.

# Step by step walkthrough

At the start of any crafting request, there is one and only one IAEStack requested. Therefore it's our start of recipe search. From there, we look through a list of possible type of patterns (called *resolvers*), e.g. level emitter with crafting cards, patterns in ME interface. These resolvers would return a list of possible ways to craft it (called *crafting tasks*), or empty if this type of pattern that provides the requested item is not found in current network. This populates the initial task queue for the crafting calculator. It's important to note two things

1. Resolvers are ordered by the order of priority. Crafting tasks from higher priority resolvers are tried first. This priority is a hardcoded one that cannot be altered after compile, not like it makes sense to change it at all.
2. Not all tasks are immediately pushed into the task queue. Only the one with greatest priority is pushed. Following it would be a special crafting task **CheckOtherResolversTask**. See above for more information on this task.

With the initial tasks in place, we start our *iterative search*. For each calculating cycle, CraftingContext would pick the head of the queue and tell it to do work. The task can resolve in a number of ways as listed before.

Now, let's elaborate on NEEDS_MORE_WORK because this is the only complicated one. This resolution is only possible by crafting tasks that actually invokes a crafting pattern. Crafting tasks will create subrequests for each of the ingredients in its associated pattern (*). Each subrequest will go through a process identifical to how we populated the initial task queue.

## A rundown of an actual crafting process (that failed)

Points illustrated
1. How subrequests work. 
2. Crafting pattern failover

## Initiating stage

Suppose we are to craft an item and this item has a pattern requiring 4 redstone dust, 20 iron ingot and 1 bedrock. This will create some crafting tasks, and the most important crafting task would be the one that invoke this pattern. This task will unconditionally create 3 subrequests, 1 for 4 redstone dust, 1 for 20 iron ingot and one for 1 oak log. It will then return control to CraftingContext, telling it 3 new subrequest has been created. 

*: recrusive patterns (the same item occurs both in input and output) and complex workbench patterns (one that leave empty buckets behind) has radically different code path and will create more subrequest than an ordinary non-recursive processing pattern, but the general idea remains the same. TODO: describe how these two work.

```
INITIAL TASK QUEUE:
┌─────┬─────┐
│ b1R │ xR  │
└─────┴─────┘
   ↑
 Front

AFTER b1R did some work:
┌─────┬─────┬─────┬─────┬─────┬─────┬─────┬─────┐
│ a1A │ xA  │ a1B │ xB  │ a1C │ xC  │ b1R │ xR  │
└─────┴─────┴─────┴─────┴─────┴─────┴─────┴─────┘
   ↑ 
 Front

LEGEND:
Each task is denoted with 2 letter and optionally 1 number.
lower case letter denotes which resolver this task comes from. special resolver CheckOtherResolversTask is denoted using letter "x".
the number shows the index number if the resolver might yield multiple tasks.
upper case letter denotes which item this task is crafting. root of crafting request is denoted using letter "R". 
```

## Acquiring 4 Redstone

b1R is the crafting task we just mentioned, notice how it is still on the task queue after it has did some work. a1A, xA are for acquiring 4 redstone dust. a1B, xB are for acquiring 20 iron ingot. a1C, xC are for acquiring 1 bedrock. Now, after these new tasks are pushed onto the taskq ueue, control will return from CraftingContext to CraftingJobV2. When CraftingJobV2 has determined it's time to do more work, CraftingContext will now ask a1A to do work, depending on what that task is, it will either resolve itself, or create new subrequest. Assuming a1A is a extract from network task and it is only able to extract 2 redstone dust from the network, it will decrement the amount of redstone dust to acquire to 2. Then, when crafting task ask xA to do work, it sees that its associated subrequest still needs 2 more redstone dust, it will push b1A onto task queue. xA will remain in place since it would return NEEDS_MORE_WORK, so crafting context won't dequeue it even if it has just done work.

```
AFTER a1A finishes:
┌─────┬─────┬─────┬─────┬─────┬─────┬─────┬─────┐
│ b1A │ xA  │ a1B │ xB  │ a1C │ xC  │ b1R │ xR  │
└─────┴─────┴─────┴─────┴─────┴─────┴─────┴─────┘
   ↑ 
 Front
```

Notice how a1A is gone and b1A is now in its place.

Similar to b1R, b1A will invoke some concrete patterns to fulfill the need to acquire 2 redstone (since 2 redstone is already fulfilled by extracting from network storage, i.e. what a1A was doing) and the whole process of how b1R pushed through a1A to xC will happen again, except perhaps for a different set of items. We will not discuss this in detail any more since it's identical. Let's assume b1A, after many layers of recursion, managed to craft enough redstone dust to fulfill the subrequest created by b1R, in fact, it crafted so many that it *overflows*. It crafted 4 redstone dust instead of the 2 requested. The overflowing 2 redstone dust will be stored in a special inventory for byproducts. This byproduct inventory is managed by CraftingContext and any future request for redstone dust will prioritize extracting from this inventory instead. Now, with the crafting completed successfully, b1A will return SUCCESS and thus CraftingContext will dequeue it and ask xA to do some work. Since the subrequest for 4 redstone has been fully fulfilled, xA will not queue any more candidate tasks listed in RequestInProgress. Instead, it will just dequeue itself and tell the crafting context to carry on.

```
AFTER b1A and xA finishes:
┌─────┬─────┬─────┬─────┬─────┬─────┐
│ a1B │ xB  │ a1C │ xC  │ b1R │ xR  │
└─────┴─────┴─────┴─────┴─────┴─────┘
   ↑ 
 Front
```

## Acquiring 20 Iron Ingot

Now, when resolving B (i.e. 20 iron ingot) we will discuss another case that needs some attention. This time, we aren't able to extract any iron ingot from the storage, so a1B finished with SUCCESS but did not actually do anything useful. Now, like in previous case, b1B is pushed. 

```
AFTER a1B finishes:
┌─────┬─────┬─────┬─────┬─────┬─────┐
│ b1B │ xB  │ a1C │ xC  │ b1R │ xR  │
└─────┴─────┴─────┴─────┴─────┴─────┘
   ↑ 
 Front
```

This pattern crafts 8 iron ingot from 8 iron ore and 1 coal, so it creates 1 subrequest for 24 iron ore and 3 coal. After all these subrequests were simulated, the network is only able to acquire 24 iron ore (whether it's crafted, emitted or extracted from storage doesn't matter) and 2 coal. b1B is coded to craft as much as possible, i.e. craft 16 iron ingots from 16 iron ore and 2 coal, but in subrequest we already simulated that 24 would to be extracted. This means we would have 8 more iron ore requested than we can process. What should we do to this surplus?

Obviously, we will need to shrink the crafting plan. Here is what `partialRefund()` comes into play. CraftingRequest will track what crafting tasks were used to fulfill this request. If it was later determined that we don't actually need that many, partialRefund will be called to cancel some of the scheduled crafts. How this cancel would happen depends on the type of crafting task. For extraction task, it means the expected item to extract will be reduced. For tasks invoking a crafting pattern, it means the pattern will be invoked less times and it will recursively cancel some of its subrequests as well.

`partialRefund` is good and all, calling it with correct argument will shrink the crafting plan to 16 iron ore and 2 coal, and b1B will make 16 iron ingot and return with a status of SUCCESS, but we still need our 20 iron ingot to finish b1R, i.e. we are still 4 ingot short of the requriement. xB sees this, and see the subrequest still have more to go, it will enqueue next task b2B

```
AFTER b1B and xB finishes:
┌─────┬─────┬─────┬─────┬─────┬─────┐
│ b2B │ xB  │ a1C │ xC  │ b1R │ xR  │
└─────┴─────┴─────┴─────┴─────┴─────┘
   ↑ 
 Front
```

The pattern associated with b2B has lower priority, thus it was tried later. This pattern, unlike b1B, is able to satisfy the rest of requirement of iron ingot. It will return with a status of SUCCESS. xB will also return SUCCESS since its associated subrequest has been completed. 

Notice how the crafting task of iron ingot is now distributed between two patterns with different priority. This failover behavior allows the crafting patterns to complement each other depending on player's choice of acquiring materials.

## Acquiring bedrock

Now, it's time to look at a1C to acquire 1 bedrock.

```
AFTER b2B and xB finishes:
┌─────┬─────┬─────┬─────┐
│ a1C │ xC  │ b1R │ xR  │
└─────┴─────┴─────┴─────┘
   ↑ 
 Front
```

Now the problem arises, a1C cannot find any bedrock in network storage. xC tries next task, it now pushes special task c1C. 

```
AFTER a1C and xC  finishes:
┌─────┬─────┬─────┐
│ c1C │ b1R │ xR  │
└─────┴─────┴─────┘
   ↑ 
 Front
```

Notice how there is no more xC. xC sees c1C is the last candidtae task left for this subrequest, it will **not** try to push another instance of itself again. c1C is from SimulateMissingItemResolver. However, since we aren't simulating, this task won't do anything at all. This task will just return with a status of SUCCESS and not do anything (for now).

```
AFTER c1C finishes:
┌─────┬─────┐
│ b1R │ xR  │
└─────┴─────┘
   ↑
 Front
```

Now, after so many steps in the subrequests, the control has returned to b1R. It notices that it has sent subrequests before, so it goes to another code path. The old code path is the one that creates subrequests, and the new code path will evaluate how much of the subrequests are fulfilled. It sees that one of the subrequest is left completely unfulfilled, it will now calls `fullRefund()`. Similar to `partialRefund()` but to next level, this will recursively cancel all subrequests completely: simulated extraction will be canceled, crafting will be reverted, etc..

```
AFTER b1R finishes:
┌─────┐
│ xR  │
└─────┘
   ↑
 Front
```

What now? the only pattern is that one using bedrock, and we have absolutley no trace of bedrock whatsoever, xR, now, however, pushes one last task it can find in the RequestInProgress

```
AFTER b1R finishes:
┌──────┐
│ b1R' │
└──────┘
   ↑
 Front
```

b1R' is almost exactly the same as b1R, but with `allowSimulation` set to true, i.e. enable simulation. This task will create the same task tree similar to the old b1R, but all subrequests will have simulation enabled, leading to all tasks of type SimulateMissingItemResolver servicing these request to be activated. Both b1R and b1R' are created by CraftableItemResolver. CraftingContext will not create automatic simulation-enabled clone. 

Let's fast forward a bit to the point where in this new subtree we need bedrock.

```
AFTER a1C' and xC' finishes:
┌──────┬──────┐
│ c1C' │ b1R' │
└──────┴──────┘
   ↑ 
 Front
```
c1C' is like the old c1C. It's also of type SimulateMissingItemResolver. We are again in a situation that we need 1 bedrock and a) we cannot get it from the storage b) we cannot craft it via a pattern. This time however, since simulation is enabled, SimulateMissingItemResolver will be activated to provide whatever item that is needed. Stuff will be conjured out of thin air for the sole purpose of simulation.  c1C' will provide 1 bedrock to the subrequest and return SUCCESS. It will also mark this CraftingContext as simulated, i.e. it's lacking ingredients. This will block the start of this request on the user interface.


## Recap

This is a complicated example. We explored the details of how an item that takes 4 redstone, 20 iron ingot and 1 bedrock would be simulated. Each ingredient is selected in a way to illustrate a different feature of crafting calculator

1. Redstone demonstrate how would normal, satisfiable request are handled.
2. Iron ingot demonstrate how V2 calculator would use partialRefund to cancel part of the subrequest, in case the demand has been reduced due to a insufficiency in later subrequests
3. Bedrock case demonstrate how V2 calculator would behave when the crafting request is simply not fulfillable