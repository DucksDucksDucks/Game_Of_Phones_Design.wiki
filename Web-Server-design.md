Written with PHP, returns JSON.

Methods for sprint one:

* setQuestion(question); Sets the "current" question in the database. Returns true if it succeeded, false otherwise. 
* getQuestion(); Gets the "current" question from the database, returns all fields necessary to display the question (text, answer options, images, etc.)
* sendAnswer(device, answer); Sends a selected answer to the current question to the database, associating it with this particular device.
* getAllAnswers(); Gets all answers to the current question, along with the device they're associated with. Returns JSON with this information.