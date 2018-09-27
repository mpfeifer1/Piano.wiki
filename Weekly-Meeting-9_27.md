# Sprint 2 Week 1

## Agenda
- Finalize Grammar
- Assign tasks
- Set up dev environment for everyone
- Set up a coding party

## Finalize Grammar
```
melody = grandpiano
accompaniment = accoustincgrandpiano
guy_who_rests = trombone
Compose(
temp(60)
timesig(4/4)

Measure {
	Melody (mp) {
		1/4 c4; 1/4 c4; 1/4 g4; 1/4 g4
	}
	Accompaniment (f) {
		1/2 (G3 C3); 1/2 (G3 E3)
	}
	Guy_who_rests (fff) { // Technically implied by not existing
		4/4 -- 		//double dashes are rest
	}
}
Measure {
	melody {
		½-tuplet(A,A,A) 1/2 G4;  //lasts for half the measure, plays 3 A notes
	}
	accompaniment {
		1/2 (G3 F3); 1/2 (G3 E3)
	}
}
)
```
## Task Assignment
- Nathan & Isaac will work on the grammar
- Hannah will write out the entirety of twinkle twinkle with thorough documentation & time
- Isaac will work with Hannah to produce a midi file for testing
- Evan will work on compilation flags

## Coding Party
- Get together at Nathan's and Isaac's Monday 7-9


 