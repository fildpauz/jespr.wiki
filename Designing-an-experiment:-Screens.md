The procedure of a JESPR experiment is as follows, where the obligatory items are marked with an asterisk (*).

* Title screen *
* Instruction screens
* Practice item screens
* Post-practice instruction screens
* Experimental item screens *
* Post-experiment instruction screens

The following sections explain how each of these items are described in the design file.

## Title screen *

As explained above, the title screen will be constructed automatically from the values give for `title` and the list of values for `investigators`.

## Instruction screens

Instruction screens are screens of static text which are displayed at the beginning of the experiment immediately after the title screen. In the design file, the screens are listed as an array of objects where each object has the following settings.

* `id` -- An identifier that will be used to identify the screen in the output file. The id must have a valid format (see specification further below) and be unique in the design file.
* `string` -- The text which is to be displayed as one screen. The text will be inserted into the screen exactly as is and may therefore contain minimal `html` mark-up. For example, `<p>`  can be used to mark paragraphs and `<br>` for line breaks. Furthermore, styling can be done with `<b>` for bold, `<i>` for italicized, and `<u>` for underlined text. [Note: At the moment, other `html` tags can be used, but this will be locked down in future versions of JESPR for security purposes.]

Instruction screens will be visible for the minimum amount of time specified in the `min-instruction-time` setting.

## Practice stimuli screens

Optionally, experimenters may want participants to go through a certain number of practice items before beginning the experiment. The `practice-stimuli` reference is the place to format these. The `order` value takes two options, either `fixed` or `random` and determines whether the set of practice stimuli will be presented in the order given, or randomized for each participant. The `items` value is simply an array of `item` objects, each describing one experimental stimulus item. Each item has the following settings (obligatory items marked with asterisk (*)).

* `id` * -- an identifier for this experimental item. The identifier must be unique and have the the following structure: (i) starts with a letter, (ii) ends with a letter or number, (iii) and has zero or more letters or numbers of symbols (`_`, `.`, `-` only) in the middle. For example, `item.5`, `s8`, and `my_Filler` are all valid. These identifiers will be used in the data output for quick identification of results.
* `string` * -- The stimulus to be presented on screen. Regions should be separated by a vertical bar; for example, `Every|good|boy|does|fine.` or `John hit Matt.|He was angry.` Most experiments have a particular region of interest. This can be highlighted in the design file with curly braces: `Every|good|boy|[does]|fine.` This has no effect on the presentation of the stimulus, but the position of all regions relative to the region of interest (i.e., an integer: 0 for the region of interest, negative integers for preceding regions and positive integers for following regions) will be included in the output results for easy analysis of results.
* `prompt` -- After each stimulus item, it is possible to give a follow-up prompt (e.g., a comprehension question or linguistic judgment). The prompt text will be displayed as plain text.
* `options` -- Together with the prompt, two response options will be presented. The `options` reference is an array of these option objects with the following parameters: `string` is the option to be displayed; `feedback-option` is the `name` value of the experiment-wide feedback-option defined earlier in the design file. The specified feedback-option will be shown when the respective option is selected by the participant. As an alternative to the experiment-wide feedback-option, feedback specific to the current item may be specified with `feedback` instead of `feedback-option`. In this case, the `text-color` may also be specified. If both a `feedback-option` and `feedback` are specified, the `feedback-option` will take precedence.
* `tags` -- An array of tags can be provided to each specific stimulus item. These tags are not displayed to participants, but are output in the results and can be used afterward for data analysis. For instance, the tags may identify certain experimental conditions or variables for post-hoc analysis.

## Post-practice instruction screens

After the practice items, there may be one or more further instructions before the experiment proper begins. These follow the same format and display conditions as _Instruction screens_ above.

## Experimental stimuli screens *

The experimental stimuli items can be defined as described above for the practice stimuli. However, these items can be organized into groups and then stimulus sets. For example, one experiment might might contain different stimuli sets that test different hypotheses.  And then each set may contain different groups that test different experimental conditions. For both the stimuli as a whole and for stimuli sets, the following options can be specified.

* `order` -- specifies whether the sets/groups should be presented in either a `random` or `fixed` order. The default value is `fixed*`.
* `merge` -- specifies whether the sets/groups should be merged or not. The default value is `false`. If `true` is specified, the given sets/groups will be merged with each other in a random manner.

The `order` and `merge` settings cascade downward.  That is, if only the stimuli-sets `order` setting is `random`, and none of the sets or groups are specified, `random` will be taken as the specified value.

Both `stimuli-set` and `group` should specify a `name` value. This name is not displayed to participants, but is output with the results. Thus, the name can specify certain experimental conditions or stimuli types (e.g., `filler`, etc.).  Thus, these names, in combination with the individual item `tags` make it possible to categorize the results clearly beforehand and enable rapid analysis of results afterward.

The specification for individual groups is as described for practice-stimuli above.

## Post-experiment instruction screens

After the experiment, there may be one or more final instructions or information to give the participants. These follow the same format and display conditions as _Instruction screens_ above.