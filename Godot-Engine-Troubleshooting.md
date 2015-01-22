Until there is a public Godot wiki that can be edited by the community I'll use this here temporary wiki to collect hints, do and don't, caveats.

As time passes, they may get fixed. If so, please edit this page :)

## Using print() for debug messages

Start Godot from command line with "godot -d" in order to see all print() output. The "Output" window in the editor does not always capture all of the output, which can be very confusing and misleading.

https://github.com/okamstudio/godot/issues/1287

## Playing Sounds in AnimationPlayer

* When working with a play track (playing a sound on a SamplePlayer by keyframe) make sure to use discrete mode instead of continuous, or your sound sample will be triggered every step of the animation.

## 3D Physics on RigidBody

* If using self.set_linear_velocity(vel) on a Rigid Body in its _fixed_process(), this overrides other physical forces like gravity.

* self.set_linear_velocity(vel) must be called in _fixed_process() right from the start when the script beginns running. If not, then physics seem to be suspended for that object and set_linear_velocity() shows no effect.
So it can't have an if that tests negative when the script starts, for example.
If you bump into that object with another object that you can control, then suddenly physics are working again and set_linear_velocity() shows an effect.

## Using PolygonPathFinder

If you'd like to use PolgonPathFinder from code, this [[PolygonPathFinder-Demo-GD-Script]] should help you get started.

## Inexplicable game crash on function call

See this issue: https://github.com/okamstudio/godot/issues/1040

Maybe this helps you prevent a crash that makes no sense.

## Suddenly no print() output in the console

Happens when printing inside a loop. If it's an endless loop or just very many iterations, all the print() calls inside the loop will never show.

(prior guess: Godot seems to have some kind of maximal output buffer and if you print more than it can hold, nothing is displayed on the console at all.)

** Debug Process Started **
** Debug Process Stopped **

This happens easily when printing messages in nested loops.

## Recursive references

Watch out for recursive references in your arrays or directories. This will lead to your game crashing when issuing such a var to print().