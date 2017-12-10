This plugin makes a distinction between "soft collisions" and "hard collisions."
This can be a bit confusing if you don't know the terminology.  In this case,
"hard collisions" are complete clipping of the player, meaning that one member
of a team cannot move, in whole or in part, through another player of that
team.  This acts like the two are on different teams.  "Soft collisions," on
the other hand, allow some clipping, or moving through, of team members, but
they get "pushed" slightly.  This is the default behavior of Team Fortress 2.

There is an issue with allowing hard collisions in that two members of a team
that are clipping when hard collisions are enabled will no longer be able to
move at all.  The only solution is to disable, and then re-enable.  If you find
this to be too disruptive for game play, set
`sm_jailbreak_warden_collisions_hard` to `0`; if that is not enough, please
feel free to contact me.

As a part of the plugin lifecycle, these things are enabled and disabled.
More specifically, there are a few things that enable clipping:

- Friendly Fire, regardless of the respective settings, will enable both
  soft collisions, and then hard collisions (there is a slight delay to help
  with the aforementioned issue).
- Hard collisions, regardless of the soft collision settings, will enable
  soft collisions at first, and then enable hard collisions after a slight
  delay, to help with the aforementioned issue.
