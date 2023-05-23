Each element shares the same properties, this page is a list of those properties and what they are used for.

**Table of Contents**
1. [Movement](#movement)
2. [Tracking](#tracking)
3. [Properties](#properties-1)
4. [Status](#status)
5. [Rendering](#rendering)



### Movement
| Identifier | Description |
| --- | --- |
| Position | Current position of an element within the matrix, updated each time an element is moved |
| LastPosition | Position of an element on the previous tick, updated before an element's `Step` method is called |
| LastDirection | Last direction an element moved in, updated during an element's `Tick` method |
| Velocity | Directional speed of an element, these numbers are used to calculate the likelihood an element will move in a given direction |

### Tracking
| Identifier | Description |
| --- | --- |
| Health | How much "damage" an element can take before expiring |
| TicksLived | How many simulation ticks an element has lived so far |
| Lifetime | How many simulation ticks an element will live before expiring, a value of -1 is unlimited |
| Active | If this element should be processed during the simulation update (currently unused) |
| ActedThisTick | If an element has already acted on its neighbors in the current simulation tick |
| SteppedThisTick | If an element has already had its `Step` method called in the current simulation tick |
| Settled | If a Powder is "settled", it won't move again until the space below it becomes empty or a neighboring element "unsettles" it (Powder only) |

### Properties
| Identifier | Description |
| --- | --- |
| Weight | How heavy an element is, heavier elements displace lighter elements |
| Gravity | How fast an element will fall, a negative value will cause it to float instead |
| Diffusion | How much horizontal "wiggle" a gas does during movement (Gas only) |
| Fluidity | How easily a liquid can spread horizontally (Liquid only) |
| Hardness | How resistant an element is to outside damaging forces such as burning, corrosion, or explosions |
| Bounciness | How much velocity is retained when colliding with another element during movement (velocity is multiplied by this number) |
| Friction | How much velocity is lost during movement when contacting a surface |
| AirDrag | How much velocity is lost during movement when free falling (in the air) |
| Dissolvable | How quickly an element will dissolve in water, a value of 0 will not dissolve |
| Temperature | How hot or cold an element is, also the starting temperature of an element |
| Flammable | How flammable an element is, a value of 0 is nonflammable |
| Explosive | How likely an element is to explode when on fire, a value of 0 is nonexplosive |
| ConductHeat | How efficiently an element conducts heat, a value of 0 is non-conductive |
| ConductElectricity | How efficiently an element conducts electricity, a value of 0 is non-conductive |

### Status
| Identifier | Description |
| --- | --- |
| OnFire | If an element is currently on fire, which will cause it to heat nearby elements and attempt to spread fire |
| Electrified | If the element is currently electrified, which causes it to heat nearby elements slightly and attempt to transfer its electricity |

### Rendering
| Identifier | Description |
| --- | --- |
| Color | The current color of an element, can be modified in various ways |
| BaseColor | The base color of an element, this never changes and is used as a base for color offsets |
| ColorOffset | The maximum amount of offset that can be applied to the BaseColor when applying an element's default color, used as a range (-ColorOffset, ColorOffset) |
| DoFireColor | If an element's color should be changed when it is on fire, only really used for `Fire` and `Lava`,  which are technically always on fire, to avoid overriding their color with fire colors |