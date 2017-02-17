Written with PHP. Queries generally return a JSON array.

Methods for sprint one:

* createDeviceID(nickname); Returns a unique ID (int) that a device can use to be recognized by the system, associated with the input nickname.
* setQuestion(question); Sets the "current" question in the database. Returns true if it succeeded, false otherwise. 
* getQuestion(deviceID); Gets the "current" question from the database, returns all fields necessary to display the question (text, image locations, etc.)
  * Might add some that return only parts of a tuple, if necessary or convenient (eg providing a list of question texts without having to fetch and send back the entire question)
* getQuestionAnswers(question ID); Gets all of the answers for a selected question.
* sendAnswer(currentqid, device, answer); Sends a selected answer to the current question to the database, associating it with this particular device.

Methods for sprint two:

* getAllAnswers(deviceID); Input: a deviceID associated with a mothership. Returns the mobile device id, submitted answer, and whether that answer is displayed for each answer associated with the currentquestion.
* setDisplayedAnswer(deviceID); Sets the answer associated with that deviceID to "display." Returns whether it succeeded.
* isAnswerDisplayed(deviceID, questionID); Sends back JSON with the "displayed" field for the answer associated with that device id and question. 0 means "not displayed," 1 means "is displayed."