Most components can be broken down into one of three types: Timeline Components, Experience Components, and Other Components.  The general purpose here is to try and give a general explanation of when certain components are useful and how they interact.

# Timeline Components
These components are generally displayed in the center of the screen and will contain text and options for a user to select.  They will generally advance to the next stage once the current one is completed.  Examples of timeline components include: _newaff_, _random-life-event_, _stage0_, _stage1_, _stage2_, _stage3_, and _stage4_.  The _newaff_ and _random-life-event_ components are outliers among these kinds of components because they can happen at any, in the case of _newaff_; or every, in the case of _random-life-event_, of the numbered stages.  It is also important to note that _stage3_ is optional and that _stage3_ and _stage4_ are repeatable.  The data displayed in any of these sections is dependent on the current year during the character creation process.

## Stages
These are the Timeline Components which control the options that a user can select from.  When selected they will populate in the middle section above whatever is already there.  Each stage component will access its needed data from its respective timeline services like the _Backgrounds_ and _Affiliation_ services.  The stages go in numerical order from lowest to highest and represent the same named concepts as found in the **A Time of War** game manual.

### Stage 0
This stage contains the _default-exp_ component which handles populating the experience a user gets depending on their age.  During this stage the user selects an _Affiliation_ as well as a _SubAffiliation_.  This stage does not include a _random-life-event_ or _newaff_ component.

### Stage 1 & 2
These stages will advance the timeline a fixed amount that does not vary based on the selection.  During this stage the user can optionally select a _newaff_ and will have a _random-life-event_.

### Stage 3: Eductation
This stage is optional and potentially repeatable.  TODO: add more info

### Stage 4: Real Life
This stage is repeatable.  TODO: add more info

## Other Components
The _newaff_ component is an optional component that is displayed on stages 1 to 4.  When selected it will allow the user to pick a new affiliation which will apply to the character from that point on at the completion of the current stage.

The _random-life-event_ component is a required component that is displayed on stages 1 to 4.  The user will be given a random result of 2d6 and given flexible experience to spend.

# Experience Components
The experience components are how a user actually selects stats when building their character.  They come in 5 main flavors: _exp_, _or_, _pick_, _set_, and _star_.

## Exp Component
An _exp_ component takes a the following inputs: `Experience[]`, and an optional `{ Quantity: number, Options: Stat[] }`.  Internally the component will parse each of the `Experience` inputs and use either the _exp_ pipe to render the input or delegate to one of the follow components: _or_, _pick_, _set_, or _star_.  The optional parameter is used for populating flexible experience and is implemented via the _set_ component.

## Or Component
This component renders an html select box which is populated by its input parameters.  The user is able to make a single selection from the list.  The information is rendered via the _stat_ pipe.  This is useful when having a user make a single choice from a collection of options.

## Pick Component
This component is used to specify a user having to select some number of options from a list of choices.  Internally the component is rendered as iterative _or_ components with prior indexes disallowed.  Additionally if there is extra information that needs to be specified this component renders it as apart of this selection.  The _enlist_ parameter is used to flag if this should be displayed inside of an html `<li>` tag.

## Set Component
This component is used to assign up to some limit of exp towards the allowed choices.  When an option has zero exp assigned to it, it will be removed from the list.  If an option does not define a limit then the max value will be the remaining exp total.  The _enlist_ parameter is used to flag if this should be displayed inside of an html `<li>` tag.

## Star Component
This component is how the `*` value of selections like a subskill or the trigger on a compulsion are implemented.  They are an html text input.

# Other Components
TODO: write this