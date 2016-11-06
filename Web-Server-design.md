Written with PHP, returns JSON.

Methods for sprint one:

* createDeviceID(); Returns a unique ID (int) that a device can use to be recognized by the system.
* setQuestion(question); Sets the "current" question in the database. Returns true if it succeeded, false otherwise. 
* getQuestion(); Gets the "current" question from the database, returns all fields necessary to display the question (text, answer options, image locations, etc.)
  * Might add some that return only parts of a tuple, if necessary (eg providing a list of question texts without having to fetch and send back the entire question)
* sendAnswer(device, answer); Sends a selected answer to the current question to the database, associating it with this particular device.
* getAllAnswers(); Gets all answers to the current question, along with the device they're associated with. Returns JSON with this information.