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
  * nPose uses the Name field to rez or delete primitives.

## Chain Commands:
|Command      | Syntax     |
| ----------- | -----------|
| [CHAINS_ADD](Home#chains_add)     |  `COPY\|item[\|item...]`      |
| [CHAINS_REMOVE](Home#chains_remove)    |`DEF\|keyword\|seat#=setting[\|seat#=setting]`                                |
| [CHAINS_CONFIG](Home#chains_config)    |`DEFAULTCARD\|ncName`                                |

## CHAINS_ADD

## CHAINS_REMOVE

## CHAINS_CONFIG


