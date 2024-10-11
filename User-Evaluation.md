## Methods
In early stages of our design process, we asked for general feedback and opinions from peers on the user interface design. Subsequently, we employed two key user evaluation methods to evaluate the effectiveness and usability of the fully built Platepal system prototype.

1. **Time on Task**: 
This method involves measuring the amount of time it takes for users to complete specific tasks on the PlatePal system. In particular, we timed how long it took participants to list ingredients and retrieve items. The goal of this evaluation was to assess the system’s efficiency and usability by determining whether users could complete tasks quickly and intuitively. 

2. **Think Aloud Protocol**: 
Users were asked to verbalise their thoughts, feelings, and actions while interacting with PlatePal. As they performed tasks such as listing or retrieving ingredients, participants shared their thought processes, frustrations, and areas of confusion out loud. This provided valuable insight into their decision-making process and helped us identify usability challenges or unclear design elements to guide refinements.

## User Interface Evaluation
For the initial user interface evaluation, we conducted two rounds of peer feedback to improve the usability and functionality of the kiosk's interface.

The feedback on the initial design was generally positive, with users appreciating the clean and minimal layout. They found the interface easy to navigate, with a user-friendly separation between listing and exploring ingredients to prevent confusion. Users also noted that the minimal amount of information required for listing items was a positive aspect, making the process quick and straightforward. However, a significant area for improvement was highlighted in the Explore Ingredients section. The interface heavily relied on item icons, with minimal information (just the item’s name) visible on the item card. While the design choice is aesthetically pleasing, it was seen as inconvenient as the users had to click on each item to see further details. The recommendation was to present more relevant information (such as expiry date or origin) directly on the cards to make the process more efficient.

After revising the interface based on initial feedback, the second round of evaluation showed noticeable improvement. With additional details (like expiry dates and purchase origin) displayed directly on the item cards, users found the interface more practical. However, a new concern arose regarding the icons of the ingredient categories in the Explore page. These icons were considered too large, taking up unnecessary space. Users suggested replacing them with simpler tabs to streamline the layout further.

## User Testing & Evaluation
Following these interface revisions, we conducted user testing on the entire system (kiosk with lockers) with three participants using both **Time on Task** and **Think Aloud Protocols**.

**Time on Task Results:**
- **Listing Ingredients:** Participants completed the task in 27-35 seconds.
- **Exploring Ingredients:** Participants completed the task in 41-51 seconds.

These times suggest that the interface is generally efficient, with minimal variation between participants, indicating consistency in task completion times. The streamlined process for listing and exploring ingredients appears to be intuitive, as users could complete both tasks quickly.

**Think Aloud Feedback:**
- All three participants provided valuable feedback on the PlatePal system, highlighting both strengths and areas for improvement. They appreciated the clean and minimal layout, with the process of listing and retrieving ingredients described as straightforward and easy to use. The responsive locker system that unlocked upon confirmation was well-received, and the transparent locker doors were particularly praised for allowing users to see the condition of ingredients, alleviating concerns about food freshness. However, participants pointed out a usability issue with the locker door mechanism, noting that it was cumbersome to have to hold the door and press the kiosk simultaneously to lock it properly. This suggests a need for refinement to simplify the interaction. Additionally, concerns were raised about how the system would handle expired items, indicating the necessity for an automatic expiration check or manual removal process to ensure outdated ingredients are not left in the system. Overall, while the system was praised for its simplicity and transparency, minor adjustments are needed to improve the locker mechanism and manage expired items effectively.

![usertesting](https://github.com/user-attachments/assets/a37fec2d-22cf-42ac-af11-ca703438cfc5)

## Overall Evaluation Analysis & Future Improvements
Overall, the evaluations indicate that the PlatePal system is generally well-received, with users appreciating its simplicity, efficiency, and transparency in handling ingredients. The Time on Task results show that users can complete tasks quickly, indicating a smooth and user-friendly experience. Few areas are identified for further improvement and future work:
1. **Locker Door Mechanism**: Simplifying the closing process would improve usability, possibly by automating the lock once the door is shut.
2. **Expired Items Handling**: Consider inviting staffs of the student living to remove expired ingredients to enhance user confidence in the quality of shared items.
