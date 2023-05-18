# This page is incomplete.

This page lists planned improvements, bug fixes, unresolved minor issues, and other things that may be changed in the near future. Already done things may be present in this list for convenience of comparing with the past list state, or not present.

This page is supposed to be updated once something is fixed or proposed to be improved, ~~but only the future decides whether it will be the case~~.

## Map queue

Map queue existed for a long time before, and allows to put maps into it so that if the queue is not empty, then the next played map is the one at the top of the queue, and when the game finishes, the queue pops one map out. Current development is focused on extending its abilities to map filters of various kind.

Allow pushing a custom map filter:
- [x] allowing only official/addon maps
- [ ] allowing only approved/not approved maps/other categories
- - [ ] Distinguish those categories
- - [ ] Do not consider all maps without `addon_` official
- [ ] allowing only a certain predefined subset of maps (e.g. touring)
- - [ ] Come up with a way to define the subsets of maps, karts, users, etc.
- [ ] allowing only available maps
- [ ] allow to specify if there should be track selection screen
- [ ] allow to specify whether the command should tell the map(s) or not
- [ ] combining the above in all possible combinations
- [x] Allow pushing a random map for any filter
- [x] Allow applying "select $n$ random maps from the result" to any filter
- [x] Allow excluding or including previously selected maps based on absolute or relative game number
- [ ] Allow excluding or including previously selected maps, but make it more efficient (for the cases like removing all previous maps)

- [x] (temporary) Allow pushing a random (addon) map without custom filters
- [ ] Get rid of temporary mechanisms

- [ ] Allow specifying max number of players for a map (as it is currently a part of filter code; is it really needed?)
- - [ ] Consider other things that could be specified when pushing into the queue

- [ ] Make a votable subcommand for voting for next track `/next` (for pushing a track into the queue?)
- [ ] When the mode is changed, change the queue in some way so that maps cannot be used in an incompatible mode (fixing #12 completely)
- - [ ] Consider different options: just skip the incompatible maps? or remove them instantly? or only when they are the next in the order? What if someone changed the mode accidentally?

### Default queue

If the regular map queue is empty, one would probably still like to apply a few map filters... and for that, a *default filter* could be made so that it's always applied. One could also want to apply different filters periodically, so probably it makes more sense to organize those default filters into a *default map queue* - so that it's only used when the regular, "manual" queue is empty.

- [ ] Add the default map queue

### Kart queue

The same as everything above but applies to karts.

- [ ] Allow forcing everyone to have the same kart
- [ ] Add kart queue
- - [ ] Come up with what to do if an addon is pushed, but it's not required and someone doesn't have it
- [ ] (?) Add default kart queue
- [ ] Integrate Kart elimination and the kart queue





## Command manager

Command manager is the main part of [#5](https://github.com/kimden/stk-code/pull/5). It allows all the commands to behave in a standartized way, to have common mechanisms of getting help, fixing typos, having votes, etc. Even though technically most of the commands' intrinsics are still located in server_lobby.cpp and currently the command manager only does some common functions for commands, it can later incorporate all the stuff in server_lobby.cpp related to commands.

- [ ] Implement subcommands (including typo fixing)
- [ ] Rewrite some commands to have subcommands: /queue show, /length check, ...
- [ ] Subcommands should be able to have different permissions
- [ ] Rework all command permissions
- [ ] Offer to copy the whole fixed command line when a local command is misspelled
- [ ] (Doubts) Show alias instead of actual command in the voting message if alias is used
- [ ] Fix "Pick one of -1 options using /1, etc., or use /0, or type a different command"

### Command proposals

#### Command categories

- [ ] Poll commands
- - [ ] How exactly should they work?
- [x] Auth commands

#### Single commands
- [ ] /randomnewplayers to assign GP teams to newly arrived players
- [ ] Remake /mute (if it isn't done yet)

### Voting

Voting could be seen in a few previously made fork versions, however, its possibilities can be extended greatly when there is a common manager for all commands, which allows 

- [ ] Allow to revoke any vote
- [ ] Allow to see the list of votes
- [ ] Spectators should have limited voting ability (a separate permission is needed for spectator voting)
- - [ ] It's unclear how to handle existing votes if a player moves into/out of the spectate mode

- [ ] (Is it happening now?) /vote without arguments somehow fails
- [ ] (Is it happening now?) When someone leaves for some reason it doesn't recount everything (or was it a different threshold?)

### Crown order and spectating

Crown order is different from the official version, partially due to different behaviour of /spectate command and a few inconveniences in the official implementation of hourglassed players (IIRC).

- [ ] Fix the situation when the spectators are ahead of non-spectators joining later in the crown order
- [ ] (Is it happening now?) Spectators may have problems unspectating (should have been resolved before in one of commits?)

### Typo fixer

- [ ] Typo fixer should only suggest available commands according to permissions

### Tournament and related stuff

Before #5, soccer tournaments were held in a separate mode, with own commands. But even if the PR isn't really related to it (except that the commands will have unified format, etc), some things that were previously handling similar things may be united. There are also some other things that could be useful to implement.

- [ ] (?) Allow choosing between tournament timer and tournament start button in ownerless case
- [ ] Generalize tournament to CTF
- [ ] Get rid of tournament specific things as much as possible





## Before the [#5](https://github.com/kimden/stk-code/pull/5) merge

- [ ] Remove unnecessary includes and comments
- [ ] Write the command manual (which would be in its greater part a copy of all /help messages)





## Documentation and comments

- [ ] Fix GP scoring description: 'empty for default' is not correct





## Miscellaneous

This contains issues that were listed long time ago and are unsorted. Sometimes it's even unclear from their formulation what they meant back then, but getting rid of them based on that would be strange. 

- [ ] Smart pointers don't really work correctly in some cases, causing a few crashes. (It's currently unclear whether it's only the fork's problem - IIRC the base version also suffered from it, but it needs more testing and more cases to say anything anyway).
- [ ] Compare update and handleCommand
- [ ] (Probably not server-side) Start timer for ownerless server should preferably behave as if spectators aren't regular players.
- [ ] Should `Please specify a correct number` etc. around line 2284 be like that or better just to have `error(context)`?

- [ ] Consider the possibility to make GP working in FFA mode (previous experience tells that small fixes are enough for clients to handle it) and soccer (even if the interface is kind of broken then). Probably it's for client side changes as they prevent useless crashes. Supposedly it doesn't work for CTF.