## ANGLÉS PER NENS/CATALAN FOR CHILDREN 

### PITCH
"Anglés per nens/Catalan for children" is a mobile app, available for both Android and iOS, targetted to young catalan children (between 5-8 years old) that want to learn english or young english children that want to learn catalan. 

The course is structured in different lessons, and the narrative thread is a 6 year old english boy (James) spending a summer in a small coastal Catalonia village, where he meets a catalan girl (Ona) of the same age. In each lesson, they have some kind of adventure or encounter, where they must understand each other and they learn a bit of the language of the other. 

When starting the course, you select to be the boy if you want to learn catalan, or you choose to be the girl if you want to learn english. So, each lesson can be "played" on one role or another depending on the language you're learning. 

In each lesson, the characters will have several conversations, mixing languages, regarding the current events happening,  and the user will need to choose between different options when being asked something. For instance, the boy may ask how cow is called in catalan, or the other way around. 

### UI 
UI should not be based on the typical UI widgets for iOS and Android, but may need to be more kid friendly, more similar to an interactive fairy tale than an application. Characters and landscapes should appear on screen as toons, with some limited animation. Buttons should have vibrant colors and be big. 

Also, we should use text-2-speech or similar capability on each platform to also have the texts read in the expected languages (Catalan or English). 

### Course content
Course content should be configured store on a human readable format, either json or xml. Ideally, it should be the same for both the Android and iOS versions. Graphical resources should be mostly reused between lessons, but we can reuse them by pieces. For example, we have a set of different gestures/moods per character, and a set of different backgorunds/locations (Jame's house, Ona's house, the beach, the mountain, the main square of the village.) The resources to be used ideally should be also configured by the json/xml file. 

Content will be mostly human generated, but we can start with some dummy content to debug the apps. 

### Accounts and connectivity
App is free, with ads after the lessons. No account is needed for using it, but we can include the possibility to create an account and store progress so we can recover it if we change the device. Usage tracking (users staying through full lesson, users bouncing, accuracy in the responses) will be useful to analyze the product performance. 

### Example of course content
- **Lesson 1: Welcome to Vilasol.** Greeting people, telling your name, your home city, etc. 
- **Lesson 2: Picnic at the beach.** Foods, what I like, what I don't like.
- **Lesson 3: The old Jaume Farm.** Animals, what I can do, what I can't do, what an animal can do.
