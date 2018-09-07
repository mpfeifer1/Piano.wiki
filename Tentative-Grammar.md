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


Following is a theoretical example with a few ideas of how the language should look for a basic song (Mary Has a Little Lamb in this case, https://makingmusicfun.net/pdf/sheet_music/mary-had-a-little-lamb-piano.pdf). The current grammar does not yet match this example.

```
#This is a comment
Phrase 100 # Default tempo in BPM
    #Idea 1
    Measure 4:4 # Time signature 4 beats per measure : 1/4 note gets beat
        Chord 8:3:1 # Division (think 8th note): length in division (3 8th notes) : starting division (1st 8th note of measure)
            Pitch E5 piano
        end
        Chord 4:1:1
            Pitch C4 piano
        end
        Chord 8:1:4
            Pitch D5 piano
        end
        Chord 4:1:3
            Pitch C5 piano
            Pitch G4 piano
            Pitch E4 piano
        end
        Chord 4:1:4
            Pitch D5 piano
        end
    end
    
    #Idea 2
    Measure 4:4
        Chord 4 1 1 piano
            Pitch E5
            Pitch C4
        Chord 4 1 2 piano
            Pitch E5
        Chord 4:1:3 piano
            Pitch G4
            Pitch E4
        Chord 2:1:2 piano
            Pitch E5
         
    #Idea 3
    Measure 4:4
        Chord 4:1:1 piano
            D5
            B3
        Chord 4:1:2 piano
            D5
        Chord 4:1:3 piano
            #This will probably be dissonant
            G4
            F4
        Chord 2:1:2 piano
            D5
            
    #Etc.
    Measure 4:4
        Chord 4:1:1
            Pitch E5 piano
            Pitch C4 piano
        Chord 4:1:2
            Pitch G5 piano
        Chord 4:1:3
            Pitch G4 piano
            Pitch E4 piano
        Chord 2:1:2
            Pitch G5 piano
            
    Measure 4:4
        Chord 8:3:1
            Pitch E5 piano
        Chord 4:1:1
            Pitch C4 piano
        Chord 8:1:4
            Pitch D5 piano
        Chord 4:1:3
            Pitch C5 piano
            Pitch G4 piano
            Pitch E4 piano
        Chord 4:1:4
            Pitch D5 piano
            
    Measure 4:4 
        Chord 4:1:1
            Pitch E5 piano
            Pitch C4 piano
        Chord 4:1:2
            Pitch E5 piano
        Chord 4:1:3
            Pitch E5 piano
            Pitch G4 piano
            Pitch E4 piano
        Chord 4:1:4
            Pitch E5 piano
            
    Measure 4:4
        Chord 4:1:1
            Pitch D5 piano
            Pitch B3 piano
        Chord 4:1:2
            Pitch D5 piano
        Chord 4:1:3
            Pitch E5 piano
            Pitch G4 piano
            Pitch F4 piano
        Chord 4:1:4
            Pitch D5 piano
            
    Measure 4:4
        Chord 1:1:1
            Pitch C5 piano
        Chord 4:1:1
            Pitch C4 piano
        Chord 4:1:2
            Pitch G4 piano
            Pitch E4 piano
        Chord 4:1:3
            Pitch G4 piano
            Pitch E4 piano
```
