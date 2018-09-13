Here is the EBNF tentative grammar for the language:
```
Grammar:

digit      = "0" | "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8" | "9" ;
number     = digit , { digit } ;
pitch      = ( "A" | "B" | "C" | "D" | "E" | "F" | "G" ) , [ "b" ], number ;
instrument = number ;
chord      = 'Chord' , SPACE , number , ":" , number , ":" , number , [ ":" , instrument ] , NEWLINE , { pitch , NEWLINE } ;
tuple      = 'Tuple' , SPACE , number , NEWLINE , chord , NEWLINE , { chord , NEWLINE } ;
measure    = 'Measure' , SPACE , number , ":" , number , NEWLINE , chord | tuple , NEWLINE, { chord | tuple , NEWLINE } ;
phrase     = 'Phrase' , [ SPACE , number ,] NEWLINE , [ phrase , NEWLINE , [ phrase , NEWLINE ] ] , { measure , NEWLINE } ;
grammar    = { phrase , NEWLINE } ;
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
