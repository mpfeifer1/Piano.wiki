Regular expression syntax is very wrong, this is very tentative and I'll be doing a lot of revisions.
-Nathan
```
Grammar:

Rest = --

Instrument = [A-Za-z]+ // Will define specifics later

Tempo = [0-9]+(:(1|2|4|8|16|32|64|128|256|512):[1-9][0-9]*:[1-9][0-9]*:[0-9]+)* // Beats per minute for the assumed whole measure (:optional tempo change division:starting division:ending division:resulting tempo)*

Pitch = \{"Pitch" ([21-108]|(([ABDEG](b|#)?|[CF]#?)[0-10])):Instrument\} // Given in MIDI note range or C0-C10 scientific pitch notation (Possibly Hz notation)

Chord = \{"Chord" Pitch(:Chord)*:(t|f)\}

Tie = \{"Tie" Chord:[0-9]+\}

Tuple = \{"Tuple" [1-9][0-9]*:(Tie|Chord|Rest)+\}

Measure = \{"Measure" [1-9][0-9]*:(1|2|4|8|16|32|64|128|256|512):\{((Tuple|Tie|Chord|Rest):(1|2|4|8|16|32|64|128|256|512):(1|2|4|8|16|32|64|128|256|512):[1-9][0-9]*)*\}:Tempo\} // Beats per measure:division that gets the beat:((Technically optional, assumed Rest if not given)Note structure:Division length:Starting division(i.e. starts on an 8th note):Number of starting division(i.e. starts on 3rd 8th note from start of measure)):Tempo

Phrase = \{"Phrase" ((t(:(Measure|Rest|Phrase))*(:(Measure|Rest|Phrase))*)|f)(:\{(Measure|Rest|Phrase))+\}\} // Specify if repeated, if repeated give optional 1st and 2nd endings. Doesn't cover repeats that don't start on measure line.
```
