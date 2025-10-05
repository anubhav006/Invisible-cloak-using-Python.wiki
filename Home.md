📌 Concept

The idea is to make the user “invisible” when they wear a specific color cloak (usually red).
It works like this:

1.Capture the background (without the cloak).

2.Detect the cloak color in each video frame.

3.Replace the cloak area with the corresponding background pixels — so it looks like you’ve disappeared!


1 | Capture background before you wear the cloak.

2 | Convert video frame from BGR → HSV color space (HSV is better for color detection).

3 | Create a mask for the cloak color (e.g., red).

4 | Replace the cloak region in the frame with the background.

5 | Show the combined output → the cloak area looks invisible!

