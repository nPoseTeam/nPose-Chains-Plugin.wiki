### Welcome to the nPose-Chains-Plugin wiki!

## Why another chains plugin when we already have one?
  * I and others have issues with the existing https://github.com/nPoseTeam/nPose-LM-LG-chains-plugin.
  * This chains plugin is specific to the nPose system such that it uses the nPose builds' chat channel and is specific to one build.  It will not cross-talk to another build.
  * This plugin is NOT LockGuard or Lockmeister compatible but you certainly can use their IDs.
  * This plugin allows us to set config parameters for each and every chain independently.
  * This plugin allows us to apply one setting to a csv list of chains (multiple chains) as well.
  * This plugin also allows us to change the built in parameters in a global way and applies to all chains, unless overridden.
  * This plugin works with only one script in each linked set (i.e. the main build for chain points that are part of the main, each cuff that would be temp attached).

## Things you need to know:
  * Each prim has one particle emitter, thus can only send one particle chain.
  * The Target prim does not use the particle emitter, thus can be the Target for multiple sender primitives. Sender primitives can also be Targets.
  * nPose uses the Description field to locate each Sender/Target primitive.
  * nPose uses the Name field to rez or delete primitives, not to draw chains.

**_NOTE: (THIS PLUGIN WILL NOT WORK OUTSIDE OF THE nPose SYSTEM.  IT IS USING THE UNIQUE CHAT CHANNEL THAT THE MAIN BUILD USES TO MESSAGE OTHER COMPONENTS WITHIN THE CHAINS SYSTEM.)_**

## Chain Commands:
|Command      | Syntax     |
| ----------- | -----------|
| [CHAINS_ADD](Home#chains_add)     |  `CHAINS_ADD\|sender~target[~sender~target...]`      |
| [CHAINS_REMOVE](Home#chains_remove)    |`CHAINS_REMOVE\|sender[~sender...]`                                |
| [CHAINS_CONFIG](Home#chains_config)    |`CHAINS_CONFIG\|[sender[~texture=rope[~xsize=0.5[~ysize=0.5...]]]`                                |
| [CHAINS_CONFIG](Home#chains_config)    |`CHAINS_CONFIG\|[sender,sender,sender...[~texture=rope[~xsize=0.5[~ysize=0.5...]]]`               |
| [CHAINS_CONFIG](Home#chains_config)    |`CHAINS_CONFIG\|*[~texture=rope[~xsize=0.5[~ysize=0.5...]]]`                                |

## CHAINS_ADD
This plugin is NO Lockguard or LockMeister compliant.  All this plugin cares about is that the ID's used are unique within the system.  This does not prevent the builder from using these compliant ID's if desired and it does not prevent using any ID's that are unique within the system.

When adding chains nPose needs to know which prim is the sender and which prim is the target.  Always the sender will be first followed by the target. for example:     
* `CHAINS_ADD\|rcuff~Ring_RW`     

In this case the sender will be the prim where the description contains the ID of `rcuff` and the target will be the prim where description contains the ID of `Ring_RW`.  
This command will look for more `sender~target` pairs and also add chains there as well.  for example:     
* `CHAINS_ADD\|rcuff\~Ring_RW\~lcuff\~Ring_LW\~rlcuff\~Ring_RL\~llcuff\~Ring_LL\~rightwrist\~leftwrist`      

Here we have 6 chains and all will be drawn.

## CHAINS_REMOVE


## CHAINS_CONFIG


