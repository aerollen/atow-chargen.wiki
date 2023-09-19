The _Requirement_ type is commonly found when defining an _Affiliation_, _Background_, _Experience_, or in the Character Component. It is intended to represent a check which is performed to determine if something is valid or not.  These represent conditions which must eventually be true or ones which must be true at that specific moment in the process.  In general if its related to a _Stat_ then the condition will be checked at final steps of character generation.  To further customize and control this validation behavior there is an optional property of **Strict** which will override the default behavior.

The four main shapes a _Requirement_ object can take as as follows:
```typescript
//Requirements which are calculated against a stat
{ Kind: Statistic.Attribute, Attribute: Attribute.Willpower, Op: '>=', Level: 3 }
{ Kind: Statistic.Trait, Trait: Trait.Connections, Op: '>=', Exp: 150 }
//Requirements which are based on characteristics/character history
{ Stage: 1, Name: 'Nobility' }
{ Field: 'Journalist' }
{ Field: { Level: EducationType.Basic }}
{ Affiliation: 'Capellan Confideration'}
//Requirements predicates
{ IsClanner: false }
{ IsInner: true }
//Requirement expressions
{ Not: { Affiliation: 'Free Rasalhague' }}
{ And: [{ IsClanner: false }, { Field: 'Journalist' }, { Kind: Statistic.Trait, Trait: Trait.CombatParalysis, Op: '<=', Level: 0 }]}
{ Or: [{ Stage: 2, Name: 'Preparatory School' }, { Stage: 1, Name: 'Nobility' }]}
```
In addition to appearing as a **Prereq** property on an object, like _Affiliation_ or _Background_ for example, it can also appear inside of an **If** property, like an _Experience_ object.