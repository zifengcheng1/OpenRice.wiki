## Iteration 1
Our initial concept is based on literature research with the problem spaces of food wastage problems and psychosocial impacts of students living away from home, which are the two main areas reviewed by our team members in the earlier report of exploring design implications and opportunities. We decided to merge the two topics and create _**PlatePal**_, which is an app designed for students living away from home to facilitate co-cooking events, addressing both food wastage and social isolation. PlatePal allows students to create or join cooking events based on dishes they want to prepare or enjoy. Users can bring their available ingredients to these meet-ups, promoting resource sharing and minimising food waste. The app encourages collaboration and community building by offering students a platform to connect over shared meals, helping them reduce loneliness and build meaningful relationships through cooking together. By combining social interaction with sustainable food practices, PlatePal aims to enhance the overall well-being of students living independently.

The name PlatePal is a combination of "Plate" and "Pal," symbolising the essence of the app's purpose: bringing people together around food. "Plate" represents the meals that students will prepare and share, while "Pal" reflects the social aspect of the app, fostering connections and friendships among students. PlatePal is designed to encourage meaningful relationships through the shared experience of cooking and eating, making it more than just an app about food—it's about creating a sense of community and companionship. The name perfectly captures the blend of culinary and social experiences that the app aims to offer.

Based on the name, a logo is created which is to be used for all our designs and artefacts.
![logo-04](https://github.com/user-attachments/assets/404c87b3-6774-457b-aea0-679af6c27091)

## Iteration 2
After presenting our initial idea, the feedback suggested that we should focus on a single problem space to make the concept more specific, choosing to address either food wastage or students' loneliness. Meanwhile, we conducted user research through interviews, observations, and survey responses to refine our initial concept. 

**Interviews** revealed that while some participants expressed mild interest in shared cooking, they were more inclined to share ingredients rather than cook together. Key concerns included coordination, laziness, fear of conflict, and time constraints were identified as main barriers for participants to join co-cooking events. Participants noted that they only cook when they have spare time, often opting for fast and simple meals to fit their busy schedules. Many found cooking with others challenging, citing issues such as coordination difficulties, limited kitchen resources, and potential conflicts. One participant shared, _“Food is a catalyst for social interaction, but it’s about eating the food, not making it.”_ However, they were generally open to a hygienic and convenient ingredient exchange system. Participants emphasised the importance of convenience and simplicity in meal preparation, with one mentioning, _“I cook every night. Usually, pasta, because it’s so convenient.”_ Additionally, some participants prioritised other activities and duties namely school work over social events, with cost often being a larger concern than social needs.

**Observations** in student accommodation kitchens showed that shared kitchens were rarely used as students preferred to cook in their own rooms with private kitchen. It was also observed that many students ordered food or grocery deliveries, implying that they prioritised convenience with food being delivered to their doorsteps. Space constraints, especially in small kitchens, also discouraged communal cooking, causing bottlenecks and limiting kitchen use to a single person at a time.

![observation-1](https://github.com/user-attachments/assets/6a54b88b-57b8-4e1c-80d3-0ea6a56b03a2)
![observation-2](https://github.com/user-attachments/assets/53f4db2c-0393-46a0-94ce-75d31ecfcdd4)

**Survey responses** echoed these findings, highlighting time constraints, social anxiety, and coordination issues as common barriers to participating in co-cooking events. However, there was a strong interest (with a 4.25/5 mean score) in sharing extra ingredients with others to reduce food waste.
<img width="1108" alt="Screenshot 2024-10-11 at 1 27 33 PM" src="https://github.com/user-attachments/assets/e1fb522b-e6a2-440f-b878-f16cb71b0669">
<img width="1111" alt="Screenshot 2024-10-11 at 1 27 51 PM" src="https://github.com/user-attachments/assets/f48a4ff8-534b-4e88-9480-2a0cc69251ef">

As a result of this research, we shifted our focus from an app that organises co-cooking events to a kiosk-based system for ingredient sharing, similar to a Facebook Marketplace for food. The new concept is context-specific which involves users logging in with a student accommodation ID card to list or claim available ingredients. The user flow includes features such as viewing ingredients by category, selecting portions, and coordinating pick-up times. Users can also list their own ingredients, specify available pick-up times, and receive notifications when their items are claimed. Profiles track both claimed and listed ingredients, offering a seamless way to manage exchanges. 

Challenges identified with the kiosk system include the inability to cancel pick-ups easily and managing a credit system, both of which could be better addressed through a mobile app. Additionally, we considered implementing a pick-up system similar to an AusPost PO Box to streamline the process further.

## Iteration 3
Subsequently for our prototyping process, we aimed to make PlatePal more site-specific and streamline logistics by introducing a refrigerated locker system with an integrated kiosk. This system, similar to parcel collection lockers, would be located in the common areas of student housing blocks. The PlatePal system allows students to conveniently deposit excess ingredients they cannot use or claim ingredients left by others, helping to reduce food waste. The refrigerated lockers ensure that ingredients remain fresh while providing a user-friendly, accessible way for students to share food resources within their accommodation.
![foodlocker-sketch](https://github.com/user-attachments/assets/ce00c2e1-5b89-4c76-9e8e-5a431e6b5931)

To develop the system, we first designed the interface using sketches and wireframes. Initially, we decided to create a vertical kiosk, but due to resources constraint, we could only use a laptop as a mock of the kiosk so it would be better for us to create a horizontal kiosk.

Version 1:
![sketch1](https://github.com/user-attachments/assets/dc43e658-b54a-4f32-bedd-f90ecdd4df01)
![figma-1](https://github.com/user-attachments/assets/08c2d419-acae-45b2-b40f-9b23837b4ffb)

Version 2:
(to be added)
![figma-2](https://github.com/user-attachments/assets/137299f1-6286-49cc-92b1-58ab1a8ed226)

Figma Version 

Then we created the high-fidelity prototype of the kiosk interface using Figma. In our initial user testing of the interface, we found that users preferred more on-screen information directly in the "Explore Ingredients" page, rather than having to click on items for details. Based on this feedback, we refined the design, moving from a gallery layout with large icons to cards that display essential information—such as purchase and expiry dates, and purchase origin—on each item card itself.

Additionally, we implemented an edge-case scenario, adding a pop-up message that alerts users when they attempt to list an item but the lockers are full. After these refinements, we conducted further user testing and found that while the category icons looked appealing, they took up too much space. In response, we revised the interface to replace the icons with written tabs above the listed items, simplifying the layout and improving usability.

Sketch Version 3:
![sketch2-new](https://github.com/user-attachments/assets/43e15416-540b-4136-b389-1cf3b6da982a)
![figma-3](https://github.com/user-attachments/assets/0ce1ae57-edde-4146-988f-41c6bcf826a6)

With these changes in place, we finalised the design and began developing the kiosk interface using HTML, CSS, and JavaScript, ready for integration with the refrigerated locker system.

## Final Version