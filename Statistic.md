The _Stat_type is used in multiple locations in the project so clearly outlining how to create or define values for it seems important.

The general notion is that a stat has the following shape for example

```
{ Kind: Statistic.Attribute, Attribute: Attribute.Strength }
{ Kind: Statistic.Skill, Skill: Skill.Archery }
{ Kind: Statistic.Trait, Trait: Trait.Wealth }
```

The basic layout is that the **Kind** property uses the _Statistic_ enum as defined in src/app/utils/common.ts and the value of the enum then determines the name of the next property.  So _Statistic.Attribute_ means there will also be an corresponding property named _Attribute_ which is typed _Attribute_, which is an enum as outlined in the same file as above.  So in the above, the value would be _Attribute.Strength_.

The basic break down in the code is between Stats for Attributes (which are very simple), Skill (which can be complex), and Traits (which can be the most complex in certain cases).  As a general rule Skill Stats are always able to have an optional **Speciality** record, which is currently not supported.  Additionally some values of **Skill** may expect a non-optional property called **Subskill**.  A **Subskill** property has the type which is the enum corresponding to that skill or a string.  So for example, a `{ Kind: Statistic.Skill, Skill: Skill.Archery }` has no **Subskill** but `{ Kind: Statistic.Skill, Skill: Skill.Art, Subskill: '*' }` does.  Traits can become even more complex containing their own custom properties which are specific to that enum value, or reuse the **Skill** or **Attribute** property.  This means that usage of `'Skill' in stat` is not the property way to determine if _stat_ is a Skill, and instead `stat.Kind === Statistic.Skill` should be used instead.

In the case of the **Subskill** property there sometimes can be a special value which appears as a string value.  These values include: '\*', '\!'.  Both of these values indicate to the inner workings of the generator how to process a particular value.  Generally the '\*' can be thought of as the entry of 'any' in the rules.  For example `{ Kind: Statistic.Skill, Skill: Skill.Art, Subskill: '*' }` would display an entry for Art with an area for the user to fill in for declaring what the values of '\*' will be.  An invalid usage might be `{ Kind: Statistic.Skill, Skill: Skill.Acrobatics, Subskill: '*' } //THIS IS WRONG!` because the **Acrobatics** skill has an enum defined which declares its allowed substypes its type will expect a value for **Subskill**, but it may appear absent in certain intermediate steps.  To write a specific values of an **Acrobatics** skill instead it should be `{ Kind: Statistic.Skill, Skill: Skill.Acrobatics, Subskill: Acrobatics.FreeFall }` for example.