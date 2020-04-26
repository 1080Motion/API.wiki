The API exposes collections of data in a similar fashion to how it is stored in the databases. Below is a short description of the data structure and how they are related to each other. For a detailed description of each property in each collection please look at the proto files.

**Instructors**  
The instructor collection is the top-most collection and this is also equal to an account.

**Clients**  
The client collection holds information related to clients. Clients are the actual users in the system (athletes, patients etc).

**Sessions**  
Sessions are meant to be a collection of exercises done on the same day and occasion. A note however is that there is no technical limitations for storing exercise data from different dates in the same Session.

**ExerciseTypes**  
The ExerciseTypes collections contains name, instructions etc for the different types of exercises in the system. Think of this collection as the exercise library.

**Exercises**  
Exercises are instances of ExerciseTypes meaning they store information that a Client has performed a specific ExerciseType at some date and time.

**Sets**  
This is the collection that stores the actual data. Sets consists of many MotionGroups which in turn consists of many Motions which in turn holds a number of DataSamples.



![Data structure](https://github.com/1080Motion/API/blob/master/docs/Images/API%20Collections.png)
