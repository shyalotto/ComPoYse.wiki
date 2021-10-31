When writing music, we could think of a measure as a collection of notes and rests, and that's exactly how they function in comPoYse.

# Adding `Note`s to a `Measure`
Here's how we might make a measure of 4/4:
```
note_one = Note()
note_one.set_letter('C')
note_one.set_octave(4)
note_one.set_velocity(100)
note_one.set_rhythmic_value(['quarter'])

note_two = Note()
note_two.set_letter('D')
note_two.set_octave(4)
note_two.set_velocity(100)
note_two.set_rhythmic_value(['quarter'])

rest_one = Rest()
rest_one.set_rhythmic_value(['quarter'])

note_three = Note()
note_three.set_letter('F')
note_three.set_octave(4)
note_three.set_velocity(100)
note_three.set_rhythmic_value(['eighth'])

note_three = Note()
note_three.set_letter('G')
note_three.set_octave(4)
note_three.set_velocity(100)
note_three.set_rhythmic_value(['eighth'])

measure = Measure()
measure.add_beat(note_one)
measure.add_beat(note_two)
measure.add_beat(rest_one)
measure.add_beat(note_three)
measure.add_beat(note_four)
```
When we eventually write the MIDI data, the beats (notes and rests) will be written in the order they were added. Also note that, even though we called this a measure of 4/4, at no point did we actually "set" anything inside the `Measure` to define it as 4/4 - this is because _there are no restrictions on how many or what kinds of notes can be put inside a measure_. We can have a single eighth note, or 1023 whole notes contained within a `Measure`. You could define restrictions outside of the `Measure` itself, but that is up to you.

Also, a `Measure` contains only a single monophonic line. Later we will see how we could make polyphonic sections. Just a little more on `Measure`s though.

# Other Functions
There are some functions that let us get some information regarding the `Measure`s we make. Using the `Measure` we made above:
```
#get the number of notes and rests in a measure
print(measure.get_number_of_beats()) # 5

#get a specific note or rest
retrieved_note = measure.get_beat_at_index(1)
print(retrieved_note.get_letter()) # 'D'
```
# Moving On
So now we know how to make `Note`s, and how to collate them into a `Measure` so we can logically divide them and get data about them as a set. Next we will look at how to group `Measure`s together - with a `Voice`. 

[Next section - Voices](https://github.com/charlies-world/ComPoYse/wiki/6.-Voices)