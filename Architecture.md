<img width="918" alt="Screenshot 2025-02-20 at 5 02 03 PM" src="https://github.com/user-attachments/assets/33c3e40e-0c56-44d0-883d-3e81d85424b3" />

In this app architecture, the users interact with the user interface. The interface processes the user input through its business logic, which also has access to the app's storage system, which consists of files. The business logic can read from and write to the files and deliver the relevant results to the user through the user interface.

<img width="975" alt="Screenshot 2025-02-20 at 5 07 44 PM" src="https://github.com/user-attachments/assets/ccf8ea17-c831-4ce1-8a37-73fbceba4371" />

We can also conceptualize the app's architecture using the Model-View-Controller system. In this system, the user interacts with the view (the user interface), which allows them to access different parts of the app's functionality through the controller. The controller is able to get results from the model, which consists of the app's business logic, which in turn access the data storage system of files. The controller conveys the results from the model to the user interface, where the user can enjoy the application's functionality.