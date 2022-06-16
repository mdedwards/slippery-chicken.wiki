### How can I 'roll my own' slippery chicken?

Using `make-slippery-chicken`, with the attendant palettes, maps, instruments, etc. is not everyone's cup of tea. I've written several pieces myself where, for example, the pitch selection is not done by _slippery chicken_ but by another procedure altogether (e.g. my [_hyperboles_](http://michael-edwards.org/wp/?tag=hyperboles) series). Then there are pieces like [_don't flinch_](http://michael-edwards.org/wp/?p=35,) where _slippery-chicken_ events are generated and rendered into MIDI files, but a _slippery-chicken_ object itself is never instantiated.

There are times however when you'd like to generate events on the fly and incorporate them somehow into a _slippery-chicken_ object in order to take advantage of the score-/MIDI-/sound-file writing capabilities of the _slippery-chicken_ class. The following example should get you started with this.

```lisp 
;;;              we'll just select random notes from this set
(let* ((chord '(c1 a1 ds2 cs3 g3 d4 f4 bf4 e5 b5 gs6 fs7))
       (chord-len (length chord))
       ;; generate enough 32nd-note events to fill 16 4/4 bars
       (events (loop repeat (* 16 32) collect
                    (make-event (nth (random chord-len) chord) 32)))
       (bars '())
       (ate 0)
       (bar nil)
       (sc nil))
  (loop while events do
       (setq bar (make-rthm-seq-bar '((4 4))) ; make an empty bar
             ;; fill the bar with the events we made. This method will stop once
             ;; the bar is full and will return the number of rhythms/events it
             ;; 'ate'.    
             ate (fill-with-rhythms bar events)
             ;; ate should always be 32 but best to check
             events (when ate (nthcdr ate events)))
     ;; we could reverse this after the loop if order was important
       (push bar bars))
  ;; automatically create a slippery-chicken object with the bars we made
  (setq sc (bars-to-sc bars))
  ;; test midi-output
  (midi-play sc)
  ;; test Lilypond output. We could call auto-beam and/or auto-clefs here also
  (lp-display sc)
  sc)
```
