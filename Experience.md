The _Experience_ type is commonly found when defining an _Affiliation_, _Background_, _Random Life Event_, or in the _Character Component_.  It is intended to represent an allocation of experience towards a specific _Stat_ or possible choice of _Stats_.  To this end all _Experience_ types contain a **Quantity** property which represents the allocation awarded by applying that _Experience_ object to the character.

The four main shapes an _Experience_ object can take as as follows:
```typescript
{ Kind: Statistic.Attribute, Attribute: Attribute.Strength, Quantity: 100 }
{ Or: [
    { Kind: Statistic.Attribute, Attribute: Attribute.Strength },
    { Kind: Statistic.Attribute, Attribute: Attribute.Dexterity}], Quantity: -50 }
{ Pick: { Count: 2, Options: [
    { Kind: Statistic.Attribute, Attribute: Attribute.Strength },
    { Kind: Statistic.Attribute, Attribute: Attribute.Dexterity},
    { Kind: Statistic.Attribute, Attribute: Attribute.Reflexes}], Quantity: 25 }
{ Set: { Options: [
    ...EnumMap(Attribute).map<Stat>(att => { return { Kind: Statistic.Attribute, Attribute: <Attribute>att, Limit: 200 }}),
    ...EnumMap(Trait).map<Stat>(trait => { return { Kind: Statistic.Trait, Trait: trait, Limit: 200 }}),
    ...EnumMap(Skill).map<Stat>(skill => { return { Kind: Statistic.Skill, Skill: skill, Limit: 35 }})]}, Quantity: 135 }
```
In addition to these four, there is also an optional property of **If**.  The **If** property can be applied to any _Experience_ and will be connected to a _Requirement_ type.  The value of the property is checked before its experience payload is applied and is only applied when the _Requirement_ is `true`.  A simple example of the **If** property can be seen below.
```typescript
{ Kind: Statistic.Attribute, Attribute: Attribute.Strength, Quantity: 100, If: { IsClanner: false } }
```
In this instance the _Experience_ will only apply when the **If** property evaluates to true, in this instance if they are not a clanner.

In this way _Experience_ is either: a `Stat`; an **Or** property containing an array of _Stat_ values; a **Pick** property, which has a **Count** and **Options** sub-properties where **Options** is an `Array<Stat>`; and finally a **Set** property which is similar in shape to a **Pick** but lacks a **Count** sub-property and instead often has a **Limit**.  The _Experience_ is rendered by its respective _Exp-Component_, for example: **Or** is rendered by the _OrExpComponent_.

Behavior of the **Or** component will display a dropdown which is populated with values as defined by the values in the array.  When a value is selected, the _Stat_ is combined with the **Quantity** to produce a valid singular _Experience_ entry which functions the same as if it was just the default `Stat & { Quantity: number }` shape.

The **Pick** component will display options like the **Or** but will restrict subsequent options from re-selected an already selected value, this is done another of times equal to the **Count** property.  If an entry appears more than once in the **Options** property for a **Pick** component then it will still be select-able in subsequent values until all usages are consumed.  The **Quantity** property is then applied to each selected values in sequence generating values of the default shape.

The **Set** component functions similar to the **Pick** component however instead of the **Quantity** property being applied to each value, it instead allows the user to specify how much from the total of **Quantity** to apply.  While the remaining **Quantity** is non-zero the user will be given a new choice from the **Options** property.  In this way its like a **Pick** but instead of declaring a **Count** it will take as many _Experience_ objects as needed to consume all of the allocated **Quantity**.  This can be combined with a **Limit** property which prevents more than the **Limit** being spend on a particular entry.  In the example, the `EnumMap(Skill).map<Stat>(skill => { return { Kind: Statistic.Skill, Skill: skill, Limit: 35 }})` means that any skill is a select-able option but no more than 35 can be spent on each selected **Skill**.  For example: if a player was using the **Set** above they might spend 30 and 35 on two different **Skill** options then use the remaining 70 on some combination of **Trait** or **Attribute** options.