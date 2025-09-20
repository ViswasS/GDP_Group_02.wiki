###Project Description:###

EdgeCare Triage is a mobile and web app that allows patients to submit basic symptom information and an image of a rash or affected area. Using on-device AI, the app analyzes patient-provided images and symptom inputs to deliver fast and private triage results. It also provides doctors with a centralized portal to view patient history, confirm or override results, and improve efficiency in clinical decision-making.

### Symptom Input Prototype
A simple and user-friendly mobile/web form where patients can answer a small set of questions about their symptoms, such as duration, severity, and other related details. The form will be designed to be quick and easy to fill out.

**Goal:** Show that the system can successfully capture patient input in a structured format and store it for later use in the triage process. This ensures that symptom information can be combined with image data during analysis.

### Image Upload Prototype
A basic but functional feature that lets patients either take a photo using their camera or upload an existing image of the affected area. The prototype will include a preview option so patients can preview their image before submitting it.

**Goal:** Demonstrate that the app can successfully capture and display the patient’s image, which will serve as an input to the AI model for further analysis. This is an important first step toward implementing image-based classification.

### Mock AI Result
A simple placeholder feature that takes the patient’s submitted data (symptoms and image) and generates a mock triage result. This version will not yet use a fully trained AI model but will simulate how the output might look by showing results such as “Seek Care” or “Monitor at Home,” along with basic precautionary steps.

**Goal:** Provide a clear proof-of-concept that the system can process input data and return a result to the patient within a few seconds, giving an early idea of how the full AI integration will work in future iterations.