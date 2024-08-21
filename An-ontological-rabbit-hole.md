### Noun
**death** (_[countable](https://en.wiktionary.org/wiki/Appendix:Glossary#countable "Appendix:Glossary") and [uncountable](https://en.wiktionary.org/wiki/Appendix:Glossary#uncountable "Appendix:Glossary")_, _plural_ **[deaths](https://en.wiktionary.org/wiki/deaths#English "deaths")**)
1. The [cessation](https://en.wiktionary.org/wiki/cessation#English "cessation") of [life](https://en.wiktionary.org/wiki/life#English "life") and all associated processes; the [end](https://en.wiktionary.org/wiki/end#English "end") of an [organism](https://en.wiktionary.org/wiki/organism#English "organism")'s [existence](https://en.wiktionary.org/wiki/existence#English "existence") as an [entity](https://en.wiktionary.org/wiki/entity#English "entity") independent from its environment and its return to an [inert](https://en.wiktionary.org/wiki/inert#English "inert"), [nonliving](https://en.wiktionary.org/wiki/nonliving#English "nonliving") state. quotations ▼    
    _The **death** of my grandfather saddened the whole family._    
    1. [Execution](https://en.wiktionary.org/wiki/execution#English "execution") (in the judicial sense). quotations ▼        
        _The serial killer was sentenced to **death**._
        
2. (often [capitalized](https://en.wiktionary.org/wiki/capitalisation#English "capitalisation")) The [personification](https://en.wiktionary.org/wiki/personification#English "personification") of death as a (usually male) [hooded](https://en.wiktionary.org/wiki/hooded#English "hooded") figure with a [scythe](https://en.wiktionary.org/wiki/scythe#English "scythe"); the [Grim Reaper](https://en.wiktionary.org/wiki/Grim_Reaper#English "Grim Reaper"). quotations ▼    
    _When **death** walked in, a chill spread through the room._
    
3. (preceded by [the](https://en.wiktionary.org/wiki/the#English "the")) The [collapse](https://en.wiktionary.org/wiki/collapse#English "collapse") or [end](https://en.wiktionary.org/wiki/end#English "end") of something. quotations ▼    
    _England scored a goal at the **death** to even the score at one all._    
    1. ([figuratively](https://en.wiktionary.org/wiki/Appendix:Glossary#figurative "Appendix:Glossary"), especially followed by _of_-phrase) A cause of great stress, exhaustion, embarrassment, or another negative condition (for someone).        
        _This bake sale is going to be the **death** of me!_
        
4. ([figurative](https://en.wiktionary.org/wiki/Appendix:Glossary#figurative "Appendix:Glossary")) [Spiritual](https://en.wiktionary.org/wiki/spiritual#English "spiritual") [lifelessness](https://en.wiktionary.org/wiki/lifelessness#English "lifelessness").


## Problem
There are some problems with this seemingly simple thing:
1. Death isn't really something that happens through a single action. It is a consequence of bodily functions systemically failing due to various reasons. It can occur without warning or anticipation throughout the [[Flow-Unit-Organism|organism]] simulation - like from old age for example, or because of a complex avalanche of factors.
2. [[Flow-Unit-Mind|Minds]] will account for death only if witnessed - a `Mind` can't directly interface the main (the omniscient god-mode) flow.
3. Witnesses might have limited tools to decide if someone is dead. Their observational capabilities might be extended by tools (like a brain scanner), and every `Mind` can have different [[Flow-Trait-History|History]] of what happened. So we can't just check [[Flow-Trait-Health|Health]] directly - that's cheating! Instead, we should continuously probe the participators for their ability to perform the actions we associate with life (the verbs reflected by [[Flow-Unit-Organism|Organism]], which we can observe.

Let's observe the following `Mind History` sequence, perceived by an agent:
```js
// We saw something initiated the cannonball's continuous movement forward at time '1'
// with large magnitude - very dangerous to organisms
#cannonball move *200 @1 Force(forward)
//...4 units of time pass...

// The simulation just ticks without anything emitted until the cannonball hits the organism
// at time '5', which transfers a bit of kinetic energy to the organism, damaging its organs
// The following verbs are emitted through the simulation:
// 1. The cannoball hits the organism with a huge force
#cannonball touch*200 #organism
// 2. The cannoball deflects a bit according to the surface it hits
#cannonball move @5 Force(backward+up)
// 3. The organism suffers damage and moves depending on where the ball hits
#organism move @5 -Force(backward+up)
// 4. Other events might happen too, like sounds, particles, 
// verbal responses from the organism signaling pain, etc...
//...1 unit of time passes...
```

The simulation leads the organism to die @ time 6, but **we don't know that yet**. So how do we detect it?


## Realistic Detection
The detection of `death` will be registered on two occasions:
1. When the observer's `Mind` component updates its model of the surroundings
2. When an external force queries the observer's `Mind` about `death` in some way.

#### Via provocation
We can poke the organism with a stick (both figuratively and literally) and check its response (assume the organism is reachable, and that we are holding a stick). If the organism is alive, the simulation will respond with more than the initial push with a delay.
```js
#stick move @7 Force(forward)
//...1 unit of time passes...

// If dead, the organism just responds immediately with a ragdoll movement - no added effort
#organism move @7 Force(forward)

// If the organism was just sleeping, we would likely startle it, and it will jump
// thus adding a lot more energy to our initial poke, and react a bit slower than just
// an immediate transfer of kinetic energy, showing "aliveness"
#organism move *10 @8 Force(forward)
```

Here's another "poke" through a different verb:
```js
#me say @7 "Hey, are you alive?"
//...1 unit of time passes...
#organism say @8 "I respond, therefore I am!"

// Not responding will mean that the organism no longer supports the "say" verb. It wouldn't
// mean they're dead per se, but if we know the organism have failed other pokes in the
// past, then it might be just enough.
```

In any case, after a provocation has been dispatched, all we can do is just wait and observe.

#### Via observation
By sampling the state of the `organism` in various ways:
- has the `destroy` verb been called on it?
- is it actively fighting gravity by standing up? - usually depicted by a repeating `move` opposite to the direction of gravity. Undoubtedly, standing up is a very good indicator of life.
- is it breathing; can you hear a heartbeat; does your ECG display brain function? - all are observable actions produced by the `organism` unit.
- did it react to a "poke"? - simply log the last time the thing did any verb.
- has it been X years since its last action? - was the last thing they did way beyond the expected lifespan?
- is it buried underground in a coffin with a named gravestone on top? - basically, the `idea` of the thing has been `associated` with the idea of `death` already.
- does it smell funky? - olfactory cues.
- is its head missing; color is off; guts are spilled across the floor? - visual cues.
- and many, many more...

Detecting death is a whole science, and its definition has changed a number of times throughout our history. Remember in The Expanse, when Miller and Holden entered a room full of bodies and got a deadly dose of radiation in a split second, stating _"I think we just died"_. A `Mind` has to collect data about what leads to death, what are its symptoms - the idea will change throughout the `Minds` journey in time. And yet, they didn't die at the end, because they were able to make it to a health station - something that is possible only in a future where such tech exists.

Additionally, the ability to associate a visual trait with death is a high-level function. Small children and animals have trouble recognizing death when they see it (they often have no use for the idea either way). Usually they come to the conclusion much later due to (a priori known) bad smell, rigidity, lack of warmth, etc.
And even these can be considered high-level functions when we talk about the cellular world, where organisms are in constant tug of war due to their inability to be both _"away from the danger which made someone's juicy insides spill"_, while _"basking in the tasty glory of free food"_ at the same time.


## Realistic definition
So, having all these things considered, how do we define death? Since we're working on an ontology here, let's constrain ourselves to the modern day human definition only. Animals will likely just use a subset of the conditions we impose here. #todo

```js
##death = {
	##not(##stand(??))
	and
	##not(##breathe(??))
	and
	... // many more...
}

// "Is he dead?" - collect history of 'him' and test against our idea of death. If at least
// one of the branches passes, then we have a death.
// If 'he' is around and we have nothing more important to do - our mind will "poke" them
// automatically to update its representation, by provoking its way into a new 
// historical entry for the object (if it reacts in any way) - this will simply make
// the history more relevant.
##death(?.History.#he) != null

```


## Reductionistic definition and detection
Now, obviously, constantly surveying the environment for complex event patterns is costly. It is a task as complex as general purpose computer vision for self-driving cars. Hence, since we have complete control of the world simulation, we can reduce the problem by just emitting and detecting the emitted event:
```js
##death = ?.Events::Death
```

We must keep in mind, that this doesn't allow for lying or mistakes, which considerably reduces the variety and complexity of the world. We could approximate that by introducing chance at emitting/detecting. If you want a realistic handling, you can simply disable the events from `Mod-Life`.
