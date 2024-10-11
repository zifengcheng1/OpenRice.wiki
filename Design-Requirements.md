## Figma Prototyping & Branding
Emily who was the team's design lead, built a series of wireframes on Figma as seen below. She also developed the logo and colour palette that would represent the brand moving forward. 

![designsystem-05](https://github.com/user-attachments/assets/75199738-e8f6-410c-88dc-82c29806af8d)
![figma-final](https://github.com/user-attachments/assets/4a52d158-2867-4749-8a66-fb128f5c4ba1)

Once the wireframes and user flows were completed, Jason who was leading the front end, took over.

## Front-End
Using HTML and Javascript, Jason first built all the interactive pages outlined in the Figma file. He left space to connect the code to the back end, which would mainly use Javascript functions that could communicate with the Arduino.

## Back-End
Once the front-end was built, James took over the back-end portion of the code. His main goal was to ensure that the front-end and Arduino and physical lockers were responsive to one another. Jason who has a good knowledge of Arduino, assisted in this portion as well.


## Physical Build

<img width="334" alt="Screenshot 2024-10-11 at 13 30 01" src="https://github.com/user-attachments/assets/b9073558-e8d1-48b1-b5ee-6db5760c7b7d">

To build the "lockers", shoeboxes were used. The team also wanted students who passed by the lockers to have an idea of what was inside, hence we also decided to make sure that the "locker doors" were transparent. To do so, we cut out a portion of the cardboard and replaced it with a transparent film.

<img width="359" alt="Screenshot 2024-10-11 at 13 32 27" src="https://github.com/user-attachments/assets/08222484-e52a-4df7-a0c1-14de0a359c8c">

In order to build the door opening and closing mechanism, a system of servo motors connected to an Arduino was used. First, an incision was made into the "locker wall". A servo-motor that had a chopstick attached to its arm was then stuck onto the "door" with the chopstick going through the incision on the "wall". When called, the servo motor would rotate at a specified angle, moving the chopstick out of the incision and "unlocking" the locker. 

In order to close the locker, the user will need to hold the door close, and press a close button on the kiosk screen in order to move the chopstick back into place and "lock" the door. 

For this an Arduino, 4 servo-motors and a number of wires were used to build the mechanism. 