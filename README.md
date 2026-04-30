# AI-ML-Desk-Item-Detector
This is my submission for the Computer Vision Lab.

AI Desk Item Detector

## Project Description
In this lab, I will be using Google's Teachable Machine to create an AI model that's meant to detect and correctly identify any items that are normaly found on people's desks.

## Classes Identified
* Class 1 (Coffee Mug)
* Class 2 (Black Pen)
* Class 3 (Sticky Notes)

## Discussion & Reflection

1.  **Model Performance & Iteration:**
    * My first model had a very hard time detecting which objects that I was holding and sometimes even detected the completely wrong object to the one that I was holding, it was very confusing.
    * To help improve the performance of the item detector, I adjusted the lighting and held the items closer to the camera when recording them for the training.
    * The changes that I made to the model definitely helped improve the accuracy levels to the image detector, and made it's item detecting more confident.

2.  **Challenges & Observations:**
    * The item that the model easily learned the quickest and was the one that was correctly identified most of the time was the coffee mug, and I think that the reason why was because of it's distinct picture on the sides and the words on the front of it.
    * The item the the model had the hardest time learning and correctly identifying was the pen, and I think the reason why was because the black pen blended into my dark desk enough that the model had a hard time identifying it.
    * When I tried showing the model an item that it wasn't trained on, it caused the confidence meter to keep changing it's numbers very fast and kept trying to detect if it was one of the items that it was trained on. This showcases that the model doesn't really know what to do when it's shown an item that it's not trained on.

3.  **Bias in AI:**
    * I don't think that the model would be able to correctly identify any other kinds of coffee mugs after the one that I trained it on, it was a very distinctive looking coffee mug. This showcases that if the item that it's shown is even a little different compared to the one that it was trained on, it will have a harder time correctly identifying it.
    * I think that the model whould have a harder time trying to correctly identify the items in a setting with dimmer lighting, the darker setting could end up concealing and important markers that the model uses to identify items. This means that the model isn't exactly the most flexible when shown an item that is slightly different to the one that it was trained on and might end up being very bias.

4.  **Model Limitations & Usefulness:**
    * It can only detect and classify the items that it's shown, it's not really useful for much else.
    * It's useful to be able to download my trained model files and have the ability to share them because it allows me to directly analyze how the model detects the objects that it's trained on and can be shared with different models. This enables me to add different classes to other item detection models so that I can make them more effective.

5.  **Real-World Applications & Ethics:**
    * This item detection model could be useful for being able to correctly identifying different types of medicines, being able to tell the differance between similiar looking pills in order to sort them correctly. It would also be useful for the identification of different types of screws for sorting, because there are a lot of screws that look similiar to each other but have different uses.
    * A ethical consideration that needs to be kept in mind when making a image detecting AI is that you should first have the consent of any people who you use to train the AI first, in order to protect their privacy and anonymity.
