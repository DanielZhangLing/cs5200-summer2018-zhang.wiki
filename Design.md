# Design
## Class Diagram:
https://drive.google.com/file/d/1kVVguC5jKsZYCqBoUIHdf79KGEZWqSGE/view?usp=sharing

I listed all the character and models here. We may not store all the model as a class at the end. But I think put them in the class diagram makes its relationship clearer. Also, at very beginning, I had some many to many relationships. But, later I replaced with an extra class as suggesting in class. What's more, I removed login and register finally. These are not my core feature, and that will cause some cross relationship lines making the diagram looks in a mess.  

## Sequence Diagram:
https://drive.google.com/file/d/11B2EdpsHdnWJFX7r8XviYpJdMUbeh6gT/view?usp=sharing

It is a sequence diagram from a user perspective. I tried to put as much core feature as possible, such as like other user(users to users), create story(users to domain objects). I didn't put the other role merchant here. This diagram is already very huge. The mainly different for a merchat is they can post deals. It will be similar to normal user post a story. This sequence already contains the main domain, spot, story and deals. It's pretty clear here.