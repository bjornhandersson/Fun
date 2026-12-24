# Fun

Side projects built to understand things, not to ship them. Each one takes something that
usually hides behind an abstraction and rebuilds it from the smallest piece that can be
explained.

## Projects

### [fruitfly](fruitfly/) — a tiny brain, one neuron at a time

A fruit fly simulated bottom-up from leaky integrate-and-fire neurons and synapses, nothing
else. No line says "if hungry, go to the banana"; the fly seeks the banana because two
smell sensors are cross-wired to two motors.

So far it smells its way to food, feels walls and turns away, latches a memory of being
stuck to break free, and beats its wings on a rhythm from two mutually inhibiting neurons.
A hover and a 3D flight were built, found to cheat, and deleted; the rule that behaviour
must be caused through neurons outranks a good demo. Runs live in a Godot viewer with the
world on one side and the neurons spiking on the other. C#.

## The common thread

Start from the primitive, not the framework. A small thing that is understood completely
beats a big thing that works for reasons nobody can follow.
